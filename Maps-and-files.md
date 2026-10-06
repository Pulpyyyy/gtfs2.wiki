# Maps and files

Besides its sensors, the integration writes files for map cards and other dashboards: the line drawn on the map, the vehicles running on it, the ride of your next departures stop by stop, and your journey's timetable over three days. This page says what each file holds, when it is written, and how to show it: with Home Assistant's own map card, or with the GTFS2 Live Card.

## Where the files are

Every file goes to the `www/gtfs2` folder of your Home Assistant configuration (`/config/www/gtfs2` on Home Assistant OS). Home Assistant serves that folder at `/local/gtfs2/`, so a card reads a file at an address such as:

```
http://homeassistant.local:8123/local/gtfs2/timetable_gare_bus_40.json
```

Files under `www` are served to anyone who can reach your Home Assistant, without logging in. They hold timetable and vehicle data, never your keys.

The journey sensor names its files in its attributes (see [Sensors](Sensors#map-files)), so a card does not have to guess them:

| Attribute | File |
|---|---|
| `route_geojson_file` | [Route file](#route-file) |
| `vehicle_positions_file` | [Vehicle positions file](#vehicle-positions-file) |
| `leg_geojson_file` | [Leg file](#leg-file) |
| `timetable_file` | [Timetable file](#timetable-file) |

Only journey sensors write these files; local stops entries write none.

## How files are named

The names are built from the source, the line and the direction, or from the journey's name:

| File | Name |
|---|---|
| Route file | `<source>_<line>_<direction>_route.json` |
| Vehicle positions file | `<source>_<line>_<direction>.json` |
| Leg file | `<line>_<direction>_leg_<journey>.json` |
| Timetable file | `timetable_<journey>.json` |

- `<line>` is the line's id in the feed and `<direction>` its direction, `0`, `1`, or `none` when the feed gives none. Both are put in lower case, and anything other than letters, digits, dots, dashes and underscores becomes `_`. For example the TAO line `ORLEANS:Line:40` reads `orleans_line_40`.
- `<source>` is the source's name. It is not repeated when the line's id already starts with it.
- `<journey>` is the name you gave the journey, accents dropped, in lower case, spaces and punctuation turned into `_`: "Gare d'Orléans bus 40" reads `gare_d_orleans_bus_40`. The setup screens refuse a journey name that would give the same file name as another journey's.

So bus 40 of the TAO source, direction 0, writes `tao_orleans_line_40_0_route.json` and `tao_orleans_line_40_0.json`. The route and vehicle files are also written under the names they had in earlier versions, without the source (`orleans_line_40_0_route.json`), so a map set up on those addresses keeps working. Two networks that number a line alike share that older name; the name with the source is each network's own.

Every file is written beside its target and then renamed over it, so a card never reads half a file.

## Route file

The line, drawn on the map with its stops in order.

**What it holds**: a GeoJSON collection made from one trip that stands for the line in this direction: the fullest trip that calls at your origin and then at your destination (not a short turn), the one most trips follow.

- When the feed draws its trips (it has a `shapes.txt`), the trip's path comes first, as a line following the street or the track. Without it (the SNCF feed has none), a card joins the stops in order.
- Then one point per stop of that trip, in order, each with:

| Property | What it holds |
|---|---|
| `title` | The stop's name followed by `_stop`. |
| `id` | `<line>_<direction>_<stop sequence>`, a stable id for the point. |
| `stop_id`, `stop_name`, `stop_sequence` | The stop and its place in the trip. |
| `departure_time` | The trip's scheduled time there, `HH:MM:SS` as the feed writes it (past `24:00` after midnight). |
| `pickup_type`, `drop_off_type` | How that trip calls there: `0` regular, `1` no boarding (or no alighting), `2` phone ahead, `3` tell the driver. |
| `boards`, `alights` | `false` only when no trip of the line, this way, ever takes riders on (or sets them down) at that place. |

- On the collection itself: `trip_id`, `route_id`, `direction_id`, `shape_id` (empty when the stops alone draw the line) and `representative: true`, to say the trip stands for the line rather than being the next one to leave.

**When it is written**: on a timetable read of the sensor, but only when it changes: when the trip that draws the line changes, when the source is refreshed, or when the file is missing (a folder emptied by hand is filled again). It owes nothing to realtime: a line with no realtime feed is drawn all the same, at night and on a day it does not run too.

## Vehicle positions file

The vehicles running on the line, from the source's vehicle positions feed.

**What it holds**: one point per vehicle, with:

| Property | What it holds |
|---|---|
| `title` | The line number, where the vehicle goes, and its id, ending with its mode: `40 → Petite Mérie 1234_bus`. When the line number or the destination is not known: `<line id>(<direction>)<number>_<mode>`. |
| `id` | `<line>_<direction>_<vehicle id>`, so one vehicle keeps one marker from a trip to the next. |
| `trip_id`, `route_id`, `direction_id` | The trip the vehicle runs. |
| `vehicle_id`, `vehicle_label` | As the feed gives them. |

Which vehicles are kept:

- the vehicles of the line going this way, and the one running your next departure;
- a vehicle with no trip (out of service) is left out;
- a position older than the source's "Maximum age of a vehicle position" (on its "Realtime feeds" screen, 10 minutes by default, 0 to keep every vehicle) is left out: some feeds keep publishing buses gone back to the depot. A position with no time at all is kept;
- the direction is the one the timetable gives the vehicle's trip, which corrects feeds that mix their directions up.

**When it is written**: only when the source has a vehicle positions feed. It is written at every realtime read, every minute while the source's realtime window is open (see [Sensors](Sensors#the-realtime-window)). When the window closes it is emptied, so the evening's last buses do not stay on the map all night; when the feed answers with no vehicle, it is emptied too. When the feed cannot be read, the file keeps the last positions.

## Leg file

The ride of your next departure and of the departures listed after it, stop by stop, with their times, realtime included. It is what a card needs to time a journey at any stop of the ride, not only at your origin.

**What it holds**: a GeoJSON collection with:

- **points**: every stop of the next departure's trip, in order, each with `stop_id`, `stop_name`, `stop_sequence`, `scheduled_arrival`, `scheduled` (the departure), `pickup_type` and `drop_off_type`;
- **trips**: for the next departure and each departure listed after it, by trip id, every stop it calls at with:

| Key | What it holds |
|---|---|
| `sequence` | Its place in the trip. |
| `scheduled_arrival`, `scheduled` | The timetable's arrival and departure there, UTC. A stop after midnight lands on the next calendar day. |
| `pickup_type`, `drop_off_type` | How the trip calls there, as in the route file. |
| `expected` | The realtime time there, UTC, when the feed gives one. |
| `delay` | The delay there, in seconds, when known. When the feed times a stop and not the next ones, its delay is carried to them, up to the next stop it times. |
| `skipped` | `true` when the feed says the trip does not stop there. |
| `no_data` | `true` when the feed says it has no prediction there. |

  A trip the feed cancels carries `cancelled: true`. A trip carries `start_time` when the feed gives one, and `shape_id` when the feed draws it. A trip the feed runs several times a day on one id (a frequency-based line) gets one entry per run, keyed `<trip id>@<start time>`.

- **stops**: every stop those trips call at, once, with its `name`, `lat` and `lon`;
- **shapes**: the path of each trip's shape, as `[longitude, latitude]` points, when the feed has shapes. Each run is drawn on its own road, a variant included;
- on the collection: `name` (the journey), `route_id`, `direction_id`, `trip_id`, `origin_stop_id` and `destination_stop_id` of the next departure, `timezone`, `realtime` (`true` when the feed said anything of these trips) and `updated_at`.

**When it is written**: at every timetable read of the sensor, and at every realtime read of the departures feed. It is rewritten only when its content changed. When the next departure moves to another line or direction, the journey's old leg file is removed.

## Timetable file

Every departure of the journey over the service day under way and the two after it: at 23:00, the rest of the evening and two whole days. The sensor lists 10 departures; a card that chains a bus, a train and a metro needs the metro an hour and a half ahead, and reads it here.

**What it holds**:

| Key | What it holds |
|---|---|
| `entry` | The journey's name. |
| `timezone` | The line's time zone. |
| `generated` | When the file was written. |
| `days` | One item per service day: `service_date` and its `departures`, each with `trip_id`, `dep` (leaving your origin) and `arr` (reaching your destination), as dates and times with their offset in the line's time zone. A day with no departure is listed with an empty list: the timetable is known and has nothing. A run of last night's service leaving after midnight gets a day of its own ahead of them. When the runs leave from several stops (a train journey getting on at two stations), each departure also says its `origin_stop_id`. |
| `next` | The first departure after these three days, or `null` when the timetable has none in the next 90 days. |
| `until` | The last service day the feed publishes. Past it nothing can be known: an empty file with no `next` means "nothing published until then", not "never". |

**When it is written**: at the first timetable read after each start, on the first timetable read of each new service day, when the source is refreshed, and when the file is missing. Not on the reads in between. The `timetable_file` attribute appears once the file exists.

## Realtime copies

The [`update_gtfs_rt_local`](Actions#update_gtfs_rt_local) action downloads a realtime feed into the same folder:

| File | What it holds |
|---|---|
| `<name>.rt` | The feed as downloaded. |
| `<name>_rt.json` | A SIRI stop monitoring answer turned into trip updates (with `entity_for_siri`). |
| `<name>_converted.txt` | The feed decoded into readable text (with `debug_output`), for troubleshooting. |

A source can read such a copy as one of its realtime feeds, with a `file://` address on its "Realtime feeds" screen, for example `file:///config/www/gtfs2/tao.rt`.

## When files are removed

- Removing a journey removes its leg file and its timetable file, and the route and vehicle files of its line once no other journey on that line (and way) needs them. For a train journey, the lines are those its departures rode.
- The files under `www/gtfs2` go with the journeys that wrote them, not with the source: removing a source (see [Data sources](Data-sources)) deletes its feed and database in the `gtfs2` folder, and its journeys' files stay until the journeys are removed.
- A refresh of the source keeps the files; they are rewritten as the new timetable asks.

## Showing the files on Home Assistant's map

Home Assistant's **GeoJSON** integration turns each point of a GeoJSON file into a `geo_location` entity, which the **Map** card can draw. This works for the vehicle positions file (the vehicles move at each update) and for the route file (the stops).

1. Go to **Settings > Devices & services > Add integration**, pick **GeoJSON**.
2. Give it the full address of the file, for example `http://homeassistant.local:8123/local/gtfs2/tao_orleans_line_40_0.json` (take the name from the sensor's `vehicle_positions_file` attribute), a position near the line, and a radius that covers it.
3. Add a Map card that shows the GeoJSON entities:

```yaml
type: map
geo_location_sources:
  - geo_json_events
entities:
  - zone.home
```

<!-- capture: a Map card showing the vehicles of TAO bus 40 as markers from the vehicle positions file -->

Each marker is named after the point's `title`: the vehicle's line, destination and id, or the stop's name followed by `_stop`. Because the titles end in `_stop` for stops and with the mode for vehicles (`_bus`, `_tram`...), a `customize_glob` rule can give them a picture:

```yaml
homeassistant:
  customize_glob:
    "geo_location.*_bus":
      entity_picture: /local/icons/bus.png
```

Vehicles that leave the feed lose their state, and their markers stay in the entity registry. The integration removes those leftover markers of its lines once after each start.

The Map card does not draw the line's path, the leg file or the timetable file: for those, use a card that reads them, such as the GTFS2 Live Card below.

## GTFS2 Live Card

The [GTFS2 Live Card](https://github.com/Pulpyyyy/gtfs2-live-card) is a dashboard card made for this integration (current release v2.4.0). A list of journey sensors is a complete card:

```yaml
type: custom:gtfs2-live-card
lines:
  - sensor.gtfs_gare_bus_40
  - sensor.gtfs_gare_tram_a
```

![The GTFS2 Live Card with the departures and the line map of Palm Bus line 2](images/maps-and-files-live-card.png)

What it shows:

- **Lines and journeys**: one badge per line, in its colour and with its mode; or, with trips you describe, the ways from one place to another on your lines, changes included, with a timeline of each change.
- **A departures board**: scheduled and realtime times from several sensors on one board, delays, arrival times and durations, days beyond today. A cancelled run, or one not stopping at your stop, is struck through; alerts sit on the runs they name; a line resting today says when it is back.
- **A map**: the lines' paths and stops, the live vehicles with their mode and heading, the journey you picked drawn stop by stop. Tap a vehicle to follow it.

How it reads the integration: everything comes from the sensors' attributes (the departures and their lists, the realtime lists, the struck trips, the alerts, the line's name, colour and mode) and from the files they name: the route file draws the line and its stops, the vehicle positions file the vehicles, the leg file times each run stop by stop, realtime included, and the timetable file reaches past the sensor's 10 departures, up to two days ahead. Live vehicles need a source with a vehicle positions feed; without realtime the card still shows the board, the paths and the stops.

Installation (through HACS), the card's options and its visual editor are described in the card's [README](https://github.com/Pulpyyyy/gtfs2-live-card#readme).
