# Function Libraries

A statement can compute values the source never sent: a mid-price, a conflation condition, a value read from another table. The functions that compute them come from **function libraries**, named sets of functions such as `MFMath` and `MFUtil`. The same functions are available to every client API, because they are part of the statement rather than of the API that sends it.

**Audience:** developers writing statements that compute derived values, whichever client API they use.

---

## The libraries

| Library | What it is for |
|---|---|
| [Math Functions (MFMath)](Function-Library-MFMath.md) | Averages, largest and smallest of several values, weighted moving averages, and random values. |
| [Utility Functions (MFUtil)](Function-Library-MFUtil.md) | Timers, update tests and conflation conditions; rounding and formatting. |
| [Finance Functions (MFFin)](Function-Library-MFFin.md) | Mid-price and spread, bars, moving averages and bands, day-count fractions and coupon dates. |
| [Business Day Functions (MFDate)](Function-Library-MFDate.md) | Dates, and business days over a calendar. |
| [Geographic Functions (MFGeo)](Function-Library-MFGeo.md) | Distances, radius and box tests, cells, regions and nearest points. |
| [Curve Interpolation Functions (MFInterpolation)](Function-Library-MFInterpolation.md) | A curve filled in between its points, one row per whole X. |

---

## Operators and built-in columns

A statement's operators need no library name. Comparisons (`=`, `<>`, `<`, `<=`, `>`, `>=`), `AND`, `OR`, `NOT`, `LIKE`, `IS NULL` and arithmetic are written as ordinary SQL, and they work over the results of library functions: `MFMath.AVG(BID, ASK) * 2 AS DOUBLE_MID`, or `MFFin.SMA(TRDPRC_1, 3) + 2 * MFFin.STDDEV(TRDPRC_1, 3) AS UPPER_BAND`. `NOT` applies to a function that returns a BOOLEAN, as in `NOT MFUtil.UPDATED(...)`. The columns `_KEY`, `_STATE` and `_STATE_TEXT` give a row's key and its state. [The SQL you can use](Develop-JDBC.md#the-sql-you-can-use) lists every operator and clause, and [Each row's state](Develop-JDBC.md#each-rows-state) describes the state columns.

---

## Calling a function

A function is called by its library's name and its own name, with its arguments in parentheses:

```sql
SELECT RIC, BID, ASK, MFMath.AVG(BID, ASK) AS MID FROM Quotes.RDF
```

A function can appear in the select list, where its value becomes a column of the result, and in the `WHERE` clause, where it decides which rows or updates are delivered. `MFUtil.UPDATED(MFUtil.TIMER(250, 'MILLISECONDS'))` in a `WHERE` clause delivers at most one update per 250 ms, as [JMS Application Development](Develop-JMS.md) shows.

Each library appears as a table of type `FUNCTION_TABLE` in the `_Functions_` schema, so tools that browse tables list the libraries with the other tables, as [Browsing the tables](Develop-JDBC.md#browsing-the-tables) describes for JDBC.

---

## Where to go next

- The page of each library above, with its functions, arguments and results.
- [SDKs](SDKs.md) - the client libraries that send statements.
