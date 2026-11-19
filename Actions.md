# Actions

The integration adds eight actions (services) under the `gtfs2` domain. You can call them from **Developer tools > Actions**, from scripts and from automations. Five of them answer with data you can use in the same script, through `response_variable`.

| Action | What it does | Answers with data |
|---|---|---|
| `gtfs2.update_gtfs` | Refreshes a source from its feed, or creates a source. | no |
| `gtfs2.update_gtfs_rt_local` | Downloads one realtime feed to a file. | no |
| `gtfs2.update_gtfs_local_stops` | Reloads the local stops entries of a person or zone. | no |
| `gtfs2.extract_departures` | Lists a journey's departures today and tomorrow. | yes |
| `gtfs2.extract_arrivals` | Lists the arrivals of those rides at the destination. | yes |
| `gtfs2.extract_trip_stops` | Lists the stops of the trips a sensor shows. | yes |
| `gtfs2.prune_datasource` | Removes from a source the lines no sensor reads. | yes |
| `gtfs2.intern_datasource` | Shrinks a source's database. | yes |

In the tables below, "Default" is what the action form proposes; a field left out of a YAML call is simply not given.

![Developer tools, Actions: extract_departures on a Palm Bus journey and its response](images/actions-extract-departures.png)

## update_gtfs

Refreshes a source, or creates one. A source that exists is refreshed from its own address and key, the ones its "Timetable file and updates" screen shows: only its name is needed. The refresh downloads the feed, rebuilds the source's database with the lines your sensors read, and puts it in place in one go, the sensors answering on the old data meanwhile. It is the same refresh as the source's **Refresh static feed** button (see [Data sources](Data-sources) and [Sensors](Sensors#refresh-static-feed)).

| Field | Type | Required | Default | What it does |
|---|---|---|---|---|
| `file` | text | yes | | The source's name, without `.zip`. A name that exists is refreshed; a new name creates a source from the fields below. |
| `url` | text | no | | An `http://`, `https://` or `file://` address. For a new source: where its feed comes from; left out, the zip of that name in the `gtfs2` folder is used. For a source that exists: the feed is fetched from this address this once, and the source keeps its own address for the next refreshes (for example the zip already in the folder while the host is down). |
| `api_key` | text | no | | A key, if the provider requires one. Read to create a source, and sent with an address given for one that exists, never to the source's own address (that one uses the key stored on the source). |
| `api_key_name` | text | no | `api_key` | The name the provider expects the key under. |
| `api_key_location` | choice | no | `not_applicable` | Where the key goes: `not_applicable` (no key), `header`, `query_string` (in the address) or `basic` (an HTTP Basic login). |
| `clean_feed_info` | boolean | no | `false` | Removes `feed_info.txt` from the zip, for a feed whose file is wrong. |
| `check_source_dates` | boolean | no | `false` | Experimental: refuses a new file whose dates are all in the future. |

An automation written for older versions may still send `url: na` or `api_key: na`, or an `extract_from` field: they are read as not given, and a warning in the log says so.

Refresh a source from its own address:

```yaml
action: gtfs2.update_gtfs
data:
  file: tao
```

Refresh it once from a zip copied into the `gtfs2` folder:

```yaml
action: gtfs2.update_gtfs
data:
  file: tao
  url: file:///config/gtfs2/tao-copy.zip
```

Create a new source from an address:

```yaml
action: gtfs2.update_gtfs
data:
  file: palmbus
  url: https://example.org/gtfs/palmbus.zip
```

## update_gtfs_rt_local

Downloads one realtime feed and saves it as a file in `www/gtfs2` (see [Maps and files](Maps-and-files#realtime-copies)). The sensors read their realtime feeds by themselves; this action is for keeping a local copy, looking at what a feed holds, or turning a SIRI stop monitoring answer into a feed the integration can read.

| Field | Type | Required | Default | What it does |
|---|---|---|---|---|
| `file` | text | yes | | The name the file is saved under, preferably the name of the source the feed belongs to. |
| `url` | text | yes | | The address of the realtime feed (`http://`, `https://` or `file://`). |
| `rt_type` | choice | yes | `trip_data` | The kind of feed: `trip_data` (trip updates), `vehicle_positions` or `alerts`. |
| `api_key` | text | no | | A key, if the provider requires one. |
| `api_key_name` | text | no | `api_key` | The name the provider expects the key under. |
| `api_key_location` | choice | no | `not_applicable` | `not_applicable`, `header`, `query_string` or `basic`. |
| `accept` | boolean | no | `false` | Also sends `Accept: application/x-protobuf`. It is only sent when the key goes in the header (`header` or `basic`). |
| `entity_for_siri` | entity | no | | SIRI feeds only, experimental: a gtfs2 journey sensor. The feed is asked for the departures at that sensor's origin and saved as trip updates. |
| `debug_output` | boolean | no | `false` | Also saves the decoded feed in a readable text file, for troubleshooting. |

Files written:

- `www/gtfs2/<file>.rt`: the feed as downloaded;
- `www/gtfs2/<file>_rt.json`: instead, with `entity_for_siri`, the SIRI answer turned into trip updates;
- `www/gtfs2/<file>_converted.txt`: with `debug_output`, the feed decoded into readable text.

When a realtime feed cannot be downloaded, the last good `<file>.rt` stays in place.

```yaml
action: gtfs2.update_gtfs_rt_local
data:
  file: tao
  url: https://example.org/gtfs-rt/trip-updates
  rt_type: trip_data
  debug_output: true
```

## update_gtfs_local_stops

Reloads every local stops entry that follows a person or zone, so its stops are looked for again around the current position at once (see [Local stops](Local-stops)). The sensors follow a person who moves by themselves, so an automation calling it on each move is no longer needed.

| Field | Type | Required | Default | What it does |
|---|---|---|---|---|
| `entity_id` | entity (`person` or `zone`) | yes | | The person or zone the local stops entries follow. |

```yaml
action: gtfs2.update_gtfs_local_stops
data:
  entity_id: person.alice
```

## extract_departures

Lists every departure of a journey from now to the end of tomorrow, read from the timetable, with the first departure after that and the last day the feed publishes. Unlike the sensor, which lists 10 departures, it reads both days whole.

| Field | Type | Required | Default | What it does |
|---|---|---|---|---|
| `config_entry` | config entry | yes | | The journey entry. In the action form, pick it in the list; in YAML, it is the entry's id. |
| `from_time` | time | no | `00:00:00` | Only the departures at or after this time of day, today and tomorrow, in 24-hour format (`07:30` or `07:30:00`). Left out, every departure still to come. |

**Response**:

| Key | What it holds |
|---|---|
| `today` | The departure times today, ISO date and time in UTC. |
| `tomorrow` | The departure times tomorrow, UTC. |
| `next` | The first departure after tomorrow, UTC, or `null` when the timetable has none in the next 90 days. |
| `until` | The last service day the feed publishes, `YYYY-MM-DD`, or `null`. Two empty lists with `next: null` mean "nothing published until then", not "never". |

It answers for journey entries only: a source or a local stops entry has no two ends, and gets empty lists.

To find the entry's id for a YAML call, pick the journey in the action form, then switch the form to YAML mode.

```yaml
action: gtfs2.extract_departures
data:
  config_entry: 01JA2B3C4D5E6F7G8H9J0K1L2M
  from_time: "17:00"
response_variable: departures
```

The response then reads, for example:

```yaml
today:
  - "2026-10-06T15:09:05+00:00"
  - "2026-10-06T15:39:05+00:00"
tomorrow:
  - "2026-10-07T15:09:05+00:00"
next: "2026-10-08T05:12:00+00:00"
until: "2026-12-18"
```

## extract_arrivals

The same rides as `extract_departures`, read at their arrival at the journey's destination: when each ride still to leave arrives, today and tomorrow.

| Field | Type | Required | Default | What it does |
|---|---|---|---|---|
| `config_entry` | config entry | yes | | The journey entry. |
| `from_time` | time | no | `00:00:00` | Only the arrivals at or after this time of day, today and tomorrow. |

**Response**: `today`, `tomorrow`, `next` and `until`, as for `extract_departures`, with arrival times instead of departure times.

```yaml
action: gtfs2.extract_arrivals
data:
  config_entry: 01JA2B3C4D5E6F7G8H9J0K1L2M
response_variable: arrivals
```

## extract_trip_stops

Lists the stops of each trip a sensor currently shows, from where you get on to the end of the trip, with their scheduled times.

| Field | Type | Required | Default | What it does |
|---|---|---|---|---|
| `entity_id` | entity | yes | | A gtfs2 journey sensor, or a local stop sensor. |

**Response**:

| Key | What it holds |
|---|---|
| `entity` | The sensor asked. |
| `origin_station_id`, `origin_station_name` | The stop the first trip leaves from. |
| `trip_stops` | For each trip id the sensor lists, its stops from your origin on, each written `"<stop name> - HH:MM:SS"` with the timetable's time. |

For a journey sensor, the trips are those of `next_departures_trips`; for a local stop sensor, those of its `next_departures_lines`.

```yaml
action: gtfs2.extract_trip_stops
data:
  entity_id: sensor.gtfs_gare_bus_40
response_variable: stops
```

## prune_datasource

Removes from a source's database the timetable of the lines no sensor reads, then reclaims the space. The list of lines stays whole, so the setup screens still offer every line. The sensors keep reading while it runs: the work is done on a copy that replaces the database in one go.

A source that a train or local stops sensor reads whole is skipped, and so is a source no sensor reads: pruning would empty it. Sources are refreshed with the lines your sensors read anyway (see [Data sources](Data-sources)); this action is for a database built before that, or after you removed a sensor.

| Field | Type | Required | Default | What it does |
|---|---|---|---|---|
| `file` | devices, or names in YAML | no | | The sources to prune, picked as their devices (`GTFS - <source>`). In YAML, plain source names work too, one or a list. Left empty, every source is pruned. |
| `dry_run` | boolean | no | `false` | Only report what would be removed, change nothing. |

**Response**:

| Key | What it holds |
|---|---|
| `pruned` | One item per source pruned (or counted, on a dry run): `file`, `routes` (the lines kept), `dry_run`, `trips_before`, `trips_after`, the rows before and after of each table trimmed (`stop_times_before`, `stop_times_after`, `calendar_dates_before`...), `size_before_mb`, and `size_after_mb` once done. |
| `skipped` | One item per source left alone, with its `file` and a `reason`: `whole_feed_in_use` (a train or local stops sensor reads it whole), `no_sensor_reads_it`, or `refresh_running` (a refresh holds the source; try again later). |
| `unknown` | The names given that are no known source, when there are some. |

Not undone in place: a refresh of the source (the button, the update entity or `update_gtfs`) rebuilds its database from the feed.

```yaml
action: gtfs2.prune_datasource
data:
  file: tao
  dry_run: true
response_variable: prune
```

## intern_datasource

Shrinks a source's database by storing the long trip and stop identifiers once, with short keys on every row instead. Nothing changes for the sensors. Run it after `prune_datasource`. The sensors keep reading while it runs.

| Field | Type | Required | Default | What it does |
|---|---|---|---|---|
| `file` | devices, or names in YAML | no | | The sources to shrink, picked as their devices. In YAML, plain source names work too. Left empty, every source. |
| `dry_run` | boolean | no | `false` | Only report what would change, change nothing. |

**Response**:

| Key | What it holds |
|---|---|
| `interned` | One item per source shrunk (or counted): `file`, `dry_run`, `rows`, `trip_ids`, `stop_ids`, `size_before_mb`, and `size_after_mb` once done. A source already shrunk is not listed. |
| `skipped` | Sources a refresh was holding, with `reason: refresh_running`, when there are some. |
| `unknown` | The names given that are no known source, when there are some. |

Not undone in place: a refresh of the source rebuilds its database from the feed.

```yaml
action: gtfs2.intern_datasource
data:
  file:
    - tao
    - palmbus
response_variable: intern
```
