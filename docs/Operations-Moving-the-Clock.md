# Operations: Moving the Clock

A projector's clock can be moved forward over REST, so that behaviour driven by time - a date rolling over at midnight, a timer, a time bar - can be shown or tested without waiting for it. This page is for test and demonstration deployments, not for production.

**Audience:** Operator, Developer.

---

## What moves

The call moves the projector's clock for update timestamps and for time-driven functions. These follow it together:

- `MFDate.TODAY`, and so every row that uses today's date (see [Business Day Functions](Function-Library-MFDate.md)).
- The date a statement uses for date-based interpolation, the timers such as `MFUtil.TIMER`, and time bars.
- The calendar adapter's notion of today.

---

## Enable it

The facility is off unless you enable it. Set `projector.clockAdvanceEnabled` to `true` in the projector's settings; the default is `false`. Set it the same on every projector of the deployment. Settings are overridden in the projector's override properties file, as [Configuration: Advanced](Configuration-Advanced.md#how-a-deployments-configuration-is-assembled) describes.

```
projector.clockAdvanceEnabled=true
```

Each projector writes an INFO line to its log at start when the facility is enabled.

---

## Read and advance the clock

The calls go through the API gateway, as for any [REST call](REST-API.md). A `*` addresses every projector; a projector's ID addresses one.

Read the clock:

```
curl -s "http://mf-api-gateway:9090/api/projector/v1/*/clock"
```

Advance it by a duration, an ISO-8601 duration such as `PT8H` or `P1D`, or whole milliseconds:

```
curl -s -X PATCH "http://mf-api-gateway:9090/api/projector/v1/*/clock?advanceBy=PT8H"
```

Advance it to the next start of the day in a time zone:

```
curl -s -X PATCH "http://mf-api-gateway:9090/api/projector/v1/*/clock?advanceToNextStartOfDayIn=America/New_York"
```

Give exactly one of the two parameters in a call. Reading and advancing return the same answer:

```
{"offset":"PT8H","offsetMilliseconds":28800000,"dateTime":"2026-11-25T20:00:00Z","systemZone":"America/Chicago","systemZoneDateTime":"2026-11-25T14:00:00-06:00","advanceEnabled":true}
```

| Field | Meaning |
|---|---|
| `offset`, `offsetMilliseconds` | How far the clock is ahead of real time. |
| `dateTime` | The projector's date and time now, in UTC. |
| `systemZone`, `systemZoneDateTime` | The same moment in the server's system time zone. |
| `advanceEnabled` | Whether the facility is enabled on this projector. |

A call is refused with HTTP 400 and a message when the facility is not enabled, when the duration is zero, negative or malformed, or when the zone is unknown. A refused call changes nothing.

Advance every projector with one call (`*`), so that data-tier and compute-tier projectors stay on the same time. The calls reach the projectors within milliseconds of each other.

---

## What to expect

- The clock moves forward only. The offset is not kept across a restart: a restarted projector starts on real time.
- Rows that use today's date recompute once when the clock passes midnight in their zone.
- A timer or a time bar that had several periods fall due in one jump reports once, for the latest period.
- Update timestamps that clients see are in the moved time, so a client that measures latency from them reads it off by the offset.
- Each projector writes an INFO line to its log for each advance, giving the offset before and after and the new date and time.

---

## Where to go next

- [Business Day Functions (MFDate)](Function-Library-MFDate.md) - `TODAY` and the date functions that follow the clock.
- [REST API](REST-API.md) - addressing one projector or all of them.
- [Configuration: Advanced](Configuration-Advanced.md) - how settings are overridden.
