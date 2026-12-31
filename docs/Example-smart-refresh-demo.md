# Worked Example: smart-refresh-demo

`smart-refresh-demo`, in the SDK, is a small command-line query tool: give it a session server and a SQL statement and it connects, sends the query, then refreshes the result four times a second, printing the rows and how many cells changed. For the smallest possible program, start with [A first query](Develop-JS.md#a-first-query) - this example is that same pattern with command-line options, change counting and failure handling added.

This page walks through the file section by section. The code below is the actual example, with the argument-parsing details elided as `// ...`; the complete file is in the SDK at `examples/src/smart-refresh-demo.ts`, and `bin/smart-refresh-demo.js` contains it prebuilt.

**Audience:** JavaScript and TypeScript developers who have read [JavaScript Application Development](Develop-JS.md).

---

## Running it

```
node bin/smart-refresh-demo.js --connect localhost:8900 --user guest \
     "SELECT RIC, DSPLY_NAME, BID, ASK, TRDPRC_1 FROM Quotes.RDF WHERE RIC IN ('SAB.L','BG.L')"
```

The query is the last argument; put it in double quotes so the single quotes around values reach the server unchanged. It needs Node.js 26 or later (see [Requirements](Develop-JS.md#requirements)). Press `Ctrl+C` to stop.

---

## 1. Command-line options

`parseArgs()` reads the options and treats everything else as the SQL statement:

| Option | Default | Meaning |
|---|---|---|
| `--connect` | `localhost:8900` | The session server, `host:port`; several, separated by commas, are tried in turn. |
| `--user` | empty | User name for the session. |

```typescript
function parseArgs(argv: string[]): { connectionSpecification: string; userName: string; sql: string } {
  const args = { connectionSpecification: "localhost:8900", userName: "" };
  const sqlParts: string[] = [];
  for (let i = 0; i < argv.length; i++) {
    switch (argv[i]) {
      case "--connect":
        args.connectionSpecification = argv[++i];
        break;
      // ...
      default:
        sqlParts.push(argv[i]);
    }
  }
  if (sqlParts.length === 0) {
    throw new Error("Usage: smart-refresh-demo [--connect host:port[,host:port...]] [--user u] <SQL query>");
  }
  return { ...args, sql: sqlParts.join(" ") };
}
```

---

## 2. Connect and send the query

`connect()` logs in; `getStatement()` sends the statement; `getResult()` resolves with its result once the server has answered (see [A first query](Develop-JS.md#a-first-query)). A statement that produces a view has no rows, so its result is `null`:

```typescript
const session = await connect({ connectionSpecification: args.connectionSpecification, userName: args.userName });
log(`Connected. Query: ${args.sql}`);

const statement = session.getStatement(DEFAULT_CATALOG, args.sql, ALL_ROWS);
const result = await statement.getResult();
if (result === null) {
  log("The statement produces a view: there are no rows to show.");
  session.release();
  return;
}
const columnNames = result.getColumnMetadata().map((c) => c.name);
log(`Columns: ${columnNames.join(", ")}`);
```

---

## 3. Releasing on Ctrl+C

The tool runs until interrupted. On `Ctrl+C` it releases the statement and the session, which closes their connections, before it exits:

```typescript
process.on("SIGINT", () => {
  log("Interrupted - releasing the session.");
  statement.release();
  session.release();
  process.exit(0);
});
```

---

## 4. Refreshing, and counting what changed

The application decides when its result is current (see [Live results](Develop-JS.md#live-results)): this one refreshes every 250 milliseconds. After each refresh it compares the rows with the last snapshot, by row rather than by position, prints how many cells changed, and prints the rows:

```typescript
let previous = snapshotByIdentity(result);
for (let ticks = 1; ; ticks++) {
  await new Promise((resolve) => setTimeout(resolve, REFRESH_INTERVAL_MILLIS));
  try {
    await result.refresh();
  } catch (err) {
    log(`Tick ${ticks}: refresh failed: ${err instanceof Error ? err.message : err}`);
    if (statement.getFailure() !== null) {
      session.release();
      process.exit(1);
    }
  }
  const current = snapshotByIdentity(result);
  log(`Tick ${ticks}: ${diffByIdentity(previous, current, columnNames).length} cell(s) changed${statement.getWarning() ? ` (STALE: ${statement.getWarning()})` : ""}`);
  console.table([...result]);
  previous = current;
}
```

A refresh that fails is reported and the loop carries on: a server that could not be reached is tried again at the next refresh. Only a failed statement - `getFailure()` is no longer `null` - ends the tool, because a failed statement does not recover. While the statement is degraded, `getWarning()` gives the reason, and the tool shows it after the count (see [The statement's state](Develop-JS.md#the-statements-state)).

---

## Where to go next

- [JavaScript Application Development](Develop-JS.md) - the SDK, live results, values, data state and transports.
- [Worked Example: Smart Refresh Web Demo](Example-Smart-Refresh-Web-Demo.md) - the same pattern in a browser.
- [Dynamic Data Conventions](Dynamic-Data-Conventions.md) - the field and content model behind the tables you query.
- [Glossary](Glossary.md) - definitions of the terms used here.
