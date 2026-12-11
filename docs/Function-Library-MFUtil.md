# Utility Functions (MFUtil)

The `MFUtil` library holds general-purpose functions: a timer that ticks on a fixed period, a test for whether an input just updated, and functions that round and format values. Its best-known use is conflation, which limits a subscription to one message per period.

**Audience:** Developer.

---

## Calling the functions

Call a function by library and function name, as any [function library](Function-Libraries.md) is called.

| Function | Result | Meaning |
|---|---|---|
| `MFUtil.TIMER([time [, unit]])` | INTEGER | Ticks every `time` of `unit`: 1 on the tick, 0 otherwise. `time` is 1000 and `unit` is `'MILLISECONDS'` when omitted. `unit` is text naming a time unit such as `'MILLISECONDS'` or `'SECONDS'`. |
| `MFUtil.UPDATED(x1, ..., xn)` | BOOLEAN | True when any of its inputs updated in the current update event, otherwise false. |
| `MFUtil.ROUND(x, places [, mode])` | DECIMAL | `x` rounded to `places` decimal places. `places` is a whole number from -19 to 19: a negative number rounds to tens, hundreds and so on. `mode` is optional text: `'HALF_UP'` (the default; a half goes away from zero) or `'HALF_EVEN'` (a half goes to the even neighbour). The result is a number with exactly `places` places, so it still sorts and compares. |
| `MFUtil.FORMAT(value, pattern)` | STRING | `value` as text by `pattern`. A number takes a Java number pattern such as `'#,##0.00'` and is rounded half up. A DATE takes a Java date pattern such as `'yyyy/MM/dd'`, with English month and day names. The text is the same wherever the statement runs: numbers use a point for decimals and a comma for grouping. |

`NOT MFUtil.UPDATED(...)` is supported.

---

## Timers

A timer ticks at clock-aligned times: every statement with the same period ticks at the same moments. `MFUtil.TIMER(250, 'MILLISECONDS')` ticks at every quarter-second boundary of the clock.

Put a timer inside `UPDATED` to make it a condition: `MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS'))` is true on each tick. In a `WHERE` clause the statement then holds updates and delivers the fields that changed, as one message, on each tick. Add an input to deliver on its changes too: `MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS'), TRDPRC_1)` delivers on each tick and on every update of `TRDPRC_1`.

---

## Rounding and formatting

`places`, `mode` and `pattern` are constants written in the statement, not columns. `mode` is written exactly `'HALF_UP'` or `'HALF_EVEN'`, in capitals. Rounding is done in decimal, so `MFUtil.ROUND(1.005, 2)` is 1.01.

`FORMAT` formats numbers and dates. Text is not formatted, even text that reads as a date: give `FORMAT` a DATE, for example the result of `MFDate.ADD_DAYS`.

A statement is checked when it is analyzed, and a mistake is refused then with a message that names the function, the argument, the column and the column's type:

- a pattern that is not valid;
- a column of the wrong type: `ROUND` takes a number; `FORMAT` takes a number or a DATE;
- a pattern that does not suit the column's type, such as a date pattern for a DECIMAL column.

---

## Results that are NULL

When an input is NULL the result is NULL: for `ROUND` a blank number, for `FORMAT` empty text. Where a column's type is known only when its values arrive, a value that is not a number, or for `FORMAT` not a number or a DATE, also gives NULL.

---

## Examples

This [JMS selector](Develop-JMS.md#selectors) delivers `BID`, `ASK` and `TRDPRC_1` at most four times a second, and immediately whenever `TRDPRC_1` changes:

```
BID,ASK,TRDPRC_1 WHERE MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS'), TRDPRC_1)
```

The same condition works in the `WHERE` clause of a SQL statement over `Quotes.RDF`.

This statement gives each instrument's mid-price rounded to two places, as a number and as text with grouping:

```sql
SELECT RIC,
       MFUtil.ROUND(MFMath.AVG(BID, ASK), 2) AS MID,
       MFUtil.FORMAT(MFUtil.ROUND(MFMath.AVG(BID, ASK), 2), '#,##0.00') AS MID_TEXT
FROM Quotes.RDF
```

A mid-price of 1234567.125 gives `MID` 1234567.13 and `MID_TEXT` `1,234,567.13`. A date is formatted the same way: `MFUtil.FORMAT(MFDate.ADD_DAYS(TRADE_DATE, 1), 'dd MMM yyyy')` gives `26 Nov 2026` for a trade date of 2026-11-25.

---

## What this library needs in a deployment

Every function of this library works on the inputs in its own arguments and on the clock. The examples above also call `MFMath` and `MFDate`, which are libraries of their own.

| To use | The deployment needs |
|---|---|
| Any function of the library | The MFUtil [function library](Function-Libraries.md). |
| `TIMER`, `UPDATED`, `ROUND`, `FORMAT` | Nothing further. |

---

## Where to go next

- [Function Libraries](Function-Libraries.md) - calling functions from a statement.
- [SDKs](SDKs.md) - the client libraries that send statements.
