# Timer and Update Functions (MFUtil)

The `MFUtil` library controls when a statement delivers: a timer that ticks on a fixed period, a test for whether an input just updated, and the value an input had before its latest update. Its best-known use is conflation, which limits a subscription to one message per period.

**Audience:** Developer.

---

## Calling the functions

Call a function by library and function name, as any [function library](Function-Libraries.md) is called.

| Function | Result | Meaning |
|---|---|---|
| `MFUtil.TIMER([time [, unit]])` | INTEGER | Ticks every `time` of `unit`: 1 on the tick, 0 otherwise. `time` is 1000 and `unit` is `'MILLISECONDS'` when omitted. `unit` is text naming a time unit such as `'MILLISECONDS'` or `'SECONDS'`. |
| `MFUtil.UPDATED(x1, ..., xn)` | BOOLEAN | True when any of its inputs updated in the current update event, otherwise false. |
| `MFUtil.RIPPLE(x)` | DECIMAL | The value `x` had before its most recent update. |

`NOT MFUtil.UPDATED(...)` is supported.

---

## Timers

A timer ticks at clock-aligned times: every statement with the same period ticks at the same moments. `MFUtil.TIMER(250, 'MILLISECONDS')` ticks at every quarter-second boundary of the clock.

Put a timer inside `UPDATED` to make it a condition: `MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS'))` is true on each tick. In a `WHERE` clause the statement then holds updates and delivers the fields that changed, as one message, on each tick. Add an input to deliver on its changes too: `MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS'), TRDPRC_1)` delivers on each tick and on every update of `TRDPRC_1`.

---

## Example

This [JMS selector](Develop-JMS.md#selectors) delivers `BID`, `ASK` and `TRDPRC_1` at most four times a second, and immediately whenever `TRDPRC_1` changes:

```
BID,ASK,TRDPRC_1 WHERE MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS'), TRDPRC_1)
```

The same condition works in the `WHERE` clause of a SQL statement over `Quotes.RDF`.

---

## What this library needs in a deployment

Every function of this library works on the inputs in its own arguments and on the clock.

| To use | The deployment needs |
|---|---|
| Any function of the library | The MFUtil [function library](Function-Libraries.md). |
| `TIMER`, `UPDATED`, `RIPPLE` | Nothing further. |

---

## Where to go next

- [Function Libraries](Function-Libraries.md) - calling functions from a statement.
- [SDKs](SDKs.md) - the client libraries that send statements.
