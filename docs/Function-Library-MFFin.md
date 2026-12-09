# Finance Functions (MFFin)

The `MFFin` library computes the values a trading application derives from market data: mid-price and spread, bars and moving averages over a price, and day-count fractions and coupon dates for a bond. Its functions follow their inputs, so a column recomputes as the market moves.

**Audience:** Developer.

---

## Calling the functions

Call a function by library and function name, as any [function library](Function-Libraries.md) is called. Every function returns a DECIMAL except where the Result column says otherwise.

### Quotes

| Function | Result | Meaning |
|---|---|---|
| `MFFin.MID(bid, ask [, precision])` | DECIMAL | The mid-price: the average of `bid` and `ask`. Precision 6 if omitted. |
| `MFFin.SPREAD(bid, ask [, mode [, precision]])` | DECIMAL | `ask` less `bid`. A `mode` of `'PERCENT'` or `'BPS'` gives the spread as a percentage or in basis points of the mid-price; `'ABSOLUTE'` is the default. Precision 6 if omitted. A crossed market gives a negative spread. |
| `MFFin.BOOK_IMBALANCE(bidSize, askSize [, precision])` | DECIMAL | (`bidSize` - `askSize`) / (`bidSize` + `askSize`), from -1 to 1. Precision 4 if omitted. |
| `MFFin.MICRO_PRICE(bid, bidSize, ask, askSize [, precision])` | DECIMAL | The size-weighted mid: each price is weighted by the size on the opposite side, so the price leans toward the side more likely to trade next. Precision 6 if omitted. |

### Changes

| Function | Result | Meaning |
|---|---|---|
| `MFFin.PREV(x [, precision])` | DECIMAL | The value `x` had before its most recent update. Precision 6 if omitted. |
| `MFFin.DELTA(x [, precision])` | DECIMAL | `x` less its value before its most recent update. Precision 6 if omitted. |
| `MFFin.LOG_RETURN(current, previous [, precision])` | DECIMAL | The natural logarithm of `current` / `previous`, usually written `MFFin.LOG_RETURN(x, MFFin.PREV(x))`. Precision 8 if omitted. |

### Moving averages and bands

| Function | Result | Meaning |
|---|---|---|
| `MFFin.SMA(x, n [, precision])` | DECIMAL | The simple moving average of the last `n` values of `x`. Precision 6 if omitted. |
| `MFFin.EMA(x, n [, seed [, precision]])` | DECIMAL | The exponential moving average of `x` over `n` values, with smoothing 2 / (`n` + 1). `seed` is `'first'` (the default: start from the first value) or `'sma'` (start from the simple average of the first `n` values). Precision 6 if omitted. |
| `MFFin.STDDEV(x, n [, precision])` | DECIMAL | The population standard deviation of the last `n` values of `x`. Precision 6 if omitted. |
| `MFFin.BOLLINGER_UPPER(x, n [, k [, precision]])` | DECIMAL | The simple moving average of `x` over `n` values plus `k` standard deviations. `k` is 2 if omitted. Precision 6 if omitted. |
| `MFFin.BOLLINGER_LOWER(x, n [, k [, precision]])` | DECIMAL | The same average less `k` standard deviations. |

### Bars

| Function | Result | Meaning |
|---|---|---|
| `MFFin.BAR(price, interval [, volume] [, options])` | LONG | A bar of `price` over each `interval`. Its own value is the bar's time in milliseconds since 1970, 0 until the first bar exists. Read the bar with the `BAR_` functions through its alias. |
| `MFFin.BAR_OPEN(bar [, precision])` | DECIMAL | The first price of the bar. Precision 6 if omitted. |
| `MFFin.BAR_HIGH(bar [, precision])` | DECIMAL | The highest price of the bar. Precision 6 if omitted. |
| `MFFin.BAR_LOW(bar [, precision])` | DECIMAL | The lowest price of the bar. Precision 6 if omitted. |
| `MFFin.BAR_CLOSE(bar [, precision])` | DECIMAL | The latest price of the bar. Precision 6 if omitted. |
| `MFFin.BAR_VOLUME(bar [, precision])` | DECIMAL | The total volume of the bar. NaN when the bar has no `volume` input. Precision 4 if omitted. |
| `MFFin.BAR_VWAP(bar [, precision])` | DECIMAL | The volume-weighted average price of the bar. NaN when the bar has no `volume` input. Precision 6 if omitted. |
| `MFFin.BAR_COUNT(bar)` | LONG | The number of price updates in the bar. |
| `MFFin.BAR_TIME(bar)` | LONG | The bar's time in milliseconds since 1970: its start, or its end with the `label=end` option. |
| `MFFin.BAR_STATUS(bar)` | STRING | `OPEN` for a bar still accumulating, `COMPLETE` for a finished one. |

### Dates

| Function | Result | Meaning |
|---|---|---|
| `MFFin.YEAR_FRACTION(start, end, convention)` | DECIMAL | The fraction of a year from `start` to `end` by a day-count convention, to 10 decimal places. Negative when `end` is earlier than `start`. |
| `MFFin.PREV_COUPON(date, maturity, frequency [, end_of_month])` | DATE | The last coupon date on or before `date`, counting back from `maturity`. |

---

## Rules for the arguments

**Numeric inputs.** An input is a column, a constant or another function. `precision`, wherever it is listed, is the number of decimal places of the result: a whole-number constant, not a column.

**Moving averages and bands.** `n` is a whole-number constant from 1 to 10000. The input `x` is either a plain value or a bar value. Over a plain value, each update of `x` adds a value to the window. Over a bar value such as `MFFin.BAR_CLOSE(B)`, the live bar's value replaces itself until the bar changes and is then kept, so a 20-bar average over a live close is the 19 finished closes plus the current one, recomputed on every update. `k` is a positive number constant, and `seed` a constant. The results are NaN until `n` values are available; an `EMA` with the default seed starts at once.

**Bars.** `interval` is a constant of whole seconds or minutes that divides 60, such as `'5s'`, `'30s'` or `'1m'`. `volume` is a column. Write the bar with an alias and name the alias in each `BAR_` function:

```sql
MFFin.BAR(TRDPRC_1, '1m', TRDVOL_1) AS B, MFFin.BAR_HIGH(B), MFFin.BAR_CLOSE(B)
```

`options` is a constant of comma-separated `name=value` pairs, last in the argument list:

| Option | Values | Meaning |
|---|---|---|
| `mode` | `live` (default), `complete` | `live` reports the bar in progress. `complete` reports the last finished bar. |
| `label` | `start` (default), `end` | Whether `BAR_TIME` gives the start or the end of the interval. |
| `fill` | `none` (default), `carry` | With `carry`, an interval with no update gets a bar whose prices all equal the previous close. |

A bar is taken from the first full interval after the statement starts: the interval in progress at that moment is not reported.

**YEAR_FRACTION.** `start` and `end` are each a DATE column or text written `yyyy-MM-dd`. `convention` is one of the following, written exactly, capitals included:

| Convention |
|---|
| `30/360 US` |
| `30E/360` |
| `ACT/360` |
| `ACT/365F` |
| `ACT/ACT ISDA` |

A convention written as a constant that is not one of these fails the statement. A convention that comes from a column and is not one of these gives NULL.

**PREV_COUPON.** `date` and `maturity` are each a DATE column or text written `yyyy-MM-dd`. `frequency` is the coupons per year: 1, 2, 3, 4, 6 or 12; a constant of another value fails the statement. Coupon dates are `maturity` less a whole number of periods of 12 / `frequency` months, each on the maturity's day of the month, or the month's last day when the month is shorter. No business-day adjustment is made. `end_of_month` is a BOOLEAN constant or column, false when omitted. When it is true and `maturity` is the last day of its month, every coupon date is the last day of its month. A `date` on a coupon date gives that date, and a `date` after `maturity` gives `maturity`.

**SPREAD.** `mode` is a constant: `'ABSOLUTE'`, `'PERCENT'` or `'BPS'`, in any case.

A statement with an argument outside these rules fails when it is submitted, with a message that names the function and the argument.

---

## Results that are NULL

- The numeric functions give NaN (not a number) when an input is missing or is not a number, and when the result is undefined: `LOG_RETURN` unless both prices are above zero; `BOOK_IMBALANCE` and `MICRO_PRICE` when a size is negative or both are zero; `SPREAD` in `PERCENT` or `BPS` mode when the mid-price is not above zero.
- `PREV` and `DELTA` give NaN until `x` has updated once.
- Before a bar exists, the `BAR_` functions give NaN for a decimal, 0 for a `LONG` and an empty string for `BAR_STATUS`.
- `YEAR_FRACTION` gives NULL when a date is missing or is not a date, or the convention is missing or not one of the five.
- `PREV_COUPON` gives NULL when a date is missing or is not a date, when the frequency is missing, not a whole number or not one of the six, when `end_of_month` from a column is missing, and when the coupon date would fall before year 1.

---

## Example

This example runs over the sample bond table that the [MFDate](Function-Library-MFDate.md) example uses. It finds, for each bond, the last coupon date before its settlement date and the fraction of a year accrued since, with settlement two days after today in New York:

```sql
SELECT ISIN,
       MFDate.ADD_DAYS(MFDate.TODAY('America/New_York'), 2) AS SETTLE,
       MFFin.PREV_COUPON(SETTLE, MATURITY, 2) AS LAST_COUPON,
       MFFin.YEAR_FRACTION(LAST_COUPON, SETTLE, '30/360 US') AS ACCRUED_YEARS
FROM BOND_REF
```

Semi-annual coupons fall on the maturity's day in each of two months six months apart. For a bond maturing on 15 May 2031 with settlement on 25 November 2026, `LAST_COUPON` is 15 November 2026 and `ACCRUED_YEARS` is 0.0277777778, ten days of 360.

---

## What this library needs in a deployment

Every function of this library works on the values in its own arguments, so a statement needs nothing beyond the library. The date functions are often used with the MFDate library, which supplies dates.

| To use | The deployment needs |
|---|---|
| Any function of the library | The MFFin [function library](Function-Libraries.md). |
| Quotes, changes, moving averages and bands, and bars | Nothing further. |
| `YEAR_FRACTION`, `PREV_COUPON` | Nothing further. Often used with the MFDate [function library](Function-Library-MFDate.md), whose functions give dates such as a settlement date. |

---

## Where to go next

- [Business Day Functions (MFDate)](Function-Library-MFDate.md) - dates the date functions of this library can take.
- [Function Libraries](Function-Libraries.md) - calling functions from a statement.
- [SDKs](SDKs.md) - the client libraries that send statements.
