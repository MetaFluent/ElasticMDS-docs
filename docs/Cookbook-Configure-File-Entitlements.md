# Configuration Cookbook: File-Based Entitlements

File-based entitlements decide what each user may read and write from permissions files. They suit testing, demonstrations and evaluations, where a DACS daemon or another entitlements system is not at hand. The permissions files live in one place, the mf-admin deployment, which makes them available to all projectors. A content adapter is entitled by the permissions file it names, so market data, Socrata data and database tables can each have their own grants.

**Audience:** Operator.
**Prerequisites:** a running deployment. For the concepts, see [Access Control](Access-Control.md).

---

## How it works

- Each permissions file is an **authorization provider**, named as the file is without its extension. `FILE-AUTHZ-MARKETDATA.txt` is the provider `FILE-AUTHZ-MARKETDATA`.
- The files are in `deployment-config/resources/simple-authnz/` of the **mf-admin** deployment, or of **mf-mds-consolidated** in a consolidated deployment. Every `*.txt` file there is a permissions file.
- mf-admin makes the files available to all projectors, which follow them: a projector receives each file when it starts, and again whenever the file is saved or a new one is added. Projectors carry no permissions file of their own.
- Each content adapter names the provider it uses. An adapter that names a provider waits until its projector has received the permissions file, then serves data.
- A user is identified by the name the application signs in with.

MetaFluent ships one permissions file, `FILE-AUTHZ-MARKETDATA.txt`, as an example to edit or replace.

---

## The permissions file

One grant per line. Lines starting with `#` are comments.

```
NAME:user:service:item-expression:permission
CODE:user:service:code-expression:permission
```

| Field | Value |
|---|---|
| `NAME` / `CODE` | `NAME`: the expression matches item names. `CODE`: it matches the entitlement codes items carry. |
| `user` | The user the grant is for. |
| `service` | The table the grant covers, by its name without the catalog and schema: `RDF` for `Quotes.RDF`. |
| `item-expression` | A regular expression, matched anywhere in the item name: `VOD.L`, or `.*` for every item. To match exactly one name, anchor it and escape its dots: `^VOD\.L$`. |
| `code-expression` | Codes and code ranges, comma separated: `5625`, `100-200`, `100-`. |
| `permission` | `r` (read), `rw` (read and write), `create`, or empty: the items are denied. |

An example, for two users of the `RDF` table:

```
# alice reads every RDF item
NAME:alice:RDF:.*:r
# bob reads every RDF item except VOD.L
NAME:bob:RDF:VOD.L:
NAME:bob:RDF:.*:r
```

A grant for specific items takes precedence over a grant whose expression contains `.*`, wherever the two lines are in the file. bob's first line denies him `VOD.L`, and his second grants him every other item. The same works the other way: `NAME:bob:RDF:VOD.L:rw` beside `NAME:bob:RDF:.*:r` lets bob write `VOD.L` and read the rest.

A user with no grant for a table is refused all of it.

When an item carries an entitlement code, the `CODE` grants decide for it; an item without a code is decided by the `NAME` grants. To decide every item by name, set `codeBasedPermsDisabled` to `true` (see [Settings](#settings)).

---

## Steps

1. **Write a permissions file for each set of grants.** Put the files in `deployment-config/resources/simple-authnz/` of the mf-admin deployment (mf-mds-consolidated in a consolidated deployment), named after the provider, for example:

   ```
   deployment-config/resources/simple-authnz/FILE-AUTHZ-MARKETDATA.txt
   deployment-config/resources/simple-authnz/FILE-AUTHZ-SOCRATA.txt
   ```

2. **Point each content adapter at its provider.** The setting is in the adapter's file under the projector's `settings/` (see [Configuration: Basics](Configuration-Basics.md)). It ships as `NO-AUTHZ`, which lets every user read everything:

   | Adapter | Setting |
   |---|---|
   | ETA | `com.metafluent.blueprint.rtc.content.adapter.eta.manager.contentAuthorizationProviderName` |
   | MAMA | `com.metafluent.blueprint.rtc.content.adapter.mama.adapter.contentAuthorizationProviderName` |
   | Socrata | `com.metafluent.blueprint.rtc.content.adapter.socrata.socrataAdapter.contentAuthorizationProviderName` |
   | Database (RDBMS) | `com.metafluent.blueprint.rtc.content.adapter.rdbms.rdbmsAdapter.contentAuthorizationProviderName` |
   | Business calendars | `com.metafluent.blueprint.rtc.content.adapter.calendar.calendarAdapter.contentAuthorizationProviderName` |
   | Page feeds (files) | `com.metafluent.blueprint.rtc.content.adapter.files.filesAdapter.contentAuthorizationProviderName` |
   | Database metadata | `com.metafluent.blueprint.rtc.content.adapter.dbm.dbmAdapter.contentAuthorizationProviderName` |

   The compute tier's pub-sub adapter ships as `PROXY-AUTHZ`: it checks each user's subscriptions with the projectors it reads from, so the provider each of their adapters names decides in the compute tier as well. Its setting is `com.metafluent.blueprint.rtc.content.adapter.mfpubsub.pubsubContent.contentAuthorizationProviderName`.

   For the ETA adapter of a market-data projector:

   ```
   com.metafluent.blueprint.rtc.content.adapter.eta.manager.contentAuthorizationProviderName=FILE-AUTHZ-MARKETDATA
   ```

3. **Start, or restart, the deployment.** The adapters wait for their permissions files, then serve data under them.

---

## Changing the grants

Save the permissions file in mf-admin. Every projector receives the saved file and puts it in force: users who lose access to an item are told `DENIED` on it and receive no more of it, and new grants apply to subscriptions made after the change. A file that does not parse is not made available: the grants in force stay, and mf-admin logs `MF-SEC-003` naming the file and the line (see the [Log Message Reference](Log-Message-Reference.md)).

A new `*.txt` file saved in the directory is a new provider, ready for an adapter to name.

---

## Changing the grants over REST

The grants can also be listed and changed over REST, for a test or a demonstration that changes entitlements while it runs. A change over REST reaches every projector the same way a saved file does, and is not written to the permissions file: it lasts until that file is next saved, or mf-admin restarts, and the file's grants are then in force again.

The API is `file-authz`, a singleton (see [REST API](REST-API.md)). Its collection is `grants`; each grant has an ID, its provider, and the fields of its line in the file.

**List the grants:**

```
curl -s "http://mf-api-gateway:9090/api/file-authz/v1/grants"
```

```json
[{"grantID":"d312c41d-805e-4fb3-a4ac-1ac1f38370b5","expression":".*","provider":"FILE-AUTHZ-MARKETDATA","service":"RDF","permission":"r","type":"NAME","user":"alice"},
 {"grantID":"0f1312b9-e5aa-43dd-8d47-d4fbaaf83668","expression":"^(?!VOD).*","provider":"FILE-AUTHZ-MARKETDATA","service":"RDF","permission":"r","type":"NAME","user":"bob"},
 {"grantID":"68405fdf-2ca0-4316-be64-bab135ae5ada","expression":".*","provider":"FILE-AUTHZ-SOCRATA","service":"ChicagoCrimes","permission":"r","type":"NAME","user":"alice"}]
```

One provider's grants, or chosen fields of every grant:

```
curl -s "http://mf-api-gateway:9090/api/file-authz/v1/grants/provider=FILE-AUTHZ-MARKETDATA/"
curl -s "http://mf-api-gateway:9090/api/file-authz/v1/grants/*/provider,user,expression"
```

**Add a grant** to a provider. The answer is the new grant's ID:

```
curl -s -G -X POST "http://mf-api-gateway:9090/api/file-authz/v1/grants" \
  --data-urlencode 'provider=FILE-AUTHZ-MARKETDATA' --data-urlencode 'type=NAME' \
  --data-urlencode 'user=carol' --data-urlencode 'service=RDF' \
  --data-urlencode 'expression=BT.L' --data-urlencode 'permission=r'
```

```
403456c0-f3c4-4bf0-9804-01491d78cac4
```

**Change a grant's permission or expression**, one at a time:

```
curl -s -G -X PATCH "http://mf-api-gateway:9090/api/file-authz/v1/grants/403456c0-f3c4-4bf0-9804-01491d78cac4/permission" \
  --data-urlencode 'permission=rw'
curl -s -G -X PATCH "http://mf-api-gateway:9090/api/file-authz/v1/grants/403456c0-f3c4-4bf0-9804-01491d78cac4/expression" \
  --data-urlencode 'expression=BT.L|VOD.L'
```

To give a grant another user, service or type, delete it and add a new one.

**Delete a grant:**

```
curl -s -X DELETE "http://mf-api-gateway:9090/api/file-authz/v1/grants/403456c0-f3c4-4bf0-9804-01491d78cac4"
```

The permission is `none` (the items are denied), `r`, `rw` or `create`. A value a permissions file could not hold is answered with `400` and the reason, and changes nothing:

```json
{"BAD_REQUEST":"The permission must be none, r, rw or create, not: all"}
```

A grant is added to a provider that has a permissions file; to add a provider, save a new file. The grants of a file get new IDs each time the file is changed, so list the grants again after editing it.

---

## Settings

The file-based providers' settings are in `settings/com.metafluent.blueprint.authz.simple.properties` of each projector, and apply to every provider in it:

| Setting | Default | Meaning |
|---|---|---|
| `fileAuthzFactory.codeBasedPermsDisabled` | `false` | `true`: every item is decided by the `NAME` grants, whatever entitlement code it carries. |
| `fileAuthzFactory.successLogLevel` | `FINE` | The log level of a granted check. |
| `fileAuthzFactory.failureLogLevel` | `INFO` | The log level of a refused check. |
| `fileAuthzFactory.authenticationDomainName` | `SESSION` | The sign-in the users are checked by: the client's session. |

Each is fully documented in the companion `settings/com.metafluent.blueprint.authz.simple-reference.txt`.

---

## Verify

Ask the gateway for the providers registered in every projector. Each permissions file shows as `AuthorizationController: <provider>`:

```
curl -s "http://mf-api-gateway:9090/api/application-state/v1/*/constituents/name~AuthorizationController/name,state"
```

An adapter that names a provider with no permissions file reports `Waiting for authorization domain controller: <provider>` in its state until it receives the file.

---

## Where to go next

- [Access Control](Access-Control.md) - how authentication and entitlements fit together.
- [Configure DACS](Cookbook-Configure-DACS.md) - entitlements from a DACS daemon, for real Refinitiv data.
- [Entitlements Context](Entitlements-Context.md) - checking entitlements from an application.
- [REST API](REST-API.md) - the grammar of the REST calls above.
