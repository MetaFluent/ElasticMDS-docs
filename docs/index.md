# Elastic MDS

Elastic MDS is MetaFluent's elastic Market Data System: an enterprise-class platform for
distributing real-time and non-real-time content to scalable applications through the
industry-standard APIs you already know - **JMS, JDBC, and SQL**. If you know those,
you already know how to use Elastic MDS.

Elastic MDS is built on the **StreamLens** integration framework.

## Start here

Each group of readers has a short route through this guide; [How to Read This Guide](How-to-Read.md) lays out each one in full. To see a system running first, the [Quick Start](Quick-Start.md) stands one up with a simulator in about 20 minutes.

### Developers

MetaFluent makes it easy for you to build complex applications.

- [Developing Applications](Developing-Applications.md) - the SDKs, how content is addressed, and values computed from it.
- [JMS](Develop-JMS.md), [JDBC](Develop-JDBC.md) or [JavaScript](Develop-JS.md) - choose the SDK for your preferred language; each has a worked example.
- [Function Libraries](Function-Libraries.md) - use inline computations to simplify your application development and make it more scalable and resilient.

**Already a MetaFluent v5 user?** Your application code is fully compatible and runs unchanged. The new [**MarketData** context](Develop-JMS.md#the-marketdata-context-explicit-generic) and topic syntax add features - see [JMS Application Development](Develop-JMS.md) and [Developing Applications](Developing-Applications.md). You may want to take a look at our other [SDKs](SDKs.md).

### Architects

MetaFluent gives you one set of services to deploy at any scale, from a single image to an elastic, resilient cluster.

- [Architecture: Basics](Architecture-Basics.md), then [Architecture: Advanced](Architecture-Advanced.md) - choose the topology, resilience and scaling that fit your requirements.
- [Deployment: Basics](Deployment-Basics.md) and the [Image Catalog](Image-Catalog.md) - assemble a deployment from the images that match the roles you need.
- [Access Control](Access-Control.md) and [Security: Basics](Security-Basics.md) - decide who may connect and what they may read, and protect the deployment itself.
- [Configuration: Basics](Configuration-Basics.md) - configure a deployment for your environment and see what is in effect.

### Operators

MetaFluent gives you a centralized, fine-grained view of the entire deployment.

- [Monitoring & Diagnostics](Operations-Monitoring.md) - see whether the deployment is healthy, which part is not, and why.
- [Logging](Operations-Logging.md) and the [Log Message Reference](Log-Message-Reference.md) - query the logs of every component from one place, and look up what each alert means and what to do about it.
- [Troubleshooting & FAQ](Operations-Troubleshooting.md) - go from a symptom to its cause and remedy.
- [REST API](REST-API.md) - script your own checks and build tooling around the deployment.

New terms are defined in the [Glossary](Glossary.md).
