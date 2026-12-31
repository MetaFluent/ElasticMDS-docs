# JavaScript Application Development

StreamLens content is also reachable from **JavaScript and TypeScript**: you connect a session, send a `SELECT`, and read the rows of its result, in Node.js or in a browser. It is the same content, and the same SQL, as the [JDBC Application Development](Develop-JDBC.md) guide; the client's shape is the Java client's - a session, its statements, and each statement's result.

**Audience:** JavaScript and TypeScript developers. No prior MetaFluent knowledge assumed.

One difference from a typical database client is worth stating up front: a result is **live**. It stays open after the query is answered, and each time your application calls `refresh()` it brings the rows up to their current values - as often as your application chooses.

---

## Requirements

The client reads date and time values as the JavaScript Temporal API's types, so it needs a runtime that has Temporal: **Node.js 26 or later**, or a current Chrome, Edge or Firefox. `connect()` refuses a runtime without it, and says so.

---

## The SDK

The client and two example applications ship in **js-metafluent-refresh-sdk**:

```
git clone --depth 1 -b dev git@github.com:MetaFluent/js-metafluent-refresh-sdk.git
```

The SDK does not yet follow the milestone/stable-branch tagging convention the JDBC and JMS SDKs do: there is no `stable` branch with real content yet and no `MILESTONE-v*`/`RELEASE-v*` tags. `dev` is the branch to clone until that changes.

The SDK contains:

- `lib/metafluent-refresh-api.tgz` - the client library (`@metafluent/refresh-api`), a single, self-contained npm package with no dependencies of its own to install.
- `bin/smart-refresh-demo.js` / `examples/src/smart-refresh-demo.ts` - a command-line example application, prebuilt and its readable source.
- `examples/web/` - a browser example application's readable source.

To build against the library:

```
npm install /path/to/lib/metafluent-refresh-api.tgz
```

To run the prebuilt command-line example against a deployment, give it the session server and a query:

```
node bin/smart-refresh-demo.js --connect mf-session:8900 --user guest \
     "SELECT RIC, DSPLY_NAME, BID, ASK, TRDPRC_1 FROM Quotes.RDF WHERE RIC IN ('SAB.L','BG.L')"
```

`mf-session` is the conventional name for the session server your application connects to. Map it to your deployment's session host - the same way the [Quick Start](Quick-Start.md) maps `mf-api-gateway` - or use the `host:port` your operator gives you. (On the single-host Quick Start the session server runs on your own machine, so `localhost:8900` works there.) The tool prints the rows four times a second as the market moves; press `Ctrl+C` to stop. The browser example ships as source only; see [Running the browser example](#running-the-browser-example) below.

---

## A first query

The smallest complete application connects a session, sends one `SELECT`, and redisplays its live result once a second:

```javascript
import { ALL_ROWS, connect, DEFAULT_CATALOG } from "@metafluent/refresh-api";

async function main() {
  // Log in through the session server (port 8900).
  const session = await connect({ connectionSpecification: "localhost:8900", userName: "guest", applicationName: "first-query" });

  // Send the statement, then wait for its answer: a result to read.
  const statement = session.getStatement(DEFAULT_CATALOG,
    "SELECT RIC, DSPLY_NAME, BID, ASK, TRDPRC_1 FROM Quotes.RDF WHERE RIC IN ('SAB.L', 'BG.L', 'REX.L', 'WG.L')", ALL_ROWS);
  const result = await statement.getResult();
  if (result === null) {
    throw new Error("The statement produces a view, not rows");
  }

  // The result is live: refresh() brings its rows up to the current values. Redisplay once a second.
  for (;;) {
    await result.refresh();
    console.table([...result]);
    await new Promise((resolve) => setTimeout(resolve, 1000));
  }
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

The steps are those of the Java client:

- **`connect()`** logs in and resolves with the `Session`. `connectionSpecification` names the session server, `host:port`; give several, separated by commas, and each connect tries them in turn. The port defaults to `8900`.
- **`session.getStatement()`** sends the statement at once and returns its `Statement`. `DEFAULT_CATALOG` and `ALL_ROWS` are the usual catalog and row limit.
- **`statement.getResult()`** resolves when the server answers: with the `Result`, or with `null` for a statement that produces a view (`CREATE VIEW`). A statement the server refuses rejects, with the server's reason.

The first refreshes can show no rows: the result learns which servers hold its rows a moment after the answer, and the rows follow. For the full command-line tool, see [Worked Example: smart-refresh-demo](Example-smart-refresh-demo.md).

---

## Live results

A result is not a one-time snapshot. `refresh()` brings every row up to its current value - rows added, changed and removed - and your application calls it when it wants current data: on a timer, when a user asks, or as fast as it can display. Between refreshes, the rows stay as they are.

Read the rows in the result's order:

- **`[...result]`** or **`for (const row of result)`** - each row as an object keyed by column name.
- **`result.getRow(index)`** - one row as an object; **`result.getRowValues(index)`** - one row as an array, in column order.
- **`result.getRowCount()`** and **`result.getColumnMetadata()`** - how many rows, and each column's `name` and `type`.

To update only what changed - flashing a cell, say - take a snapshot after each refresh and compare it with the last. A result can re-sort, so the comparison is by row, not by position:

```javascript
import { diffByIdentity, snapshotByIdentity } from "@metafluent/refresh-api";

const columnNames = result.getColumnMetadata().map((column) => column.name);
let previous = snapshotByIdentity(result);
// ... after each refresh():
const current = snapshotByIdentity(result);
for (const { row, column } of diffByIdentity(previous, current, columnNames)) {
  // row is the changed row's index in the result's order, column its column's name
}
previous = current;
```

Release a statement with `statement.release()` when you no longer need its result, and the session with `session.release()` when you are done with it; releasing the session ends its statements too.

---

## Values

Each column's value is a native JavaScript value:

| Column type | Value |
|---|---|
| `STRING`, `WIDE_STRING` | `string` |
| `BOOLEAN` | `boolean` |
| `BYTE`, `SHORT`, `INTEGER`, `FLOAT`, `DOUBLE` | `number` |
| `LONG`, `UNSIGNED_LONG` | `bigint` |
| `DECIMAL` | `string`: the value's exact decimal text, such as `"101.25"` |
| `DATE` | `Temporal.PlainDate` |
| `TIME` | `Temporal.PlainTime` |
| `DATETIME` | `Temporal.PlainDateTime` |
| `BYTE_ARRAY` | `Uint8Array` |

A `DECIMAL` is text because JavaScript has no exact decimal type: a `number` would round values such as `0.1`. Display it as it is, or parse it when you calculate with it. A decimal that is not a number reads `"NaN"`, `"Infinity"` or `"-Infinity"`.

Dates and times carry no time zone - they are the values the source sent, to the nanosecond - so they are Temporal's *plain* types, not `Date`. Their `toString()` is ISO 8601, such as `2031-05-15` or `09:30:00.25`.

A NULL column reads `null`, whatever its type: a column the server has not sent a value for, a column sent NULL, and a blank decimal or date all read the same.

---

## Data state: rows and statements

Live data can be degraded for a while: a source disconnects, or part of the cluster is recovering. As with JDBC, there is a state for each row and one for the statement as a whole.

### Each row's state

Every row carries its own state in two columns, `_STATE` and `_STATE_TEXT`. Select them by name to see them; `SELECT *` returns the table's columns without them. `_STATE` is a number and `_STATE_TEXT` says why, for display; the codes are those of [JDBC: Each row's state](Develop-JDBC.md#each-rows-state) - `1` OK, `2` STALE, `3` INVALID, `4` DENIED, `5` CLOSED.

```javascript
for (const row of result) {
  const stale = row._STATE === 2;
  console.log(row.RIC, row.BID, row.ASK, stale ? `STALE: ${row._STATE_TEXT}` : "");
}
```

A row goes STALE when its source marks the item stale, or when the client cannot refresh the rows from their server; each recovers by itself. Act on the code and display the text; the text is for people, not for parsing.

### Rows you may not read

A row you are not entitled to is still in the result, in its place, but its content is withheld: its columns read `null`. `result.getRowDenial(index)` tells such a row from one whose columns are NULL - it returns the server's reason, or `null` for a row you may read:

```javascript
for (let index = 0; index < result.getRowCount(); index++) {
  const denial = result.getRowDenial(index);
  console.log(denial === null ? result.getRow(index) : `(not entitled: ${denial})`);
}
```

An application that never asks shows such a row as empty, so ask wherever an empty row could mislead.

### The statement's state

The statement reports on itself; you do not need to select anything to see it:

- **Degraded.** `statement.getWarning()` returns the reason while the structure of the result is in doubt - for example, a query on a chain while one of its header records is stale - and `null` again when it recovers. The rows stay readable, each with its own state.
- **Failed.** `statement.getFailure()` returns the reason, and `refresh()` rejects with it. A failed statement does not recover: its rows stay as they last were. Release it, and send the statement again if you still need the data.

A good pattern is to check `getWarning()` after each refresh, and to treat a rejected `refresh()` with a non-null `getFailure()` as the end of that query.

### Connection interruptions

The client recovers from a lost connection by itself, for as long as the session lasts; your result keeps working and needs no action from your application.

- While the client reconnects, your statements are held and sent again once it has, and neither the rows nor the statement change state because of the interruption alone. If a row's data cannot be refreshed in the meantime, it goes STALE and recovers as described above.
- If StreamLens has to start your statement again after the interruption, the rows you already have stay readable, marked STALE, until the restarted statement's rows replace them.

When the session itself ends, its statements end with it: a statement already answered fails ("The session ended: ..."), and a `getResult()` still waiting rejects.

---

## Logging

The client logs what happens to its connections at two levels, as the Java client does: **WARNING** for what your application should notice, such as a refresh that cannot reach a server, and **INFO** for normal events, such as a reconnect. By default WARNING goes to `console.warn` and INFO to `console.info`. To route, filter or silence it, pass your own logger to `connect()`:

```javascript
const session = await connect({
  connectionSpecification: "mf-session:8900",
  userName: "guest",
  logger: {
    warning: (message) => myLog.warn(message),
    info: (message) => myLog.debug(message),
  },
});
```

---

## The SQL you can use

The SQL is the same as JDBC's: see [The SQL you can use](Develop-JDBC.md#the-sql-you-can-use). StreamLens analyzes the statement on its servers, so whatever a JDBC client can query, a JavaScript client can too, joins included. [Checking a statement before you run it](Develop-JDBC.md#checking-a-statement-before-you-run-it) works for any client.

---

## Browsing the tables

The session lists the tables you can query, as JDBC's `DatabaseMetaData` does: `session.getCatalogs()`, `getSchemas()`, `getTableTypes()`, `getTables()` and `getColumns()` each resolve with an array of rows, with the column names JDBC uses, narrowed by the names and patterns you pass:

```javascript
for (const column of await session.getColumns({ tableNamePattern: "%" })) {
  console.log(`${column.TABLE_SCHEM}.${column.TABLE_NAME} ${column.COLUMN_NAME} ${column.TYPE_NAME}`);
}
```

The answers are as described in [JDBC: Browsing the tables](Develop-JDBC.md#browsing-the-tables): a snapshot of the catalogue as published when you ask.

---

## Running in a browser

`connect()` uses a plain TCP socket by default, which Node.js has and a browser does not. In a browser, pass a `BrowserWebSocketTransportFactory`, and name the session server's WebSocket listener (port `8950` by default):

```javascript
import { BrowserWebSocketTransportFactory, connect } from "@metafluent/refresh-api";

const session = await connect({
  connectionSpecification: "mf-session:8950",
  userName: "guest",
  transportFactory: new BrowserWebSocketTransportFactory(),
});
```

For a page served over HTTPS, use `new BrowserWebSocketTransportFactory("wss")`; [Developing with TLS](Develop-TLS.md#the-browser-javascript-client-over-wss) has what the browser and the deployment need.

### Running the browser example

The SDK's `examples/web/` is this pattern built out into a small live-updating table with a refresh-rate control:

```
cd examples/web
npm install
npm run dev
```

Open the printed URL with a query in it:

```
http://localhost:4173/?sql=SELECT RIC, DSPLY_NAME, BID, ASK, TRDPRC_1 FROM Quotes.RDF WHERE RIC IN ('SAB.L','BG.L')
```

`examples/web/.env` (`VITE_SESSION_CONNECTION`) names the session server it connects to. The servers your page connects to need to allow the browser's origin (`http://localhost:4173` by default) - the deployment lists it in `METAFLUENT_WEB_ORIGINS`. If the connection fails, see [Security: Basics - Browser clients](Security-Basics.md#browser-clients) for what the setting means and what a refused connection looks like, and [Deployment: Advanced - Browser clients](Deployment-Advanced.md#browser-clients) for the nodes that carry it. For a section-by-section walkthrough, see [Worked Example: Smart Refresh Web Demo](Example-Smart-Refresh-Web-Demo.md).

---

## Where to go next

- [Worked Example: Smart Refresh Web Demo](Example-Smart-Refresh-Web-Demo.md) - the browser example, section by section - start here if you're building a web app.
- [Worked Example: smart-refresh-demo](Example-smart-refresh-demo.md) - the command-line query tool, section by section.
- [JDBC Application Development](Develop-JDBC.md) - query the same content with Java and JDBC.
- [Dynamic Data Conventions](Dynamic-Data-Conventions.md) - the field and content model behind the tables you query.
- [Glossary](Glossary.md) - definitions of the terms used here.
