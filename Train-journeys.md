# Train journeys

A train journey is a sensor with the next trains from one station to another. It is set up like a bus journey (see [Journeys](Journeys)), with three differences:

- You pick **stations by name**, not stops. A rail feed often files one record per platform, or the same station under several ids: the screens show each station once.
- You can pick **the stations first, then the lines**. The integration then offers every line whose trains ride between your two stations, and makes **one sensor per line** you tick.
- You can tick **extra stations on the way** where you can also get on or off: a nearby station during engineering works, or a connection.

The worked example on this page is the SNCF network: Orléans and Les Aubrais to Paris Austerlitz.

## Two ways in

Start as for any journey: **Add entry** on the integration page, then **Add a journey between two specific stops**, pick the **Data source**, then the **Operator** if the source carries several. The **Route** screen comes next (see [Journeys](Journeys)).

On a source that holds train lines, the first choice of the **Route** list is:

**Trains: pick the stations, then the lines**

You have two ways in:

- **Trains: pick the stations, then the lines** (recommended). You pick the departure and arrival stations among every station a train of the source serves. The lines come after, on the options screen, all ticked. This works on a source where you have imported no line yet: the stations are read from the source's zip, and the lines riding between your two stations are imported once you have picked them.
- **One train line** from the list. The station screens then show only the stations of that line, and the options screen ticks only that line.

![The line list of an SNCF source, Trains: pick the stations, then the lines at the top](images/train-journeys-route.png)

The choice "Trains: pick the stations, then the lines" appears as soon as one line of the list is a train line of any rail type. Picking one line from the list leads to the station screens only for lines the feed gives the plain rail type; a line filed under one of the other rail types (some feeds use them for regional or high speed trains) goes through the bus screens of [Journeys](Journeys) instead. The stations-first choice covers both kinds.

## The departure station

The screen names the line you came in by (for the stations first, "Trains: pick the stations, then the lines"), then says: "The sensor will show the next departures between two stations, in either direction."

- **Departure station**: pick a station in the list, or type its name. Help text: "Stations served by this route. A station appears once here, even when the feed splits it into several stops. When the line mixes trains and coaches, each station says which of them call there: a coach station named on its own is picked on its own, for a journey of its own."

The list holds the stations where a train takes riders on. A station where trains only set riders down (a night train's morning stops, for example) is not offered as a departure.

You do not pick a direction: the order of your two stations says which way you travel. The sensor shows the trains from the departure station to the arrival station only. For the other way, add the return (see below).

Coaches on a train line: some operators file the coaches that replace their trains under the train line itself (the SNCF does). When you picked one line from the list and that line mixes trains and coaches, each station says which of them call there, for example "Orléans (train, coach)". A coach station the feed names on its own, such as "Paris-Austerlitz Routiere" beside "Paris Austerlitz", is a departure of its own: pick it for a separate journey. These labels are shown only when you picked one line.

![The departure station list, filtered by typing Orl](images/train-journeys-departure-station.png)

## The arrival station

Screen text: "Where does the journey from **Orléans** end?"

- **Arrival station**: help text: "Only the stations a trip of this line really reaches from there are listed. When the line mixes trains and coaches, each station says which of them get there from your departure."

Only stations a train really reaches from your departure station are listed, so you cannot pick a pair no train rides. If no train goes anywhere from the station you picked (a terminus, or a typed name no train calls at), you are sent back to the departure screen with: "No stop can be reached from the selected origin in this direction".

## Lines brought in

With **Trains: pick the stations, then the lines**, the integration now checks which lines ride between your two stations, in either direction, and imports the ones the source does not hold yet. Both directions are imported so that the return journey can be offered.

While it imports, the **Bringing lines back** screen shows how much is unpacked so far. Its text says: "**You can close this window.**" A notification tells you when the import is done. If you stay, the flow carries on to the options screen.

If some lines could not be imported, the options screen says: "Some lines could not be brought back: {missing}. The log says why. This one was, so you can carry on; pick the others again later to try once more." If the import fails entirely, you go back to the **Route** screen with: "That line could not be brought back. The datasource was left untouched; pick another line, or try again."

When you picked one line from the list, nothing is imported here: the lines offered on the options screen are the ones the source already holds.

## Journey options

**Journey options** (screen text: "Journey **Orléans → Paris Austerlitz**. Each line ticked gets a sensor of its own, with only the stations its trains serve: a line that never calls at your departure station starts from the station it does call at. Useful during engineering works, for instance, when some trains leave from a nearby station on the way: tick it under “Also get on or off at”, and those trains show in the sensor of their line.")

- **Also get on or off at**: shown when there are stations between your two. Help text: "Stations on the way where you can get on or off as well: a nearby station, a connection. Each train shows once, from the first of these where you can board to the last where you can get off; one that ends at such a station, short of your arrival, is kept and says so." Empty by default.
- **Lines**: help text: "One sensor per line ticked. Untick the lines you do not take." Each line shows as its code and its long name, for example `K8+ (Paris - Orleans)`. With the stations first, **every line is ticked**. When you picked one line from the list, only that line is ticked; the others the source holds are offered unticked.

What a station under **Also get on or off at** does:

- A station you tick counts at both ends: you can get on there, and get off there.
- Each train is listed once, from the first ticked station where you can board to the last one where you can get off.
- A train that ends at a ticked station before your arrival is kept. The sensor says where it sets you down (see [What the sensor shows](#what-the-sensor-shows)).

Rules when you submit:

- You must tick at least one line. Otherwise: "Tick at least one line: each line ticked gets a sensor of its own."
- Each line ticked gets its own ends: the stations of yours that its trains really serve. A line that only leaves from Les Aubrais (ticked under **Also get on or off at**) gets a sensor from Les Aubrais.
- A line ticked whose trains never ride between your stations (the ticked ones included) gets no sensor. If that is the case for every line ticked: "No train links these stations on the lines ticked: untick some lines, or tick other stations."

The screen is skipped when there is nothing to choose: one line, no station in between, and no import message to show.

![Journey options for Orléans to Paris Austerlitz, Les Aubrais and two lines ticked](images/train-journeys-options.png)

## One line: the sensor screen

When one line is left, you name the sensor.

Screen text: "The sensor will show the next departures for **Orléans → Paris Austerlitz**."

- **Sensor name**: help text: "Suggested from the source, the line and the stations, change it freely." The suggestion is the source name, the line code, then the trip, for example `sncf K8+ Orléans → Paris Austerlitz`. It sets the entity id (here something like `sensor.gtfs_sncf_k8_orleans_paris_austerlitz`).
- **Also create the return journey**: shown when trains of that line ride the other way. Help text: "A second sensor for **{return_trip}**, the same journey the other way." Unticked by default.

The return uses the same line, the other way round, with its own ends: the stations of yours that its trains serve on the way back.

Errors on this screen:

- "A sensor already uses this name. Pick another one." A name that differs only by accents, capitals or punctuation counts as the same name.
- "A sensor already has the name the return journey would get: untick the return, or rename that sensor first."
- "The sensor could not be created. Check the log, then try a different name."

## Several lines: the sensors screen

When you ticked several lines, there is no name to type.

**Sensors to create** (screen text: "One sensor per line ticked: (the list) Their returns, the same lines the other way: (the list) Each sensor is named from its source, its line and its stations. A sensor already there under that name is left as it is.")

- **Also create the returns**: shown when at least one line has trains the other way. Help text: "A second sensor per line, the other way round." Unticked by default.

Each sensor is named like the one-line suggestion: source, line code, first station, arrival station. A name already in use is skipped: that sensor is already there, for that line and those stations, and the others are made. If none could be made: "The sensor could not be created. Check the log, then try a different name."

![The Sensors to create screen with two sensors and their returns](images/train-journeys-sensors-to-create.png)

## After creation

The **Sensor created** menu offers:

- **Another journey on this line**: the station screens open again, with the same source and the same way in.
- **Add another journey**: back to the source choice.
- **Free up disk space**: removes the timetables of the lines no sensor reads (see [Data sources](Data-sources)).
- **That is all for now**.

## Worked example: Orléans and Les Aubrais to Paris Austerlitz

You follow the trains from Orléans to Paris Austerlitz. During engineering works, some trains leave from Les Aubrais, the station next to Orléans, instead of Orléans.

1. **Add entry**, then **Add a journey between two specific stops**.
2. **Data source**: your SNCF source (here named `sncf`). Pick **All operators** if asked.
3. **Route**: **Trains: pick the stations, then the lines**.
4. **Departure station**: `Orléans`.
5. **Arrival station**: `Paris Austerlitz`.
6. The lines riding between the two, either way, are imported if the source lacks them (**Bringing lines back**).
7. **Journey options**: under **Also get on or off at**, tick `Les Aubrais`. Under **Lines**, every line riding between your stations is ticked: keep the ones you take.
8. **Sensors to create**: one sensor per line, for example `sncf K8+ Orléans → Paris Austerlitz`. A line whose trains leave only from Les Aubrais is named from Les Aubrais. Tick **Also create the returns** if you also want Paris Austerlitz to Orléans.

Each sensor lists the trains of its line from Orléans or Les Aubrais, whichever the train leaves from first, to Paris Austerlitz. A train from Orléans that stops at Les Aubrais is listed once, from Orléans. The station names are the ones your feed writes: pick them from the lists.

## The station lists and the zip

A source holds only the lines you imported (see [Data sources](Data-sources)). With **Trains: pick the stations, then the lines**, the station screens must see every train of the network, so they read the source's zip instead of its database.

- The first time, the integration reads the trains of the whole zip. On a national feed, this takes a while (minutes on the largest), and the departure station screen opens once it is done.
- What it read is kept beside the zip in the `gtfs2` folder, as `<name>.zip.rail`. The next flows open it at once.
- When a refresh brings a new zip, the file is read again in the background, so the screens stay quick on the new version.
- It is deleted with the source.

If the zip cannot be read, the screens read the source's database as it stands.

## Changing a train journey later

The **Configure** button of a train journey opens its options (screen text: "Adjust how often this sensor refreshes and what it reports."):

| Field | Default | What it does |
|---|---|---|
| **Data refresh interval (in minutes)** | 15 | "How often the timetable is re-read, in minutes." |
| **Offset in minutes** | 0 | "Hide departures you could not catch: the walking time to the stop, in minutes." |
| **Also get on or off at** | the stations the journey already has | "Stations or stops on the way where you can get on or off as well: a nearby one, a connection. Each run shows once, from the first of these where you can board to the last where you can get off; one that ends there, short of your arrival, is kept and says so." |

**Also get on or off at** lists the stations between the journey's two ends, on the journey's line. It is shown only when there is at least one. You can add a station when works start on a sensor made long ago, and untick it when they end. The journey keeps, of the stations you tick, those its line serves. If none of its trains then links its two ends: "No train of this journey links these stations: tick other stations."

The line, the departure and the arrival cannot be changed here: create a new journey.

## What the sensor shows

A train journey sensor is a journey sensor: its state is the next departure, and its attributes are described on [Sensors](Sensors). A few attributes are specific to trains:

| Attribute | What it holds |
|---|---|
| `origin_station_stop_name`, `origin_station_stop_id`, `origin_station_stop_sequence` | The station the next train leaves from, as that train calls there (with several departure stations, Orléans or Les Aubrais) |
| `destination_station_stop_name`, `destination_station_stop_id` | The station the next train sets you down at |
| `origin_stations`, `destination_stations` | Every station of each end, by name: your departure (or arrival) and the stations ticked under **Also get on or off at** |
| `next_departures_lines` | Each next departure with its line, code and long name |
| `next_departures_destination_stop_id` | For each next departure, the stop id where it sets you down: a train ending at a ticked station before your arrival shows the id of that station's stop here |
| `next_departures_route_types` | For each next departure, what rides it: a coach that replaces a train on an SNCF line shows `714` (rail replacement bus), so a card can draw a bus |

A train journey matches stations by their exact name, on every rail line, and holds to the line code of its sensor. Realtime delays, cancellations and alerts work as for other journeys: see [Sensors](Sensors).

## Disk and refreshes

A train journey holds to its line code, not to one line record of the feed. When the source is refreshed, every train line wearing that code in the new version is kept, even if the operator renumbered it. **Free up disk space** keeps those lines too.

A train journey whose line has no code in the feed, and train journeys made by earlier versions that hold no line, read every train line of the source: the source then keeps every line of the network when it is refreshed, and no line is trimmed from it. See [Data sources](Data-sources).

## Messages

| Message | Where | What to do |
|---|---|---|
| "No stop can be reached from the selected origin in this direction" | Back on the departure screen | Pick another departure station, or check the typed name |
| "Tick at least one line: each line ticked gets a sensor of its own." | Journey options | Tick a line |
| "No train links these stations on the lines ticked: untick some lines, or tick other stations." | Journey options | Tick other lines or other stations |
| "Some lines could not be brought back: ..." | Journey options, after an import | Carry on; pick the missing lines again later |
| "That line could not be brought back. The datasource was left untouched; pick another line, or try again." | Route screen | Try again, or check the log |
| "This source has no timetable yet. Refresh it from its entry in the integration page to build it." | Arrival station | Refresh the source (see [Data sources](Data-sources)) |
| "Could not read the stops of this route. Check the logs: the datasource may be busy or being rebuilt." | The flow ends | Wait for the refresh or import to end, then start again |
| **Waiting for the timetable** | Progress screen | The source is being written by an import or an optimisation: the flow carries on when it ends |
| "A sensor already uses this name. Pick another one." | Sensor screen | Change the name |
| "A sensor already has the name the return journey would get: ..." | Sensor screen | Untick the return, or rename the other sensor |
| "The sensor could not be created. Check the log, then try a different name." | Sensor screens | Check the log |
| "No train of this journey links these stations: tick other stations." | Journey options of an existing journey | Tick other stations |
