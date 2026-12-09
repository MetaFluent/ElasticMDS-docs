# Elastic MDS

Elastic MDS is MetaFluent's elastic Market Data System: an enterprise-class platform for
distributing real-time and non-real-time content to scalable applications through the
industry-standard APIs you already know - **JMS, JDBC, and SQL**. If you know those,
you already know how to use Elastic MDS.

Elastic MDS is built on the **StreamLens** integration framework.

## Start here

**You don't have to read all of this - the guide has a short, role-specific path for each kind of reader.** See [How to Read This Guide](How-to-Read.md) to find yours. The quick version:

- **Evaluating?** [Quick Start](Quick-Start.md) - stand up a consolidated deployment with a simulator and watch data flow.
- **Architect?** [Architecture: Basics](Architecture-Basics.md), then [Architecture: Advanced](Architecture-Advanced.md).
- **Building an application?** [JMS](Develop-JMS.md) or [JDBC](Develop-JDBC.md).
- **Deploying / operating?** [Deployment: Basics](Deployment-Basics.md) and [Monitoring & Diagnostics](Operations-Monitoring.md).
- **Configuring / tuning?** [Configuration: Basics](Configuration-Basics.md).

New terms are defined in the [Glossary](Glossary.md).

## Already a MetaFluent v5 user?

Your application code is fully compatible and runs unchanged. The new [**MarketData** context](Develop-JMS.md#the-marketdata-context-explicit-generic) and topic syntax add features - see [JMS Application Development](Develop-JMS.md) and [Developing Applications](Developing-Applications.md). You may want to take a look at our other [SDKs](SDKs.md).
