# Sensors

This page lists every entity the integration creates, what its state means and what its attributes hold. It also explains what the realtime feeds change on a sensor: delays, cancelled trips, skipped stops and alerts.

## Overview

Three kinds of entries make entities:

- a **source** (one per GTFS feed, see [Data sources](Data-sources)) gets a device of its own with five entities: two diagnostic sensors, an update entity, a button and a switch;
- a **journey** (bus, tram, metro, ferry or train, see [Journeys](Journeys) and [Train journeys](Train-journeys)) gets one sensor;
- a **local stops** entry (see [Local stops](Local-stops)) gets one sensor per stop around the person or zone it follows.

| Entity | Made by | Typical entity id | State |
|---|---|---|---|
| Journey sensor | a journey entry | `sensor.gtfs_<name>` | the next departure, as a date and time |
| Local stop sensor | a local stops entry, one per stop | `sensor.gtfs_<entry>_<stop_id>_local_stop_<tracker>` | the stop name and the time of the last update |
| Realtime | a source | `sensor.gtfs_<source>_realtime` | `active`, `paused`, `disabled`, `off` or `unknown` |
| Timetable | a source | `sensor.gtfs_<source>_timetable` | the last day the timetable runs |
| Static feed | a source | `update.gtfs_<source>_static_feed` | `on` when a new edition of the feed is available |
| Refresh static feed | a source | `button.gtfs_<source>_refresh_static_feed` | (a button) |
| Realtime enabled | a source | `switch.gtfs_<source>_realtime_enabled` | `on` or `off` |

Home Assistant builds the entity ids from the names: `<name>` is the name you gave the journey, `<source>` the name of the source (its zip file name without `.zip`), both in lower case with spaces and punctuation turned into `_`. You can rename any entity in Home Assistant as usual.

![The device page of the tao source with its five entities](images/data-sources-device-page.png)

## The journey sensor

### Name, device and icon

Each journey entry has a device called `GTFS - <name>`, and its sensor takes the device's name. The icon follows the mode of the line of the next departure: `mdi:bus`, `mdi:tram`, `mdi:subway`, `mdi:train`, `mdi:ferry` and so on. The sensor's attribution is the name of the operator (the agency) that runs the line.

### State

The state is the time of the next departure from your origin, as a timestamp. It is the **scheduled** time, read from the timetable: the realtime feeds never change the state, they add attributes beside it (see [What realtime changes](#what-realtime-changes)).

- The **offset** of the journey (its "Offset in minutes" option, your walking time to the stop) hides the departures you could not catch: the state is the first departure at least that many minutes away.
- The next departure can be tomorrow's, or a later day's: on a line that is done for the day, the state is its next run. The `info` attribute then says so in words.
- When there is nothing to show, the state is unknown, and `info` says why (see `info` below).
- While the source is being unpacked or built, the state is unknown and the only attribute is `extracting: true`.
- Right after a restart, the sensor shows the departure it had before the restart, as long as that departure is still ahead, until its first refresh replaces it.

### How often it updates

- The sensor is updated **every minute**.
- The timetable is read again every "Data refresh interval (in minutes)" of the journey's options, 15 by default, and at once when the departure shown has left. A departure whose time is past stays shown only while the realtime feed says that very trip is still to come (a late bus).
- The realtime feeds are read every minute, inside the source's realtime window (see [The realtime window](#the-realtime-window)).

### Attribute reference

The attributes come in groups. Lists hold at most 10 departures, and every list of the "next departures" group is in the same order: item 3 of `next_departures_durations` is the duration of the departure at item 3 of `next_departures`. Times written in UTC end in `+00:00`; Home Assistant and cards turn them into your local time.

#### The next departure

| Attribute | What it holds |
|---|---|
| `arrival` | When the next departure reaches your destination, ISO date and time in UTC. |
| `duration` | How long the ride takes, in minutes, by the timetable. |
| `day` | The service day of the next departure, `YYYY-MM-DD`. A run after midnight keeps the day of the evening it belongs to. |
| `first`, `last` | `true` when this departure is the first, or the last, of its service day among the departures the sensor read ahead. |
| `offset` | The journey's offset, in minutes. |
| `info` | A sentence when the line does not run (any more) today: `No more departures today`, `Next departures tomorrow at HH:MM`, `No departures until YYYY-MM-DD`, or `No scheduled departures` when the timetable has nothing in the next 90 days. Absent when the next departure is today. |
| `next_service_date` | The day the line runs next, `YYYY-MM-DD`, when it is not today. |
| `next_service_in_days` | How many days away that is: `0` today (every departure already gone), `1` tomorrow, and so on; `-1` when the timetable has no service at all in the next 90 days. |
| `gtfs_updated_at` | When the timetable was last read for this sensor, UTC. |

#### The next departures

| Attribute | What it holds |
|---|---|
| `next_departures` | The departure times, UTC, the next one first. |
| `next_departures_lines` | Each departure time with its line: `"<time> (<short name>/<long name>)"`. |
| `next_departures_headsign` | Each departure time with where the vehicle goes: `"<time> (<headsign>)"`. |
| `next_departures_trips` | The trip id of each departure. |
| `next_departures_destination_arrival_times` | When each one reaches your destination (or the stop it sets you down at), UTC. |
| `next_departures_durations` | How long each ride takes, in minutes. |
| `next_departures_origin_stop_id` | The stop each one leaves from. A place with two quays, or a journey that gets on at several stops, can have different stops here. |
| `next_departures_destination_stop_id` | The stop each one sets you down at. A journey that also gets off at stops on the way can have runs that end there, short of the destination. |
| `next_departures_route_types` | The mode of each departure, as a GTFS route type number (`3` bus, `0` tram, `2` rail...). A train line can list a replacement coach among its departures: that one says `714`. |

#### The two ends

For a bus, tram, metro or ferry journey, the origin and destination stops are described with every column the feed fills in its stop list, under the prefixes `origin_station_` and `destination_station_`:

| Attribute | What it holds |
|---|---|
| `origin_station_stop_id`, `origin_station_stop_name` | The stop the next departure leaves from. It can be another stop of the same place than the one you picked (the quay across the road). |
| `origin_station_stop_lat`, `origin_station_stop_lon` | Its position. |
| `origin_station_location_type_name` | `Stop`, `Station`, `Station Entrance/Exit` or `Other`. |
| `origin_station_wheelchair_boarding_available` | `true`, `false` or `unknown`. |
| `origin_station_time_zone` | The time zone the departure is written in, when the feed gives one. |
| `origin_station_...` | Any other column the feed fills: `stop_code`, `zone_id`, `parent_station`, `platform_code`, `location_type`, `wheelchair_boarding`... |
| `destination_station_...` | The same for the destination. |

For a train journey, the ends are stations, and the attributes say which station of each end the next departure uses:

| Attribute | What it holds |
|---|---|
| `origin_station_stop_name`, `origin_station_stop_id`, `origin_station_stop_sequence` | The stop the next train leaves from. |
| `destination_station_stop_name`, `destination_station_stop_id` | The stop it arrives at. |
| `origin_station_time_zone`, `destination_station_time_zone` | The time zones the times are written in. |

On a journey that gets on or off at more than one stop or station (the extra stops of [Journeys](Journeys), the extra stations of [Train journeys](Train-journeys)):

| Attribute | What it holds |
|---|---|
| `origin_stations` | Every stop or station you get on at, by name, the origin first. |
| `destination_stations` | Every stop or station you get off at, by name, the destination first. |

#### The call at each end

How the next departure calls at your origin (`origin_stop_...`) and at your destination (`destination_stop_...`):

| Attribute | What it holds |
|---|---|
| `origin_stop_arrival_time`, `origin_stop_departure_time` | The times of the call, UTC. |
| `origin_stop_sequence` | The position of the call in the trip. |
| `origin_stop_pickup_type`, `origin_stop_drop_off_type` | The feed's codes, when it gives them. |
| `origin_stop_pickup_type_state` | `Regular`, `None Available`, `Call Agency`, `Contact Driver` or `unknown`. |
| `origin_stop_drop_off_type_state` | `Regular`, `Not Available`, `Call Agency`, `Contact Driver` or `unknown`. |
| `origin_stop_timepoint_exact` | `true` when the time is exact, `false` when it is approximate. |
| `origin_stop_headsign`, `origin_stop_shape_dist_traveled` | When the feed fills them. |
| `destination_stop_...` | The same at the destination. |

#### The line, the trip and the operator

Every column the feed fills for the operator, the line and the trip of the next departure, under the prefixes `agency_`, `route_` and `trip_`. The names repeat the prefix because the columns of the feed carry it too:

| Attribute | What it holds |
|---|---|
| `agency_agency_name`, `agency_agency_url`, `agency_agency_timezone`... | The operator. |
| `route_route_id`, `route_route_short_name`, `route_route_long_name` | The line: its id, its number, its full name. |
| `route_route_color`, `route_route_text_color` | The line's colours, as the feed gives them (`24A472`), for cards. |
| `route_route_type`, `route_type_name` | The mode, as a number and in words (`Bus`, `Tram`, `Rail`, `Subway`...). |
| `trip_trip_id`, `trip_trip_headsign`, `trip_direction_id`, `trip_service_id`, `trip_shape_id`... | The trip of the next departure. |
| `trip_bikes_allowed_state` | `true`, `false` or `unknown`. |
| `trip_wheelchair_access_available` | `true`, `false` or `unknown`. |

When the line has no departure to show, the `route_` attributes still describe the journey's line, so a card can name it and colour it on a day it does not run.

#### Map files

The names of the files written for map cards under `www/gtfs2` (see [Maps and files](Maps-and-files)). Each one is present once the file exists or is named:

| Attribute | What it holds |
|---|---|
| `route_geojson_file` | The line drawn with its stops. |
| `vehicle_positions_file` | The vehicles of the line, when the source has a vehicle positions feed. |
| `leg_geojson_file` | The ride of the next departure and of the ones listed after it, stop by stop. |
| `timetable_file` | Every departure of the journey over three service days. |

#### Realtime attributes

Present when the source has realtime feeds and they were read (see [What realtime changes](#what-realtime-changes)):

| Attribute | What it holds |
|---|---|
| `gtfs_rt_updated_at` | When the realtime feeds were last read for this sensor. |
| `next_departure_realtime` | The first realtime departure time at your origin, UTC, or `-` when the feed says nothing of it. |
| `next_departures_realtime` | Every realtime departure time the feed gives at your origin for your line and direction, in time order, or `-`. |
| `next_delay_realtime` | The delay of the first one, in seconds, or `-`. |
| `next_delays_realtime` | The delay of each realtime departure, in seconds, same order, or `-`. A delay can be negative (early). |
| `next_departures_realtime_trips` | The trip id of each realtime departure, same order. Match it with `next_departures_trips` to pair a realtime time with its scheduled one. |
| `cancelled_trips_realtime` | The trip ids the feed cancelled since the timetable was last read. |
| `skipped_trips_realtime` | The trip ids that skip the stop where you get on, since the timetable was last read. |
| `info_realtime` | `No realtime information` when no realtime was read this minute (no feed, feeds switched off, outside the realtime window). |

#### Alert attributes

Present when the source has a service alerts feed:

| Attribute | What it holds |
|---|---|
| `origin_stop_alert` | The sentence of the most serious alert that applies now to the departure shown, at your origin; `no info` when there is none. |
| `destination_stop_alert` | The same at your destination. |
| `origin_stop_alerts` | Every alert concerning your origin, the most serious first, at most 5. Present only when there is one. |
| `destination_stop_alerts` | The same at your destination. |
| `alert_cause` | The cause of the alert the sentence comes from, as the feed names it: `STRIKE`, `ACCIDENT`, `WEATHER`, `CONSTRUCTION`, `TECHNICAL_PROBLEM`... Present only when the feed states one. |
| `alert_effect` | Its effect: `NO_SERVICE`, `SIGNIFICANT_DELAYS`, `DETOUR`, `REDUCED_SERVICE`, `MODIFIED_SERVICE`, `STOP_MOVED`... Present only when the feed states one. |

Each item of `origin_stop_alerts` and `destination_stop_alerts` holds:

| Key | What it holds |
|---|---|
| `text` | The alert's sentence, in Home Assistant's language when the feed has it, else in the feed's first language. |
| `cause`, `effect` | As above, when the feed states them. |
| `periods` | When the alert applies: a list of `{start, end}`, UTC, an open end left out. |
| `stops` | The names of the stops of your journey it is about. |
| `trips` | The trip ids of the listed departures it names, the next one first. |
| `later_only` | `true` when it names only a later departure of the list, not the next one. |

#### Other

| Attribute | What it holds |
|---|---|
| `extracting` | `true` while the source is being unpacked or built; the sensor then shows nothing else. |

#### What the recorder keeps

The lists and the realtime and alert stacks are several kilobytes per sensor and change every minute, so they are left out of Home Assistant's history: `next_departures` and every `next_departures_...` list, `next_departures_realtime`, `next_delays_realtime`, `next_departures_realtime_trips`, `cancelled_trips_realtime`, `skipped_trips_realtime`, `origin_stop_alerts`, `destination_stop_alerts`, `info`, `info_realtime`, `gtfs_updated_at` and `gtfs_rt_updated_at`. Templates, automations and cards read them live as usual. The state, the next departure's attributes and the alert sentences are recorded.

### Using the sensor in a template

Minutes until the next departure:

```yaml
template:
  - sensor:
      - name: "Bus 40 leaves in"
        unit_of_measurement: "min"
        state: >
          {% set t = states('sensor.gtfs_gare_bus_40') %}
          {% if t not in ['unknown', 'unavailable'] %}
            {{ ((as_datetime(t) - now()).total_seconds() / 60) | round(0) }}
          {% endif %}
```

The delay of the next departure in minutes, when the feed gives one:

```yaml
{% set d = state_attr('sensor.gtfs_gare_bus_40', 'next_delay_realtime') %}
{{ (d / 60) | round(0) if d is number else 0 }}
```

## What realtime changes

A source can have three realtime feeds, set on its "Realtime feeds" screen (see [Data sources](Data-sources)): departures (trip updates), vehicle positions and service alerts. Every sensor of the source reads them. Only the departures feed changes the departures; the vehicle positions feed feeds the map files; the alerts feed feeds the alert attributes.

### Delays

At each read, the sensor looks at the departures feed for the trips of your line going your way, and for the trips it lists, at the stop the next departure leaves from:

- When the feed gives a time, that time is the realtime departure. When it gives a time and no delay (or a delay of 0), the delay is the gap between that time and the timetable's.
- When the feed gives a delay and no time, the delay is laid on the timetable's time.
- When the feed says nothing of your stop for a trip, the delay of the last stop before it that the feed does time holds for the rest of the ride (the GTFS realtime rule): a feed that only times the vehicle's next stop still gives you a delay. A stop the trip skips is passed over.
- Realtime times already past are left out.

A vehicle late past its scheduled time still appears in `next_departures_realtime`, and the sensor keeps that departure as its state as long as the feed says the trip has not left.

### Cancelled trips and skipped stops

- A trip the feed marks **CANCELED** or **DELETED** is no departure. It leaves `next_departures`, and the next trip that runs takes its place, with its own arrival, headsign and duration.
- A trip the feed marks **SKIPPED** at the stop where you get on it is no departure either, and leaves the list the same way. On a journey that gets on at several stops, each trip is checked at the stop where it is listed as boarding.
- The trip ids struck this way are kept in `cancelled_trips_realtime` and `skipped_trips_realtime` until the next timetable read, so a card can say "cancelled" where the timetable would show a time.
- A trip is struck only on the service day the feed names: a trip cancelled today still runs tomorrow under the same id.
- A call marked **NO_DATA** gives no realtime time: the timetable's time stands for it, and no delay is carried past it.

The [leg file](Maps-and-files#leg-file) marks these the same way for every listed trip and every stop.

### Alerts

An alert concerns your journey when it is about your line (and not another operator, mode or direction), about one of the trips listed, about your origin or destination stop (or their station), or about a stop on your ride. An alert about the line, a listed trip or a stop on the way is listed at both ends.

- Several alerts can apply at once. Each end keeps a list of at most 5, the most serious effect first (no service first, then significant delays, detours, reduced service...), repeats removed.
- The sentence (`origin_stop_alert`, `destination_stop_alert`) comes from an alert that applies now and concerns the departure shown. An alert for a day to come, or one that names only a later departure of the list, stays in the list but never takes the sentence.
- `alert_cause` and `alert_effect` describe the alert the sentence comes from, the origin's first.
- Alerts whose every period is over are dropped.

### The realtime window

The feeds are not read all day. For each source, the integration derives a window from its own timetable: from **10 minutes before the first departure** of the day to **20 minutes after the last arrival**, over the lines kept in the source. A day without service reads nothing. Nobody has to write an automation for it.

- At the close, while the departures feed still announces a vehicle to come on a followed line, the window is stretched by 10 minutes at a time, up to **two hours** past the close: a late vehicle is when realtime matters most.
- After a restart past the close, the feed is read once to find out whether a vehicle is still running.
- Outside the window, the sensors show the timetable alone: no realtime times, no delays, no alerts (`info_realtime` says `No realtime information`, the alert sentences say `no info`), and the vehicles file of each line is emptied so no vehicle stays on the map.

The source's [Realtime sensor](#realtime) shows whether the window is open.

Inside the window, each sensor reads the feeds every minute, but one download serves every sensor of the source: a feed is not downloaded again within 30 seconds, nor before its next publication is due when it publishes on a steady beat. A feed that fails is logged once, and its recovery once.

## Local stop sensors

A local stops entry makes one sensor per stop within its radius of the person or zone it follows (see [Local stops](Local-stops)).

- **Name**: `<stop_id>_local_stop_<tracker>`, where `<tracker>` is the entity id of the person or zone, for example `ORLEANS:StopArea:00026500_local_stop_person.alice`. The sensors share the entry's device, `GTFS - <entry name>`, whose name comes first: the entity id reads like `sensor.gtfs_<entry name>_<stop_id>_local_stop_<tracker>`.
- **State**: the stop's name and the time of the last update, for example `Gaston Galloux (07:30)`.
- **Updates**: every minute the departures already gone are taken out; the stops and their departures are read again every "Data refresh interval (in minutes)" of the entry's options, 15 by default.

| Attribute | What it holds |
|---|---|
| `device_tracker_id` | The person or zone followed. |
| `latitude`, `longitude` | The stop's position. |
| `offset` | The entry's offset, in minutes. |
| `gtfs_updated_at` | When the departures were last read, UTC. |
| `next_departures_lines` | The departures from this stop, every line together, in time order: one item per departure (below). |

Each item of `next_departures_lines`:

| Key | What it holds |
|---|---|
| `departure` | Scheduled time, `HH:MM`, in the stop's time zone. |
| `departure_datetime` | Scheduled time, UTC. |
| `date` | The day, `YYYY-MM-DD`. |
| `departure_realtime` | Realtime time, `HH:MM`, or `-`. |
| `departure_realtime_datetime` | Realtime time, UTC, or `-`. |
| `delay_realtime` | Delay in seconds, or `-` when there is none. |
| `delay_realtime_derived` | The gap between realtime and schedule, written as `0:02:00` (or `-0:01:00` when early), or `-`. |
| `route`, `route_long` | The line's number (or its full name when it has no number) and its full name. |
| `headsign` | Where the vehicle goes. |
| `trip_id`, `direction_id` | The trip and its direction. |
| `stop_id`, `stop_name` | The stop. |
| `icon` | The icon of the line's mode. |

Realtime on local stops comes from the departures feed only. A trip the feed cancels, or that skips this stop, is left out of the list. Local stops read no vehicle positions and no alerts.

## The source's entities

Each source has a device called `GTFS - <source>` with the five entities below. They belong to the source, not to one sensor: every journey and local stops entry reading the source shares them.

### Realtime

A diagnostic sensor that says whether the source's realtime feeds are being read, and why not.

| State | Meaning |
|---|---|
| `active` | The feeds are read: the realtime window is open. |
| `paused` | The feeds are not read now: outside the window (see `rt_paused`). |
| `disabled` | The source has feeds, but its **Realtime enabled** switch is off. |
| `off` | The source has no realtime feed. |
| `unknown` | No sensor of the source has checked the window yet since Home Assistant started. |

| Attribute | What it holds |
|---|---|
| `rt_paused` | Why the feeds are not read: `out_of_window` (the line runs today, not now), `no_service_today`, or `overtime_cap` (the two-hour stretch after the close ran out). Empty while active. |
| `window_start`, `window_end` | Today's window, in the feed's local time. While stretched past the close, the stretch. |
| `extended_until` | How far the window is stretched past the close, when it is. |
| `checked_at` | When the window was last checked. |

### Timetable

A diagnostic sensor that says how long the source's timetable is good for. Past its last day, every sensor of the source shows nothing; this sensor says why.

- **State**: the last service day in the kept feed, as a date.
- Read again whenever the source is refreshed.

| Attribute | What it holds |
|---|---|
| `timetable` | `valid` (the last day is more than 7 days away), `ending` (within 7 days), `expired` (past), or `unknown` (the feed does not say). |
| `days_left` | Days until the last service day: `0` on that day, negative once past. |
| `first_service_day` | The first service day in the feed. |
| `feed_start_date`, `feed_end_date`, `feed_version`, `feed_publisher` | What the feed says of itself, when it says it. |

An automation can warn you before a timetable runs out:

```yaml
triggers:
  - trigger: state
    entity_id: sensor.gtfs_tao_timetable
    attribute: timetable
    to: ending
actions:
  - action: notify.notify
    data:
      message: "The TAO timetable ends on {{ states('sensor.gtfs_tao_timetable') }}"
```

### Static feed

An update entity that says when the host publishes a new edition of the source's feed, and installs it. What "a new edition" means and when the host is asked are set on the source's "Timetable file and updates" screen (see [Data sources](Data-sources)).

- **Installed version**: the edition the source's database was built from. **Latest version**: what the last check learned from the host. An edition is named by the host's `Last-Modified` date, else its `ETag`, else the start of the file's hash, else the download date.
- The entity is `on` (update available) when the two differ. With "On a new version" set to **Do nothing**, it never claims a newer version: use the button below.
- **Update** (the dialog's button, or the `update.install` action) refreshes the source: it rebuilds the database from the new edition (from the zip already downloaded when a check fetched it), while the sensors keep answering on the old data. It shows as in progress while any refresh of the source runs.
- The release notes line says when the database was built and from which download.

| Attribute | What it holds |
|---|---|
| `file` | The source's name. |
| `last_check`, `last_check_result` | When the host was last asked, and its answer: `unchanged`, `changed`, `unknown` or `error`. |
| `zip_version` | The edition of the zip kept on disk. |
| `built_at`, `downloaded_at` | When the database was built, and when its feed was downloaded. |
| `version_source` | `recorded`, or `assumed` when no build was ever recorded and the installed edition is taken from the kept zip. |
| `source_url` | The address the last download really came from, redirects followed, with any key hidden. |
| `configured_url` | The address the source is set to fetch, key hidden. |
| `source_size` | The size of the last download, in bytes. |
| `refresh_mode`, `check_interval`, `next_check` | The source's refresh mode (`off`, `notify`, `auto`), its check frequency in hours, and when the next check is due. |
| `feed_version`, `last_service_day` | What the kept feed says of itself, and its last service day. |

### Refresh static feed

A button that refreshes the source now, whatever the versions say: for a feed republished under the same date, a source whose checks are off, or a database to rebuild. It downloads the feed from the source's address (or uses the kept zip when a download was not built yet), rebuilds the database and puts it in place, the sensors served throughout. It raises an error when a refresh of the source is already running, or when the refresh fails (the current data then stays).

### Realtime enabled

A switch that silences the source's realtime feeds without losing their configuration. Off, no sensor of the source reads the feeds from the next minute on; on again, they are read with the addresses and keys exactly as they were. The setting survives restarts. Useful during a provider outage or a test.
