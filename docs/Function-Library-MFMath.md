# Math Functions (MFMath)

The `MFMath` library does arithmetic across several values: the average of a few fields, the largest or smallest of them, a weighted moving average, and a random value that changes on a timer. Use it for values such as a mid-price or a high and low across feeds.

**Audience:** Developer.

---

## Calling the functions

Call a function by library and function name, as any [function library](Function-Libraries.md) is called. Every function returns a DECIMAL.

| Function | Result | Meaning |
|---|---|---|
| `MFMath.AVG(x1, ..., xn)` | DECIMAL | The average of its numeric inputs. It recomputes when any input updates. The average of decimals is exact: see [Precision](#precision). |
| `MFMath.MAX(x1, ..., xn)` | DECIMAL | The largest of the current values of its inputs, with one input or more. The values are compared exactly, and the result is the winning input as it is, at its own number of decimal places. Of equal inputs, the first (leftmost) is the result. |
| `MFMath.MIN(x1, ..., xn)` | DECIMAL | The smallest of the current values of its inputs, by the same rules as `MAX`. |
| `MFMath.WMA(value, weight, length [, precision])` | DECIMAL | A weighted moving average: the sum of weight times value over the last `length` updates, divided by the sum of the weights. |
| `MFMath.RAND(low, high [, places [, period [, unit]]])` | DECIMAL | A random value from `low` to `high` inclusive with `places` decimal places (0 if omitted), uniformly distributed. It takes a new value every `period` (1000 if omitted) of `unit` (`MILLISECONDS` if omitted). |

The inputs of `AVG`, `MAX`, `MIN` and `WMA` are columns, constants or other expressions, and any number of them mix freely: `MFMath.MAX(BID, ASK, 100)`.

---

## Rules for the arguments

- `precision` in `WMA` is the number of decimal places of the result. It is a whole-number constant, not a column.
- Every argument of `RAND` is a constant. `low` and `high` are numbers with `low` not greater than `high`; `places` is a whole number from 0 to 19; `period` is a positive whole number of at least one millisecond in `unit`; `unit` is text such as `'MILLISECONDS'` or `'SECONDS'`.
- A statement with arguments outside these rules fails when it is submitted, with a message that names the function and the argument.
- Arithmetic operators work over a function's result: `MFMath.AVG(BID, ASK) * 2`.

---

## Precision

`AVG` and `WMA` calculate in decimal when their inputs are decimals or whole numbers:

- `AVG` gives six more decimal places than its most precise input, up to 19, the same as the `/` operator. The average of 10.01 and 10.00 is 10.00500000. Use [`MFUtil.ROUND`](Function-Library-MFUtil.md) for fewer places.
- `WMA` rounds its result once, to `precision`.
- Both round a half to the even neighbour: 0.005 at two places is 0.00, and 0.015 is 0.02.

When an input is a DOUBLE or a FLOAT, the calculation is in floating point.

---

## Results that are NULL

`MAX` and `MIN`:

- A NULL input is ignored, as is an input that is NaN (not a number). When every input is NULL the result is NULL.
- When every input that is not NULL is NaN, the result is NaN.
- An infinity is an ordinary extreme: positive infinity is above every number and negative infinity below.

`AVG` and `WMA`:

- `AVG` is NULL when any of its inputs is NULL. The NULL input is not left out of the average.
- `WMA` is NULL while a NULL value or a NULL weight is in its window, and gives a number again once the window has moved past it.
- When NULL and NaN inputs come together, the result is NULL.

---

## Example

This statement gives each quote's mid-price and the highest of its bid, ask and last trade:

```sql
SELECT RIC, MFMath.AVG(BID, ASK) AS MID, MFMath.MAX(BID, ASK, TRDPRC_1) AS HIGHEST
FROM Quotes.RDF
WHERE RIC IN ('VOD.L', 'BT.L')
```

Both columns follow their inputs: a new `BID` recomputes `MID` and `HIGHEST`.

---

## What this library needs in a deployment

Every function of this library works on the values in its own arguments.

| To use | The deployment needs |
|---|---|
| Any function of the library | The MFMath [function library](Function-Libraries.md). |
| `AVG`, `MAX`, `MIN`, `WMA`, `RAND` | Nothing further. |

---

## Where to go next

- [Function Libraries](Function-Libraries.md) - calling functions from a statement.
- [SDKs](SDKs.md) - the client libraries that send statements.
