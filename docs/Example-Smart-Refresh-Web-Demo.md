# Worked Example: Smart Refresh Web Demo

The Smart Refresh web demo, in the SDK, is a small client-side web app: it reads a SQL query out
of its own URL, connects from the browser, and renders a live table that flashes cells as the
market moves, with a control for how often it refreshes. For the smallest possible program, start
with [A first query](Develop-JS.md#a-first-query) - this example is that same
`connect()`/`getStatement()`/`getResult()`/`refresh()` pattern with a browser transport, a
URL-driven query, and an actual UI built around it.

This page walks through the app section by section. The code below is the actual example, with
some argument-handling and DOM-plumbing details elided as `// ...`; the complete files are in the
SDK at `examples/web/src/main.ts`, `examples/web/src/table.ts`, and `examples/web/src/rate.ts`,
with `examples/web/index.html` as its page shell.

**Audience:** developers building a client-side web app on StreamLens, who have read
[JavaScript Application Development](Develop-JS.md).

---

## Running it

```
cd examples/web
npm install
npm run dev
```

Then open, with a query in the URL - there is no default, so this is required:

```
http://localhost:4173/?sql=SELECT RIC, DSPLY_NAME, BID, ASK, TRDPRC_1 FROM Quotes.RDF WHERE RIC IN ('SAB.L','BG.L')
```

Add `&rate=<hz>` to start at a specific refresh rate (default 4/sec); the on-page slider changes
it live afterward. Use a browser with the Temporal API, such as a current Chrome, Edge or Firefox
(see [Requirements](Develop-JS.md#requirements)).

---

## 1. Reading the query and refresh rate from the URL

Both come from the page's own query string, so a running demo's URL is itself the thing to
bookmark or send someone - there is nothing else to configure to reproduce what you're looking at:

```typescript
const params = new URLSearchParams(window.location.search);
const sql = params.get("sql");
// ...
if (!sql) {
  setStatus("no query", "error");
  queryEl.textContent = "Add a query to the URL, e.g. ?sql=SELECT RIC, BID, ASK FROM Quotes.RDF WHERE RIC IN ('VOD.L')";
  return;
}
queryEl.textContent = sql;

const initialRateHz = Number(params.get("rate")) || DEFAULT_RATE_HZ;
```

---

## 2. Connect, over WebSocket

The one difference from a Node application: pass `BrowserWebSocketTransportFactory` as
`transportFactory`, and name the session server's WebSocket listener. Browsers have no raw TCP
sockets, so `connect()`'s default transport cannot run here - this is the only connection-level
change a browser app needs to make. The server comes from `examples/web/.env`
(`VITE_SESSION_CONNECTION=mf-session:8950`); change it there for your deployment:

```typescript
let session: Session;
try {
  session = await connect({
    connectionSpecification: import.meta.env.VITE_SESSION_CONNECTION,
    userName: "guest",
    applicationName: "smart-refresh-demo",
    transportFactory: new BrowserWebSocketTransportFactory(),
  });
} catch (err) {
  setStatus("connection failed", "error");
  console.error(err);
  return;
}
```

A connection failure here is usually either the session server being unreachable, or the
browser's origin not being allowed by the server's `METAFLUENT_WEB_ORIGINS` setting - a WebSocket
handshake a server rejects on origin looks like an ordinary connection failure from the client
side. [Security: Basics - Browser clients](Security-Basics.md#browser-clients) explains the setting.

---

## 3. Send the query and render the first rows

The same pattern as [A first query](Develop-JS.md#a-first-query): `getStatement()` sends the
query, and `getResult()` resolves with its result once the server has answered - or rejects, with
the server's reason, for a query it refuses. A query that produces a view has no rows to show:

```typescript
const statement = session.getStatement(DEFAULT_CATALOG, sql, ALL_ROWS);
let result: Result | null;
try {
  result = await statement.getResult();
} catch (err) {
  setStatus("query failed", "error");
  console.error(err);
  session.release();
  return;
}
if (result === null) {
  setStatus("the query produces a view: no rows to show", "error");
  session.release();
  return;
}
const liveResult = result;

const columns = liveResult.getColumnMetadata();
const columnNames = columns.map((column) => column.name);
table.setColumns(columns);
table.render([...liveResult]);
```

`ResultTable.setColumns()`/`.render()` (`examples/web/src/table.ts`) build the table and its header row
from the result's columns:

```typescript
setColumns(columns: ColumnInfo[]): void {
  this.columns = columns;
  this.container.innerHTML = "";
  const table = document.createElement("table");
  const thead = document.createElement("thead");
  const headerRow = document.createElement("tr");
  for (const column of columns) {
    const th = document.createElement("th");
    th.textContent = column.name;
    headerRow.appendChild(th);
  }
  // ...
}
```

---

## 4. Refreshing - flashing changed cells

The page decides when its result is current (see [Live results](Develop-JS.md#live-results)): it
refreshes at the slider's rate. After each refresh it compares the rows with the last snapshot and
flashes exactly the cells that changed:

```typescript
let previous = snapshotByIdentity(liveResult);
for (;;) {
  await new Promise((resolve) => setTimeout(resolve, Math.max(1, Math.round(1000 / rateHz))));
  try {
    await liveResult.refresh();
  } catch (err) {
    console.error(err);
    if (statement.getFailure() !== null) {
      setStatus("query failed", "error");
      return;
    }
  }
  const current = snapshotByIdentity(liveResult);
  table.flashChanges([...liveResult], diffByIdentity(previous, current, columnNames));
  previous = current;
}
```

A refresh that fails is logged and the loop carries on: the next refresh tries again. Only a
failed statement - `getFailure()` is no longer `null` - stops the page, because a failed statement
does not recover.

`diffByIdentity()` compares the rows by each row's own identity, not its array position, so a
result that re-sorts with no value actually changing reports no changes at all; each change it
reports names a row's index in the *current* rows and a column's name. `flashChanges()` re-renders
the table, then adds a `flash` CSS class to each changed cell - removed and immediately re-added,
so the animation restarts even if the cell is still mid-flash from the previous refresh:

```typescript
flashChanges(rows: Row[], changed: { row: number; column: string }[]): void {
  this.render(rows);
  if (!this.flashEnabled) {
    return;
  }
  const tbody = this.requireTable().querySelector("tbody") as HTMLTableSectionElement;
  const bodyRows = tbody.querySelectorAll("tr");
  for (const { row, column } of changed) {
    const tr = bodyRows[row];
    if (!tr) {
      continue;
    }
    const columnIndex = this.columns.findIndex((c) => c.name === column);
    if (columnIndex < 0) {
      continue;
    }
    const td = tr.children[columnIndex] as HTMLTableCellElement | undefined;
    if (td) {
      flash(td);
    }
  }
}

function flash(cell: HTMLTableCellElement): void {
  cell.classList.remove("flash");
  void cell.offsetWidth; // force a reflow so the browser "forgets" the animation was running
  cell.classList.add("flash");
}
```

---

## 5. The refresh-rate control

A single slider (0-100) maps log-scaled onto `MIN_RATE_HZ`..`MAX_RATE_HZ` (`examples/web/src/rate.ts`), so
one control usefully covers both a slow trickle and a fast "Beast Mode" ceiling:

```typescript
export function hzToSlider(hz: number): number {
  const clamped = Math.min(MAX_RATE_HZ, Math.max(MIN_RATE_HZ, hz));
  const t = (Math.log(clamped) - Math.log(MIN_RATE_HZ)) / (Math.log(MAX_RATE_HZ) - Math.log(MIN_RATE_HZ));
  return Math.round(t * 100);
}

export function sliderToHz(value: number): number {
  const t = value / 100;
  return Math.exp(Math.log(MIN_RATE_HZ) + t * (Math.log(MAX_RATE_HZ) - Math.log(MIN_RATE_HZ)));
}
```

Moving the slider sets the rate the refresh loop waits by - the next wait uses it, with nothing to
restart:

```typescript
rateInput.addEventListener("input", () => {
  rateHz = sliderToHz(Number(rateInput.value));
  rateLabel.textContent = formatRate(rateHz);
  // ...
});
```

---

## 6. Releasing the session

A browser app does not get a `Ctrl+C` to catch - the page itself closing is the equivalent moment,
so it releases the statement and the session on `beforeunload`, which closes their connections:

```typescript
window.addEventListener("beforeunload", () => {
  statement.release();
  session.release();
});
```

---

## Where to go next

- [JavaScript Application Development](Develop-JS.md) - the SDK, live results, values, data state and transports.
- [Worked Example: smart-refresh-demo](Example-smart-refresh-demo.md) - the same pattern as a command-line tool.
- [Dynamic Data Conventions](Dynamic-Data-Conventions.md) - the field and content model behind the tables you query.
- [Glossary](Glossary.md) - definitions of the terms used here.
