# Geographic Functions (MFGeo)

The `MFGeo` library works with places: the distance between two points, whether a point is inside a radius or a box, the cell a point falls in, and the region or nearest point of a set that a point matches. Use it over any table that carries a latitude and a longitude.

**Audience:** Developer.

---

## Calling the functions

Call a function by library and function name, as any [function library](Function-Libraries.md) is called. Coordinates are in degrees: a latitude from -90 to 90 and a longitude from -180 to 180.

### Points

| Function | Result | Meaning |
|---|---|---|
| `MFGeo.DISTANCE(lat1, lon1, lat2, lon2 [, precision])` | DECIMAL | The distance in metres between two points along the surface of the WGS84 ellipsoid, to `precision` decimal places (2 if omitted). |
| `MFGeo.WITHIN(lat, lon, centreLat, centreLon, metres)` | BOOLEAN | Whether the point is at most `metres` from the centre. A point exactly `metres` away is within. |
| `MFGeo.WITHIN_BOX(lat, lon, north, west, south, east)` | BOOLEAN | Whether the point is inside the box, its edges included. A `west` greater than `east` is a box that crosses the 180th meridian. |
| `MFGeo.VALID(lat, lon)` | BOOLEAN | Whether the coordinates can be used: both present, numeric, in range and not both 0. |
| `MFGeo.CELL(lat, lon, precision)` | STRING | The geohash of the cell that contains the point, `precision` characters long, from 1 to 12. |

### Region sets

| Function | Result | Meaning |
|---|---|---|
| `MFGeo.REGION(lat, lon, 'Regions.<set>')` | STRING | The key of the region of the set that contains the point. A point on a boundary is in the region; a point in several regions gives the smallest key. |
| `MFGeo.BAND(lat, lon, 'Regions.<set>')` | DECIMAL, a whole number | The latitude band of the point in the set: the latitude divided by the set's band width, rounded down. |

### Point sets

| Function | Result | Meaning |
|---|---|---|
| `MFGeo.NEAREST(lat, lon, 'Points.<set>', metres)` | STRING | The key of the nearest point of the set within `metres`. A point exactly `metres` away counts; of two equally near, the smaller key. |
| `MFGeo.NEAR(lat, lon, 'Points.<set>', metres)` | BOOLEAN | Whether some point of the set is within `metres`, the boundary included. |
| `MFGeo.NEARCELL(lat, lon, 'Points.<set>', metres)` | STRING | The geohash cell whose surrounding block of cells holds every point of the set within `metres` of the point. |

`BAND` and `NEARCELL` are the functions the statement itself uses to read the parts of a set that matter to its rows. Calling them yourself is rarely needed.

---

## Rules for the arguments

- A coordinate or a radius is a column, a constant or another function. A column must be numeric: text that holds digits is not a number.
- A coordinate that is a constant must be in range, a radius a constant of 0 or more, and `WITHIN_BOX` a `north` not below `south`; otherwise the statement fails when it is submitted, with a message that names the function and the argument. The same value taken from a column gives the NULL result below instead.
- `precision` in `DISTANCE` is a whole-number constant. In `CELL` it is a whole-number constant from 1 to 12.
- BOOLEAN functions work with `NOT`: `NOT MFGeo.NEAR(...)`.
- A region set or point set is named by a text constant of the form `'Regions.<set>'` or `'Points.<set>'`, where `<set>` is the set's table name. `REGION` and `NEAREST` return the key of a row of the set's table, so they join back to it: a join on `REGION(...)` reads the matching region's own columns. Region and point tables are keyed by text.
- The set functions read the set as the statement runs. Rows that depend on the set wait for the part of it they need.

---

## Results that are NULL

A function gives its NULL result when an input is missing, is not a number or is out of range. The NULL result depends on the type:

| Result type | NULL result |
|---|---|
| DECIMAL (`DISTANCE`, `BAND`) | NULL |
| BOOLEAN (`WITHIN`, `WITHIN_BOX`, `VALID`, `NEAR`) | false, also under `NOT` |
| STRING (`CELL`, `REGION`, `NEAREST`, `NEARCELL`) | the empty string |

More cases:

- `WITHIN` with a negative radius, and `WITHIN_BOX` with `north` below `south`, taken from columns: false.
- `VALID` is never NULL: a coordinate that cannot be used gives false, as does the point (0, 0).
- `REGION`: a point in no region, or a set with no band width.
- `NEAREST` and `NEAR`: no point within the radius (`NEAR` gives false), a negative radius, a radius wider than the set's grid can answer for, or a point too close to a pole.
- `BAND`: a set with no band width.

---

## Example

This statement lists the crashes within two kilometres of a point in central Chicago, with each one's distance from it, from the `Chicago.Crashes` table:

```sql
SELECT crash_record_id,
       MFGeo.DISTANCE(location_latitude, location_longitude, 41.8781, -87.6298) AS METRES_FROM_CENTRE
FROM Chicago.Crashes
WHERE MFGeo.WITHIN(location_latitude, location_longitude, 41.8781, -87.6298, 2000)
```

The table's `location` column is exposed as `location_latitude` and `location_longitude`. A crash with no location has no distance and is not within.

---

## What this library needs in a deployment

The functions that work on coordinates need nothing further. The functions that read a region set or a point set need that set.

| To use | The deployment needs |
|---|---|
| Any function of the library | The MFGeo [function library](Function-Libraries.md). |
| `DISTANCE`, `WITHIN`, `WITHIN_BOX`, `VALID`, `CELL` | Nothing further. |
| `REGION`, `BAND` | A region set, provided by a content adapter and named in the function's third argument, `'Regions.<set>'`. The Socrata content adapter provides region sets from an open-data dataset; see [Socrata Open Data Tables](Configuration-Socrata.md). |
| `NEAREST`, `NEAR`, `NEARCELL` | A point set, provided by a content adapter and named in the function's third argument, `'Points.<set>'`. The Socrata content adapter provides point sets from an open-data dataset; see [Socrata Open Data Tables](Configuration-Socrata.md). |

A function finds a set by its name, whichever content adapter provides it.

---

## Where to go next

- [Function Libraries](Function-Libraries.md) - calling functions from a statement.
- [SDKs](SDKs.md) - the client libraries that send statements.
