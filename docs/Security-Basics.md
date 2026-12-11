# Security: Basics

StreamLens's security is best understood as a set of distinct **surfaces**, each secured on its own terms. This page covers the **operational** surfaces - administrative / REST access, cluster-internal traffic, transport, browser clients, and deployment secrets. How applications prove who they are and what content they may see - client authentication and entitlements - is covered separately in **[Access Control](Access-Control.md)**. The mechanisms behind these surfaces - how personal tokens work, the machine-to-machine channel, and single sign-on - are in **[Security: Advanced](Security-Advanced.md)**.

**Audience:** Architect, Operator.

---

## Administrative and REST access

The REST **control plane** - the gateway surface that reads state and statistics and controls runtime settings (see [REST API](REST-API.md)) - is authenticated with **API tokens**. This is the management plane; client access to content is governed by client authentication and entitlements (see [Access Control](Access-Control.md)).

**Using a token.** A caller presents its token as a bearer credential on each REST call, and the gateway validates it before serving the request; every endpoint requires one:

```
Authorization: Bearer mft_...
```

**Permissions (scopes).** Most deployments use two levels:

- **read-only** (`*:read`) - read all state and statistics, change nothing.
- **full** (`*:*`) - read and control.

For finer control, a token can be scoped to a specific area and action - for example, a token allowed only to raise logging levels - with a scope of the form `<api>[.<object>]:<action>`. Scopes derive from the existing API structure, so there is nothing to configure per endpoint.

**Issuing and managing tokens.** Tokens are **operator-issued**, one per person or automation, per cluster. The value is shown **once** when the token is minted and stored only as a hash - it cannot be recovered, only reissued - and an operator can grant only the access they themselves hold; tokens carry an expiry. Issuing, granting, revoking, and the single sign-on login are done through the token administration interface, hosted by the API Gateway - see **[API Token Administration](API-Token-Administration.md)**.

---

## Cluster-internal access

Nodes also communicate with each other - registration, keep-alive, and internal lookups pass between a node and the API Gateway on a **separate internal channel**, kept apart from the client-facing and REST surfaces. Traffic on this channel is authenticated with a **cluster machine secret**: a single value that every node holds an identical copy of. A node presents it on each internal request, and the gateway verifies it.

The internal channel follows the same presence-based rule as the token surface: where the machine secret is provisioned, the channel **requires** it; where it is absent, the channel is open. Provisioning the secret is the act that turns cluster-internal authentication on.

A node whose machine secret is missing, or does not match the cluster, is refused on the internal channel and reports itself as **non-functional** rather than run half-authenticated - a misconfiguration fails visibly (see [Operations: Monitoring](Operations-Monitoring.md)).

### Provisioning the machine secret

The machine secret is generated **once for the whole cluster**, and the same value is placed on **every** node. Generate it from the `deploy-mf-api-gateway` deployment, giving it the file to write - by default `./data/security/machine/machine.secret` (`./data` is the node's data directory, which the gateway reads as `$(METAFLUENT_DATA_DIR)/security/machine/machine.secret`):

```bash
cd deploy-mf-api-gateway
scripts/generate-machine-secret ./data/security/machine/machine.secret
```

The secret is written to that file and printed once. The tool refuses to overwrite an existing secret, since the value is cluster-wide and generated only once. If your deployment keeps its data directory elsewhere, give that path instead - see [Configuration: Reference](Configuration-Reference.md).

Put that **same** value at `security/machine/machine.secret` under every other node's data directory, before the node starts:

- **Kubernetes** - one Secret, mounted into every pod at that path.
- **File-based** - copy the value to each node's data directory (see [Deployment: Without Docker](Deployment-Without-Docker.md)).

Do not run the generator per node: a second run produces a different value, and a node holding the wrong value cannot join. Rotating the secret is an all-nodes operation - generate a new value, distribute it everywhere, and restart the cluster.

A site that manages its own secrets can place its own value at the same path instead.

---

## Transport security

StreamLens can encrypt and authenticate every connection it serves or makes: client APIs (JMS, JDBC), browser clients over secure WebSockets, the connections between nodes, the API gateway's two doors and the single sign-on doorway. TLS is off by default and you turn it on connection by connection, with an **offered** mode that lets plaintext and TLS clients share a port while you migrate. Certificates and host names are always verified. See **[Architecture: TLS](Architecture-TLS.md)** for the model, **[Deployment: TLS](Deployment-TLS.md)** to set it up, and **[Configuration: TLS](Configuration-TLS.md)** for the settings.

---

## Browser clients

Browser applications connect to StreamLens over WebSocket, and a browser opens that connection with the user's own network position. StreamLens therefore lets you decide which web applications may open a session: a server accepts a browser connection only from an **origin** you have listed. Any other page the user visits cannot open a session to the cluster.

**An origin is a web server, not an application.** It is the scheme, host and port the page is served from, so one entry covers every application that organization serves from that address. The decision for a deployment is where you serve your market-data web applications from. A production list is normally one or two entries that rarely change; during development it is one entry per development server.

**The list.** The setting is `webSocketServer.allowedOrigins`, which takes its value from the `METAFLUENT_WEB_ORIGINS` environment variable. Give it a comma-separated list of origins in the form `scheme://host[:port]`:

```bash
METAFLUENT_WEB_ORIGINS=https://app.example.com,https://portal.example.com
```

- An entry is the origin alone: no path and no trailing slash. A browser leaves the port out of the origin when it is the scheme's default (443 for `https`, 80 for `http`), so leave it out of the entry too.
- A page matches an entry when the two are identical, ignoring upper and lower case. Wildcards are not supported; list each origin.
- Spaces around entries and empty entries are ignored.
- The same check applies to plain `ws://` and to secure `wss://` connections.

**Empty means closed.** The list is empty until you set it, and a server with an empty list refuses every browser connection. A connection that sends no origin is refused as well.

**What a rejected browser sees.** The server answers the WebSocket upgrade with HTTP 403 and closes the connection. To the page's script this looks like an ordinary connection failure, with no more specific error. The server's log carries the reason: a line at INFO level beginning `WebSocket: rejected upgrade request`, which names the origin it received and the list it checked against. At start-up a server with an empty list logs that every browser connection will be rejected.

**What it does not cover.** The check applies to the servers' WebSocket listeners. Applications that connect to the servers' TCP listeners, such as JMS and JDBC applications, are not affected. The API gateway has its own allowed-origins list for the dashboard's cross-origin calls to the REST API; it is a separate setting.

Which nodes need the setting in each deployment is in [Deployment: Advanced](Deployment-Advanced.md#browser-clients). The developer's view is in [JavaScript Application Development](Develop-JS.md#running-the-browser-example).

---

## Deployment secrets

Some deployment settings are genuine secrets - for example the **database username and password** a content adapter uses to connect to its source, such as the RDBMS adapter's JDBC credentials. Secrets like these are supplied through the deployment's configuration and environment variables, and must be kept **out of source control**. The **cluster machine secret** (see [Cluster-internal access](#cluster-internal-access)) is another such secret. See [Configuration: Basics](Configuration-Basics.md) and [Deployment: Basics](Deployment-Basics.md).

---

## Related pages

- [Security: Advanced](Security-Advanced.md) - the mechanisms behind these surfaces: the token model, the machine door, and single sign-on.
- [Deployment: Advanced](Deployment-Advanced.md#browser-clients) - which nodes carry the browser-origin setting.
- [Architecture: TLS](Architecture-TLS.md) - encrypting and authenticating connections with TLS.
- [Access Control](Access-Control.md) - client authentication and the entitlements (authorization) framework.
- [API Token Administration](API-Token-Administration.md) - issuing and managing REST tokens.
- [Deployment: Basics](Deployment-Basics.md) - network placement of the gateway.
- [REST API](REST-API.md) - the control plane these protections apply to.
