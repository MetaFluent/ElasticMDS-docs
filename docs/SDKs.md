# SDKs

StreamLens content is the same whichever client library reads it. The SDKs differ in how an application asks for it and how the content arrives.

**Audience:** developers choosing a client library for an application. No prior MetaFluent knowledge assumed.

---

## The SDKs

| SDK | How the application works | Start here |
|-----|---------------------------|------------|
| JMS | Subscribes to topics with the standard JMS API (`javax.jms` or `jakarta.jms`); content is streamed to the application as messages. | [JMS Application Development](Develop-JMS.md) |
| JDBC | Runs a `SELECT` through the MetaFluent JDBC driver and reads rows from a `ResultSet` that stays live. | [JDBC Application Development](Develop-JDBC.md) |
| JavaScript | Runs the same SQL from JavaScript or TypeScript, in Node.js or a browser, with a live result the application refreshes when it chooses. | [JavaScript Application Development](Develop-JS.md) |

Every SDK can call the functions of the [Function Libraries](Function-Libraries.md), and every SDK connects to a deployment that serves TLS in the way [Developing with TLS](Develop-TLS.md) describes.

---

## Worked examples

- JMS: [SimpleSubscriber](Example-SimpleSubscriber.md).
- JDBC: [JDBCTestApp](Example-JDBCTestApp.md) and [JDBCMetadataApp](Example-JDBCMetadataApp.md).
- JavaScript: [smart-refresh-demo (command line)](Example-smart-refresh-demo.md) and [Smart Refresh Web Demo (browser)](Example-Smart-Refresh-Web-Demo.md).

---

## Where to go next

- [Developing Applications](Developing-Applications.md) - the rest of this section.
- [Function Libraries](Function-Libraries.md) - computed values in statements.
