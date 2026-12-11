# Curve Interpolation Functions (MFInterpolation)

The `MFInterpolation` library fills in a curve between the points a table holds. A statement with `POLYNOMIAL` returns a row for every whole X from the smallest point to the largest, each with the curve's value there, so a yield curve given at a few maturities becomes a yield for every day.

**Audience:** Developer.

---

## Calling the functions

Call a function by library and function name, as any [function library](Function-Libraries.md) is called.

| Function | Result | Meaning |
|---|---|---|
| `MFInterpolation.POLYNOMIAL(x, y [, options])` | DECIMAL | The value at each row's X of the Lagrange polynomial through the points `(x, y)` of the input rows. `x` is a whole number. `options` is a constant such as `'Precision=4'`, the number of decimal places of the result, 4 if omitted. |
| `MFInterpolation.X_INDEX(curve)` | INTEGER | The X of the row, the whole number the value was computed at. |
| `MFInterpolation.X_DATE(curve)` | DATE | The X of the row as a date: today in the server's time zone plus X days. |

`curve` is the alias of the `POLYNOMIAL` column.

---

## What a statement returns

An interpolation statement generates its rows. The rows of the table in its `FROM` clause are the points of the curve, one point per row, and the statement returns one row for each whole X from the smallest X among them to the largest, not one row per point.

```sql
SELECT MFInterpolation.POLYNOMIAL(c.DAYS_REM, c.YIELD) AS P,
       MFInterpolation.X_INDEX(P) AS X
FROM Curves.Short AS c
```

With points at X = 2, 5 and 9, the statement returns the rows for X = 2, 3, 4, 5, 6, 7, 8 and 9. The curve passes through every point, so at X = 5 the value is that point's `YIELD`. A row's key is its X.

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
- `X_INDEX` and `X_DATE` name the alias of the `POLYNOMIAL` column, and the order of the select items is free. They take the alias, not a column of the table.
- `options` is a text constant. `Precision=N` sets the decimal places, a whole number from 0 to 19.

### A view of the curve

A view keeps a curve for queries. The view's key is X, a whole number, so a day is found by its number, a range of days with `BETWEEN`, and the points where the value reaches a level with a comparison on `P`:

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

`POLYNOMIAL` gives NULL for a row when it cannot compute the curve: no point has a usable value, or two points share one X.

---

## Example

This example reads the table `Curves.Short`, one row for each point of a short-dated yield curve: `DAYS_REM`, the days remaining, a whole number, and `YIELD`. It returns the yield for every day from the first point to the last, with its day number:

```sql
SELECT MFInterpolation.POLYNOMIAL(c.DAYS_REM, c.YIELD, 'Precision=4') AS P,
       MFInterpolation.X_INDEX(P) AS X
FROM Curves.Short AS c
```

With points at 2, 5 and 9 days the result has eight rows, the days 2 to 9, and a row's `P` at day 5 is that point's `YIELD`.

---

## What this library needs in a deployment

The statement reads the points of its curve from a table, so it needs that table.

| To use | The deployment needs |
|---|---|
| Any function of the library | The MFInterpolation [function library](Function-Libraries.md). |
| `POLYNOMIAL`, `X_INDEX`, `X_DATE` | A table, or a view of one, whose rows hold a whole-number X and a numeric Y, named in the statement's `FROM` clause. Any content adapter can provide it. |

---

## Where to go next

- [Function Libraries](Function-Libraries.md) - calling functions from a statement.
- [SDKs](SDKs.md) - the client libraries that send statements.
