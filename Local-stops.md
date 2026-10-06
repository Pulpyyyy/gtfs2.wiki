# Local stops

Local stops give you the departures of every line at the stops around a person or a zone. You do not pick a line or a stop: the integration finds the stops near the person or zone and makes one sensor per stop, each listing the next departures of all the lines that call there.

Use it for a "departures near home" board, or to see what leaves near you wherever you are.

## Before you start

- You need a data source with its timetable built (see [Data sources](Data-sources)). A source added but not built yet is refused with "This source has no timetable yet. Refresh it from its entry in the integration page to build it."
- Local stops see the lines the source's database holds. If you imported only the lines you follow, only their stops and departures show. A local stops sensor reads the source whole: the next time the source is refreshed, it is rebuilt with every line of the network, and it takes more disk space. **Free up disk space** and the trim action then remove no line from that source. See [Data sources](Data-sources).
- The person or zone needs a position: a zone always has one; a person needs a device tracker that reports latitude and longitude (the Home Assistant app, for example).

## Creating local stops

**Add entry** on the integration page, then **Add every departure around a location, all routes**.

Screen text: "Every departure, all routes, around one location."

- **Data source**: "Sources already present in your `gtfs2` folder."
- **Person or zone to follow**: "The stops are looked up around this person or zone, and follow them when they move." Pick a `person` or a `zone` entity.
- **Sensor name**: "Shown on your dashboard, for example `Departures near home`." It names the entry and its device.

The entry is created at once, with the default settings below. Change them afterwards with **Configure** (see [Options](#options)).

| Setting | Default |
|---|---|
| Radius | 200 m |
| Time range | 30 minutes |
| Refresh interval | 15 minutes |
| Offset | 0 minutes |
| Stop limit | 15 |

![The local stops screen with a source, the home zone and the name Departures near home](images/local-stops-create.png)

Errors on this screen:

- "A sensor already uses this name. Pick another one." A name that differs only by accents, capitals or punctuation counts as the same name.
- "Local stops for this tracker already come from this source." One local stops entry per person or zone and per source. The same person on another source is fine.
- If the source is being written by an import or an optimisation, the **Waiting for the timetable** screen shows, and the flow carries on when it ends.

## The sensors

The entry gets one device, named "GTFS - " followed by your sensor name, and **one sensor per stop** around the person or zone. A stop is one record of the feed: the two sides of a street, or the platforms of a station, are often separate stops, so they get separate sensors.

Each sensor is named from the stop id and the person or zone, after the device's name: `GTFS - <entry name> <stop_id>_local_stop_<entity>`, for example `GTFS - filibus autour de la maison 0:POIMBOA_local_stop_zone.home`, which gives the entity id `sensor.gtfs_filibus_autour_de_la_maison_0_poimboa_local_stop_zone_home`.

**State**: the stop name and the time of the sensor's last update, for example `Gare SNCF de Cannes (14:32)`.

**Attributes**:

| Attribute | What it holds |
|---|---|
| `next_departures_lines` | The departures from this stop in the time range, every line, soonest first (see the table below). Empty when none. Not kept in the history |
| `latitude`, `longitude` | Where the stop is. Present when the stop has departures in the list, so a map card can place it |
| `device_tracker_id` | The person or zone followed |
| `offset` | The offset in minutes |
| `gtfs_updated_at` | When the stops were last read. Not kept in the history |

Each departure in `next_departures_lines`:

| Key | What it holds |
|---|---|
| `departure` | Departure time from the timetable, `HH:MM`, in the stop's time zone |
| `departure_datetime` | The same, as a full date and time (UTC) |
| `departure_realtime` | Departure time the realtime feed gives, `HH:MM`, or `-` |
| `departure_realtime_datetime` | The same, as a full date and time, or `-` |
| `delay_realtime` | The delay in seconds, or `-` when there is none |
| `delay_realtime_derived` | The gap between the realtime and timetable times, for example `0:02:00` (a minus sign when early), or `-` |
| `date` | The date of the departure |
| `stop_name`, `stop_id` | The stop |
| `route` | The line: its short name, else its long name |
| `route_long` | The line's long name |
| `headsign` | Where the trip goes |
| `trip_id`, `direction_id` | The trip, as the feed names it |
| `icon` | An icon for the kind of vehicle (bus, tram, train...) |

Only departures where you can get on are listed: a call where the vehicle only sets riders down is left out.

The [GTFS2 Live Card](https://github.com/Pulpyyyy/gtfs2-live-card) and the other entities of the integration are described on [Sensors](Sensors) and [Maps and files](Maps-and-files).

<!-- capture: a local stop sensor in Developer tools > States, with its next_departures_lines -->

## Which departures are listed

- From now plus the **offset** (the walking time to the stop) to that moment plus the **time range**.
- A departure leaves the list once it has gone. With realtime, a late departure stays until its realtime time, even if its timetable time is up to 15 minutes past.
- Across midnight, the departures of the next day are read too.

## When the sensors are made and updated

**Which stops get a sensor.** When the entry is set up (at creation, at each Home Assistant start, and on each reload), the integration looks around the current position of the person or zone. Every stop within the radius that a trip calls at gets a sensor, even if no departure falls in the time range at that moment. If the person has no position at that moment, no stop is found and no sensor is made.

**The departures.** The stops around the current position are read again every **refresh interval** (15 minutes by default), and at once when the source's database changes. Between two readings, departures that have gone are taken out every minute.

**When the person moves.** The departures are read around the person's new position at each refresh, but the set of sensors does not change: a sensor exists only for the stops found when the entry was set up. A stop left behind shows an empty list. A stop near the new position has no sensor until the entry is set up again. To make the sensors of the new stops, reload the entry, either from its menu on the integration page (**Reload**) or with the action below. Changing the options does not make new sensors either: reload after changing the radius.

**The update_gtfs_local_stops action** (shown as "Update GTFS local stops") reloads every local stops entry that follows one person or zone, whatever its source. Its one field, **Entity that is connected to local stops** (`entity_id`), is the person or zone.

```yaml
action: gtfs2.update_gtfs_local_stops
data:
  entity_id: person.alice
```

An automation can call it when the person arrives somewhere:

```yaml
alias: Local stops follow Alice
triggers:
  - trigger: state
    entity_id: person.alice
    to: null
actions:
  - action: gtfs2.update_gtfs_local_stops
    data:
      entity_id: person.alice
```

Each reload reads the stops again, so do not call it on every position update. See [Actions](Actions).

## Options

The **Configure** button of a local stops entry opens its options. Screen text: "Adjust how often this sensor refreshes and what it reports."

| Field | Default | What it does |
|---|---|---|
| **Data refresh interval (in minutes)** | 15 | "How often the nearby stops are re-read, in minutes." |
| **Radius to search for stops (in meters between 50 and 500)** | 200 | "How far around the person or zone to look for stops, in metres." The screen accepts 50 to 5000 |
| **Checking for departures in future from 'now' (in minutes: between 15 and 120)** | 30 | "How far ahead to look for departures, in minutes." 15 to 120 |
| **Offset in minutes** | 0 | "Hide departures you could not catch: the walking time to the stop, in minutes." |
| **Limit #stops to avoid possible performance impact. Increase at your own risk** | 15 | "Above this many stops the sensor gets slow. Raise it at your own risk." |

The new settings apply at once to the departures. The set of sensors changes only on the next reload (see above).

The radius is a square, not a circle: the stops are looked for up to the radius north and south of the person or zone, and over a slightly shorter distance east and west away from the equator (about 135 m for 200 m at the latitude of Orléans).

![The options of a local stops entry](images/local-stops-options.png)

## The stop limit

When you save the options, the integration counts the stops within the new radius around the current position. If there are more than the **Limit #stops** you entered on the same screen, nothing is saved and the screen closes with: "Detected a high number of stops for this radius, possibly impacting system performance. You can change the limit at your own risk before changing the radius"

To go on, open **Configure** again and either lower the radius, or raise the limit together with the radius. The limit is checked only when you save the options: an entry just created uses the default radius without this check, and a person who moves into a busy area keeps all the stops found there on the next reload.

## Realtime

Local stops use the realtime feeds of their source (see [Data sources](Data-sources#realtime-feeds)), and only its **departures** feed (trip updates). With it:

- `departure_realtime`, `delay_realtime` and `delay_realtime_derived` are filled for the departures the feed speaks of;
- a trip the feed cancels, or that skips the stop, is left out of the list;
- a late departure stays on the list until it really leaves.

The realtime is read with the departures, at each **refresh interval** (15 minutes by default), not every minute. Lower the interval for fresher delays; each reading reads every stop around.

Vehicle positions and service alerts are not read for local stops. When the departures feed cannot be read, the timetable is listed without delays. The source's realtime switch and the automatic pause outside service hours apply as for the other sensors (see [Sensors](Sensors)).

## Things to know

- One sensor per stop, not per line: every line calling at the stop is in its list.
- The sensors are fixed at setup. A moving person needs a reload to get the sensors of new stops.
- A large radius in a city centre makes many sensors and slows each reading.
- While the source is being unpacked, the entry waits and Home Assistant retries it; the sensors appear once the source is ready.
- If the source is removed, the sensors have nothing to read and show no departures.
