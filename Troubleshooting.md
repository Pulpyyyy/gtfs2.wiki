# Troubleshooting

What to look at when a sensor does not show what you expect. Each page also has a table of the messages its screens can show: [Data sources](Data-sources), [Journeys](Journeys), [Train journeys](Train-journeys), [Local stops](Local-stops).

## First places to look

- **Settings > System > Repairs**: a failed update, lines missing from a new timetable, a line nobody reads. See [Data sources, Repairs](Data-sources#repairs).
- **The source's device** ("GTFS - <name>" on the integration page): the **Timetable** sensor says until when the timetable runs, the **Realtime** sensor whether realtime is read now and why not, the **Static feed** update entity when the source was last checked and built.
- **The notifications**: an import you started reports there which lines came in and which did not.
- **The log**: the integration writes what went wrong, with API keys masked.

## A sensor shows no departure

- **The timetable has run out.** The source's **Timetable** sensor reads `expired` (or `days_left` is negative): refresh the source with its **Refresh static feed** button, or check whether the provider moved its file to another address. See [Keeping the timetable up to date](Data-sources#keeping-the-timetable-up-to-date).
- **A new timetable was refused.** A Repairs issue "lines missing" says a line your sensor reads has no trip in the new version: the operator renumbered or removed it. Recreate the sensor on the new line, or remove it.
- **Nothing runs now.** Outside service hours, at night or on a day without service, the sensor shows the next departure the timetable has, or none. The **Offset in minutes** option also hides the departures you cannot catch.
- **The line was not imported.** If an import stopped part way (a restart during the import, a failure), the notification said which lines did not come in. Create the journey again on that line to import it.
- **The trip does not go that way.** A journey lists only the runs that call at the departure stop and then at the destination. Check in the line screens that both stops are on the same run, in that order.

## Realtime does not show

- The source's **Realtime** sensor says why:
  - `off`: no realtime feed is set on the source. Set them from the source's **Configure** button. See [Realtime feeds](Data-sources#realtime-feeds).
  - `disabled`: the **Realtime enabled** switch of the source is off.
  - `paused`: outside the hours the source's lines run; the feeds are read again from 10 minutes before the first departure.
  - `unknown`: no sensor of the source has read it yet since the start, or no sensor reads the source at all.
- Delays come only from the **departures** (trip updates) feed. Vehicle positions and alerts do not change the times.
- The realtime feed must speak of the same trips as the timetable. Some networks renumber their trips with every new timetable, sometimes every day: keep the source up to date (**Install automatically**, daily) so the trips of the realtime feed match those of the timetable.
- A feed that needs a key answers with an error without it: check the realtime key on the source's entry. The log names the failing address, key masked.

## Adding a source fails

- "Could not download the file": the host did not answer, refused the request or did not send a zip. Some providers refuse automated downloads: download the zip in your browser, put it in the `gtfs2` folder and add it with **Use a file already in the gtfs2 folder**. A wrong or missing key gives the same message.
- "This zip is no GTFS feed": the address serves another file of the provider (a documentation zip, a realtime file).
- A very large network takes minutes to import, the first time. Keep Home Assistant running until the notification says the import is done: a restart stops it.

## The map stays empty

- Vehicles need the source's **Vehicle positions** feed, and show only while vehicles run. A vehicle whose position is older than the **Maximum age of a vehicle position** leaves the map.
- The line drawing needs the network's file to carry shapes; when it does not, the line is drawn from stop to stop.
- See [Maps and files](Maps-and-files) for the file names a card or `geo_json_events` reads.

## Disk space

- A source keeps its zip whole and a database of the lines you follow. Lines whose sensors you removed stay until you free them: see [Freeing disk space](Data-sources#freeing-disk-space).
- A source read by a local stops entry keeps every line of the network.
- An import or a refresh needs room for a temporary copy of the database beside the real one.

## More detail in the log

To see what the integration does step by step, turn on debug logging for it, in `configuration.yaml`:

```yaml
logger:
  default: warning
  logs:
    custom_components.gtfs2: debug
```

or with **Enable debug logging** on the integration page, then reproduce the problem and download the log.

## Reporting a problem

Open an issue at [github.com/Pulpyyyy/gtfs2/issues](https://github.com/Pulpyyyy/gtfs2/issues) with:

- the network and the address of its GTFS file (and of its realtime feeds), without your key;
- the line and the stops of the journey;
- what you expected and what the sensor shows, with its attributes;
- the log lines of the integration around the problem.
