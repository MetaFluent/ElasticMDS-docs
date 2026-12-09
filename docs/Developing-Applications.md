# Developing Applications

An application reaches Elastic MDS content through one of the SDKs, addresses that content by name, and can ask for values computed from it. This section covers each of those in turn.

**Audience:** developers building applications on Elastic MDS. No prior MetaFluent knowledge assumed.

---

## What this section covers

| Part | What it gives you |
|------|-------------------|
| [SDKs](SDKs.md) | The client libraries: JMS for streaming subscriptions, JDBC and JavaScript for live SQL queries. Each has a guide and worked examples. |
| Topic Name Contexts | How content and entitlement checks are addressed and read over JMS: the [Market Data Context](Dynamic-Data-Conventions.md) and the [Entitlements Context](Entitlements-Context.md). |
| [Function Libraries](Function-Libraries.md) | Functions a statement can call to compute values from content, whichever SDK it uses. |
| Security | Connecting to a deployment that serves TLS: [Developing with TLS](Develop-TLS.md). |

---

## Where to start

- **Subscribing to streaming content?** Start with [JMS Application Development](Develop-JMS.md).
- **Querying with SQL from Java?** Start with [JDBC Application Development](Develop-JDBC.md).
- **Building for the browser or Node.js?** Start with [JavaScript Application Development](Develop-JS.md).
- **Moving a MetaFluent v5 application?** It runs unchanged; see [Compatibility with v5](Develop-JMS.md#compatibility-with-v5).

---

## Where to go next

- [SDKs](SDKs.md) - choosing a client library.
- [Function Libraries](Function-Libraries.md) - computed values in statements.
- [Access Control](Access-Control.md) - how access to content is decided.
