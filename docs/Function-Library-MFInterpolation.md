# Curve Interpolation Functions (MFInterpolation)

The `MFInterpolation` library fills in a curve between the points a table holds. A statement with a curve function returns a row for every whole X from the smallest point to the largest, each with the curve's value there, so a yield curve given at a few maturities becomes a yield for every day. Six curve functions draw the curve, from straight lines to smooth splines, and one statement can compare several side by side.

**Audience:** Developer.

---

## Calling the functions

Call a function by library and function name, as any [function library](Function-Libraries.md) is called.

| Function | Result | Meaning |
|---|---|---|
| `MFInterpolation.POLYNOMIAL(x, y [, options])` | DECIMAL | The value at each row's X of the Lagrange polynomial through the points `(x, y)` of the input rows. With many points a single polynomial swings between them; the other curve functions are the usual choice for a curve of many points. |
| `MFInterpolation.LINEAR(x, y [, options])` | DECIMAL | Straight lines between neighbouring points. |
| `MFInterpolation.STEP(x, y [, options])` | DECIMAL | Each row has the Y of the nearest point at or before its X: a stepped curve, where the value holds until the next point. |
| `MFInterpolation.CUBIC_SPLINE(x, y [, options])` | DECIMAL | A natural cubic spline: a smooth curve through the points, with no curvature at the first and last point. It can rise above or dip below neighbouring points. |
| `MFInterpolation.HERMITE(x, y [, options])` | DECIMAL | A monotone cubic curve: smooth, and between two points it stays between their values, so it adds no peaks or dips the points do not have. A change to one point changes only the curve near it. |
| `MFInterpolation.TENSION_SPLINE(x, y [, options])` | DECIMAL | A spline under tension. `Tension=T` sets the tension. At 0 it is the cubic spline; larger values pull the curve toward the straight lines of `LINEAR`. |
| `MFInterpolation.X_INDEX(curve)` | INTEGER | The X of the row, the whole number the value was computed at. |
| `MFInterpolation.X_DATE(curve)` | DATE | The X of the row as a date: today in the server's time zone plus X days. |

Every curve function takes the same arguments: `x` is a whole number, `y` is a numeric value, and `options` is an optional text constant. `curve` is the alias of any one of the curve columns.

### Options

`options` is a text constant of comma-separated `name=value` settings, such as `'Precision=6,Tension=2.5'`.

| Option | Applies to | Meaning |
|---|---|---|
| `Precision=N` | Every curve function | The number of decimal places of the result, a whole number from 0 to 19. 4 if omitted. |
| `Tension=T` | `TENSION_SPLINE` | The tension, a number of 0 or more. 1 if omitted. |

A statement that names an option the function does not have is refused when it is submitted, with a message that names the function's options, so a misspelt option is never read as its default.

---

## What a statement returns

An interpolation statement generates its rows. The rows of the table in its `FROM` clause are the points of the curve, one point per row, and the statement returns one row for each whole X from the smallest X among them to the largest, not one row per point. Every curve function passes through every point.

```sql
SELECT MFInterpolation.POLYNOMIAL(c.DAYS_REM, c.YIELD) AS P,
       MFInterpolation.X_INDEX(P) AS X
FROM Curves.Short AS c
```

With points at X = 2, 5 and 9, the statement returns the rows for X = 2, 3, 4, 5, 6, 7, 8 and 9. At X = 5 the value is that point's `YIELD`. A row's key is its X.

The rows follow the points. A point that arrives widens the range, a point that leaves narrows it, and a point whose X moves moves the range with it. A change to a `YIELD` recomputes every value. The statement returns no rows until the points have been read.

Name the date of each row with `X_DATE`:

```sql
SELECT MFInterpolation.POLYNOMIAL(c.DAYS_REM, c.YIELD) AS P,
       MFInterpolation.X_DATE(P) AS DAY
FROM Curves.Short AS c
```

Each date moves on at midnight in the server's time zone.

---

## Rules for the statement

- The select list holds `MFInterpolation` functions only.
- `x` and `y` are columns of the table in the `FROM` clause: not a column of a joined table, and not another function.
- `WHERE` chooses the points: `WHERE c.Symbol IN ('A', 'B') AND c.YIELD > 0` interpolates over those rows. `WHERE` does not call interpolation functions.
- `ORDER BY`, `GROUP BY`, `DISTINCT` and a limit are not part of an interpolation statement.
- A statement that reads the rows an interpolation generates must select them; to count, group or otherwise aggregate those rows, query a view of the interpolation.
- Several curve functions can share a statement, one column per function, when they all name the same `x` and `y` columns. The statement is one set of rows with a column per method. A statement whose curve functions name different `x` or `y` columns is refused.
- `X_INDEX` and `X_DATE` name the alias of any one of the curve columns, and the order of the select items is free. They take the alias, not a column of the table.
- `options` is a text constant. `Precision=N` sets the decimal places, a whole number from 0 to 19; `Tension=T` sets the tension of `TENSION_SPLINE`.

### A view of the curve

A view of any curve function keeps a curve for queries. The view's key is X, a whole number, so a day is found by its number, a range of days with `BETWEEN`, and the points where the value reaches a level with a comparison on `P`:

```sql
CREATE VIEW Views.Curve AS
SELECT MFInterpolation.POLYNOMIAL(c.DAYS_REM, c.YIELD) AS P,
       MFInterpolation.X_INDEX(P) AS X
FROM Curves.Short AS c
```

```sql
SELECT X, P FROM Views.Curve WHERE X = 4
SELECT X, P FROM Views.Curve WHERE X BETWEEN 4 AND 6
SELECT X, P FROM Views.Curve WHERE P >= 1.5
```

---

## Results that are NULL

Every curve function gives NULL for a row when it cannot compute the curve: no point has a usable value, or two points share one X. With a single point the one row has that point's Y.

---

## Example

This example reads the table `Curves.Short`, one row for each point of a short-dated yield curve: `DAYS_REM`, the days remaining, a whole number, and `YIELD`. It returns the yield for every day from the first point to the last, with its day number:

```sql
SELECT MFInterpolation.POLYNOMIAL(c.DAYS_REM, c.YIELD, 'Precision=4') AS P,
       MFInterpolation.X_INDEX(P) AS X
FROM Curves.Short AS c
```

With points at 2, 5 and 9 days the result has eight rows, the days 2 to 9, and a row's `P` at day 5 is that point's `YIELD`.

### Comparing methods

Name several curve functions on the same `x` and `y` to see them side by side, one column per method:

```sql
SELECT MFInterpolation.LINEAR(c.DAYS_REM, c.YIELD) AS LIN,
       MFInterpolation.STEP(c.DAYS_REM, c.YIELD) AS STP,
       MFInterpolation.CUBIC_SPLINE(c.DAYS_REM, c.YIELD) AS SPL,
       MFInterpolation.HERMITE(c.DAYS_REM, c.YIELD) AS HER,
       MFInterpolation.TENSION_SPLINE(c.DAYS_REM, c.YIELD, 'Tension=2.5') AS TEN,
       MFInterpolation.X_INDEX(LIN) AS X
FROM Curves.Short AS c
```

With the points `(2, 1.5)`, `(5, 2.5)`, `(8, 2.0)` and `(14, 4.0)` as `(DAYS_REM, YIELD)`, the row for X = 11 holds these values at the default precision:

| Function | Value at X = 11 |
|---|---|
| `LINEAR` | 3.0000 |
| `STEP` | 2.0000 |
| `CUBIC_SPLINE` | 2.5109 |
| `HERMITE` | 2.5000 |
| `TENSION_SPLINE` | 2.5652 (default tension), 2.7175 (`Tension=2.5`) |

---

## What this library needs in a deployment

The statement reads the points of its curve from a table, so it needs that table.

| To use | The deployment needs |
|---|---|
| Any function of the library | The MFInterpolation [function library](Function-Libraries.md). |
| Any curve function, `X_INDEX`, `X_DATE` | A table, or a view of one, whose rows hold a whole-number X and a numeric Y, named in the statement's `FROM` clause. Any content adapter can provide it. |

---

## Where to go next

- [Function Libraries](Function-Libraries.md) - calling functions from a statement.
- [SDKs](SDKs.md) - the client libraries that send statements.
