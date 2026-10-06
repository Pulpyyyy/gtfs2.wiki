# Journeys

A journey sensor follows one line between two stops: where you get on, where you get off. Its state is the next departure, and its attributes list the next ones. This page covers buses, trams, metros, ferries, coaches and every other line that is not a train.

- Trains are set up from their stations: see [Train journeys](Train-journeys).
- Every departure around a person or a zone, all lines: see [Local stops](Local-stops).
- A journey reads a data source. If you have none yet, start with [Data sources](Data-sources).

## Before you start

Open **Settings > Devices & services > GTFS2 > Add entry** and pick **Add a journey between two specific stops** in the main menu (see [Installation](Installation) for the menu itself).

You also land on these screens right after adding a data source: the flow goes straight on to the operator and line screens of the source you just added.

The screens come in this order. Some only show up when they have something to ask.

1. Data source
2. Operator (only when the source carries several operators)
3. Line
4. Loading the line (only when its timetable is not loaded yet)
5. Departure stop
6. Towards (only when trips leave your stop in more than one way)
7. Destination
8. Stops of the journey (only when there are stops between the two)
9. Sensor name and return journey
10. Sensor created: what next

## 1. Data source

<!-- capture: the "Which transport network should this sensor read?" screen with the Data source dropdown open -->

The screen reads "Which transport network should this sensor read?"

- **Data source**: the source to read, from the list of your sources. Help: "Sources already present in your `gtfs2` folder. Add one first if the list is empty."

If the source has neither a database nor its zip, the screen says "This source has no timetable yet. Refresh it from its entry in the integration page to build it." Refresh the source (see [Data sources](Data-sources)) and come back.

If another job is writing the source's database at that moment (a line being loaded from another window, an optimisation), a progress screen **Waiting for the timetable** appears: "{file} is being written: a line import or an optimisation of this source is under way. The flow carries on as soon as it ends". It goes on by itself.

## 2. Operator

<!-- capture: the Operator screen of a source with several operators, "All operators" first -->

Shown only when the source carries more than one operator. The screen reads "The source **{source}** carries several operators."

- **Operator**: "Pick one to shorten the route list on the next screen, or **All operators** to keep every route." **All operators** is the first choice. Operators are listed by name; when two share a name, their id is shown too.

With a single operator, this screen is skipped.

## 3. Line

![The line list of the Palm Bus network, open](images/journeys-line.png)

The screen reads "Which line should this sensor follow?"

- **Route**: the line. Help: "**{routes}** of the **{routes_total}** lines in this source have timetables loaded. Lines a cleanup removed are still offered: choosing one brings it back, without touching the others."

The field is a searchable list: type part of a line's number or name to find it. If what you typed is not one of the lines, the screen comes back with "That is not one of the lines of this source: pick one in the list, typing part of its name finds it."

**How a line reads in the list**

- Its number, then where it goes: `number : long name`. The long name is left out when it only repeats the number.
- When the feed gives no useful long name, the two ends of the line take its place, read from the trips: `1 : Château de Vincennes ↔ La Défense`.
- When two lines of different operators read the same, each gets its operator: `4 · Operator name`.
- When one operator publishes several lines under the same label, each gets its two ends: `TER : TER Centre - Val de Loire · Chartres ↔ Gare Montparnasse`.
- When the same line is published once per period of validity, the copies whose days are over are hidden as long as a current copy exists, and the others show their dates: `· 2026-09-01 → 2026-12-31`.
- When lines with the same number run different modes, the mode follows in brackets, for example `6 : Nation ↔ Charles de Gaulle - Étoile (metro)` next to `6 : ... (bus)`. The words are: tram, metro, train, bus, coach, ferry, cable tram, aerial lift, funicular, trolleybus, monorail.

**Order**: the list is sorted the way line numbers are read, so line 2 comes before line 10.

**Which lines are listed**: the lines with a timetable loaded, plus the lines of the feed whose timetable is not loaded (on a source just added, that is all of them; on an older source, the lines a cleanup removed). Picking one of the latter goes through the loading screen below.

**Trains**: on a source with train lines, the first entry of the list is **Trains: pick the stations, then the lines**. That entry, and a train line picked from the list, lead to the station screens described in [Train journeys](Train-journeys).

If no line of the source can be offered, the flow stops with "No route in this datasource has a timetable loaded. Run the update_gtfs service to reload it from the source."

## 4. Loading the line

![The Line EXP has no timetable loaded screen, with three other lines offered to bring back](images/journeys-line-not-loaded.png)

A source only holds the timetables of the lines you follow. When the line you picked has none loaded yet, this screen comes first. On a source you just added, it always shows for the first line, since nothing is loaded yet: the wording speaks of lines "removed to save space", which here simply means "not loaded yet".

Title: "Line {route} has no timetable loaded". The text explains that loading means unpacking the network file, which takes a few minutes, and that your other sensors keep working.

- **Bring back at the same time**: shown when other lines of the source are not loaded either (only those of the operator you picked, if you picked one). Loading one line or ten costs the same, so tick the other lines you plan to follow. Help: "Leave empty to bring back only this line." A short list shows as checkboxes, a long one (more than 25 lines) as a searchable list.

When no other line is missing, the screen has no field and says "Your other sensors keep working throughout, and no other line comes back."

Submit, and a progress screen **Bringing lines back** shows how far the job has gone. It says "**You can close this window.**": the job carries on in the background, and a notification tells you when it is done (title "GTFS: {file} updated", "GTFS: {file} partly updated" when some lines did not come in, or "GTFS: {file} was not changed" on failure). Do not restart Home Assistant before then, it would stop the job. If you stay, the flow goes on to the departure stop screen once the line is in.

- If the line could not be loaded, you are back on the line screen with "That line could not be brought back. The datasource was left untouched; pick another line, or try again."
- If the line you picked came in but some of the extra ones did not, the departure stop screen shows "Some lines could not be brought back: {missing}. The log says why. This one was, so you can carry on; pick the others again later to try once more."

More on which lines a source keeps: [Data sources](Data-sources).

## 5. Departure stop

![The departure stop list of Filibus line 12, with Mare aux Moines #1 and #2](images/journeys-departure-stop.png)

The screen reads "Line **{route}**. Where is the starting point?"

- **Departure stop**: where you get on. Help: "Departures are counted from here. The list follows the direction of travel; a number tells apart two platforms sharing a name."

You pick where you are, not a direction: the list holds the whole line, both ways round, in one list.

**One entry per place.** Feeds often give each side of the road, or each platform, a stop of its own. The list shows them as one place:

- the stops of one station, when the feed groups them under a station;
- otherwise the stops of the same name within about 150 m of each other.

The sensor then counts departures from whichever of them the vehicle uses.

**Order.** The places follow the order the line rides them, branches and loops included. One order serves both ways, so it reads from one end of the line to the other: it starts from the end the feed's first direction starts from.

**Names that repeat.** When two different places of the line share a name, each gets its station name in brackets when that tells them apart, or else a number in riding order: `Centre #1`, `Centre #2`.

**Left out.** A place where no trip of the line ever lets riders on (set-down only stops) is not offered.

If the line's stops cannot be read, the flow stops with "Data collection issue: probably no stops for the selected route" or "Could not read the stops of this route. Check the logs: the datasource may be busy or being rebuilt."

## 6. Towards

![The Towards screen at 102ème R.I. on Filibus line 12, three ways offered](images/journeys-towards.png)

Shown only when trips from your departure stop leave in more than one way. At the end of a line, where every trip leaves the same way, nothing is asked.

The screen reads "Line **{route}**. Trips from **{origin}** leave both ways: which way are you going?"

- **Towards**: the way you go. Each choice is named after the terminus the trips reach. The first choice is selected by default.

How the choices read:

- usually the terminus alone;
- on a loop, where the terminus alone says nothing, the next stop then the terminus: `Vieux Poirier … Zénith`;
- at the terminus of a loop, the next stop alone, one choice for each way round.

A line with three termini offers three ways. Your answer narrows the destination list to your side of the line, and at a loop's terminus it is the way round the sensor keeps.

## 7. Destination

![The destination list from 102ème R.I., the last stop preselected](images/journeys-destination.png)

The screen reads "Line **{route}**. Where does the journey from **{origin}** end? Only the stops a trip really rides to from there are listed, in riding order."

- **Destination Stop**: where you get off. Preselected: the last stop of the list.

What is offered:

- only the places some trip of the line reaches after your departure stop, and where such a trip lets riders off;
- in riding order from your departure stop, nearest first. Where the line splits into branches, one branch is listed to its end before the next starts, the busiest first;
- your departure place itself is not offered.

If no stop can be reached (your departure stop is the last stop of every trip that calls there), the flow stops with "No stop can be reached from the selected origin in this direction".

You never pick a direction: the two stops say which way you go. On a loop where both ways round link your two stops, the sensor keeps the way you chose under **Towards**; if nothing was asked, it keeps the way with the fewest stops, then the quickest.

## 8. Stops of the journey

![The Stops of the journey screen with two stops under Also get on or off at](images/journeys-stops-on-the-way.png)

Shown only when there are stops between your two. Title: "Stops of the journey". The screen reads:

"Journey **{origin} → {destination}** on line **{route}**. Everything here is optional: leave it as it is to follow the line between these two stops. Tick a stop on the way under “Also get on or off at” when you can get on or off there too: a second stop nearer home, a connection, or one the bus calls at while yours is closed. Each bus shows once."

- **Also get on or off at**: stops on the way, several allowed. Help: "Stops on the way where you can get on or off as well: a second stop nearer home, a connection. Each bus shows once, from the first of these where you can board to the last where you can get off; one that ends at such a stop, short of yours, is kept and says so." Empty by default.

The list holds the stops strictly between your two, on the trips that ride from one to the other, in riding order, one entry per name. A stop where none of these trips lets anyone on or off is not offered.

What a ticked stop changes is explained in [Departures with several stops](#departures-with-several-stops) below. You can change these stops later in the journey's options.

## 9. Sensor name and return journey

![The sensor screen with the suggested name and the return journey on](images/journeys-sensor-name.png)

The screen reads "The sensor will show the next departures for **{trip}**."

- **Sensor name**: suggested from the source name, the line number and the two stops, for example `palmbus 21 Gare SNCF de Cannes → Gare Maritime`. Help: "Suggested from the source, the line and the two stops. Shown on your dashboard, and it sets the entity id: a sensor created later under another name is a new entity, and the cards pointing at this one will need updating." On a circular line whose two stops share a name, the trip is named by the way round it goes, for example `Zénith → Zénith via Plissay, Horloge Fleurie`.
- **Also create the return journey**: on by default. Help: "A second sensor for **{return_trip}**, the same line the other way." See [The return journey](#the-return-journey).

Errors on this screen:

- "A sensor already uses this name. Pick another one." Names that differ only by capitals, accents, spaces or punctuation count as the same name, since the sensor's files are named after it.
- "A sensor already has the name the return journey would get: untick the return, or rename that sensor first."
- "The sensor could not be created. Check the log, then try a different name."

The sensor appears at once. A sensor created in the evening, or on a day the line does not run, is still valid: it shows the next departure when there is one.

## 10. Sensor created

![The Sensor created menu with its four choices](images/journeys-sensor-created.png)

Title: "Sensor created". The screen reads "**{name}** is ready and will appear on your dashboard. Most networks need a few journeys: one line each way, or a couple of lines. Adding them now reuses the source you just picked."

- **Another journey on this line**: back to the departure stop screen, same source and line.
- **Add another journey**: back to the data source screen, with the same source already chosen.
- **Free up disk space**: a screen gives the source's size and how many lines are kept and removed ("**{kept}** line(s) kept, **{dropped}** removed"). Submitting removes the timetables of the lines no sensor reads and compacts the rest; the lines you just loaded are kept. It ends with "Disk space freed. The source now takes {size}." A removed line can be loaded again later from the line screen. A source read by a local stops sensor is kept whole, and the lines a train sensor follows are kept. See [Data sources](Data-sources).
- **That is all for now**: ends with "Setup complete. You can add more journeys at any time from the integration page."

## The return journey

When **Also create the return journey** is on, a second sensor is created for the same line the other way: from your destination back to your departure stop.

- Both ends are matched as whole places, so the other side of the road counts.
- The stops ticked under **Also get on or off at** are carried over, and work the same way on the way back.
- The return gets the suggested name of its own trip, shown in the help of the toggle.
- It is a sensor of its own, with its own options (see below): changing the offset of one does not change the other.

The toggle is not shown when no trip of the line rides from your destination to your departure stop, or when a journey of this source on this line already has exactly those two ends.

The return is created after the outward sensor. If it cannot be created, the outward sensor stays and the reason is written in the log.

## Departures with several stops

Without extra stops, a journey has one departure stop and one destination, each matched as a whole place (both sides of the road, every platform of a station). When a trip passes one of them twice, as Palm Bus 21 does at Gare SNCF de Cannes on its way out and back, the sensor takes the shortest ride.

A stop ticked under **Also get on or off at** counts at both ends of the journey: you may get on there, or get off there, as each trip allows. That is what the screens call a connection. The sensor then lists the departures this way:

- **Each trip once.** A trip that serves several of your stops is not listed once per stop.
- **Earliest boarding.** The trip is listed from the first of your stops (the departure stop or a ticked one) where it lets you on. The time shown is the time it leaves there.
- **Latest alighting.** It is listed to the last of your stops (the destination or a ticked one) where it lets you off.
- **Partial trips are kept.** A trip that starts at a ticked stop, or does not call at your departure stop, is listed from the ticked stop. A trip that ends at a ticked stop, short of your destination, is listed too.
- **One ride.** The listed ride never starts and ends at the same place, does not start before a stop where the trip already set you down, and does not end after a stop where it took you on again.
- **Pickup and drop-off rules.** A call where the feed says riders cannot get on is never a boarding, and a call where they cannot get off is never an alighting.

Example: on a line riding A, B, C, D, E, a journey from A to E with C ticked lists a trip running A to E once, from A to E. A trip that only runs C to E is listed from C. A trip running A to C is listed, and says it ends at C.

Where to read it on the sensor: for each listed departure, `next_departures_origin_stop_id` gives the stop it picks you up at and `next_departures_destination_stop_id` the stop it sets you down at, in the same order as `next_departures`. The next departure also names its two stops in `origin_station_stop_name` and `destination_station_stop_name`. See [Sensors](Sensors) for every attribute.

## Journey options

![The options of a Palm Bus journey with two stops under Also get on or off at](images/journeys-options.png)

Open **Settings > Devices & services > GTFS2**, find the journey's entry and click **Configure**. The screen reads "Adjust how often this sensor refreshes and what it reports."

| Field | Default | What it does |
|---|---|---|
| **Data refresh interval (in minutes)** | 15 | "How often the timetable is re-read, in minutes." The timetable is also read again as soon as the departure shown has left. |
| **Offset in minutes** | 0 | "Hide departures you could not catch: the walking time to the stop, in minutes." With 5, a bus leaving in 3 minutes is not shown. |
| **Also get on or off at** | the stops ticked so far | The stops on the way, as on the creation screen. Help: "Stations or stops on the way where you can get on or off as well: a nearby one, a connection. Each run shows once, from the first of these where you can board to the last where you can get off; one that ends there, short of your arrival, is kept and says so." |

When you submit, the sensor reads its timetable again right away with the new settings.

What is not here:

- Realtime (delays, cancelled trips, vehicle positions, alerts) belongs to the data source, not to the journey: every sensor of a source shares its feeds. See [Data sources](Data-sources).
- The time range, radius and stop limit fields belong to [Local stops](Local-stops).
- The line and the two stops cannot be changed (see below).

## Changing the stops on the way later

Use **Also get on or off at** in the journey's options:

- The list is read again from the current timetable, with the same rules as at creation: stops strictly between your two, in riding order.
- The stops ticked so far are ticked. Tick more, or untick some.
- Untick them all to go back to a plain journey between your two stops.
- The return journey is a separate sensor: change its options too if you want the same stops there.

If the source cannot be read at that moment (being rebuilt, for example), the field is not shown; the other options still work. Try again later.

## Changing the line or the two stops

A journey keeps its line and its two stops for good. To change them, create a new journey (the screens above) and delete the old entry. Keep in mind that the entity id comes from the sensor name: cards and automations pointing at the old sensor need the new one.

When you delete the last sensor reading a line, a Repairs issue "GTFS: {file} keeps a line nobody reads" offers to drop that line's timetable from the source; nothing is removed unless you submit it. When it was the source's last line, the issue "GTFS: {file} no longer feeds any sensor" tells you instead. See [Data sources](Data-sources).

## Messages you can meet

| Message | Where | What to do |
|---|---|---|
| "This source has no timetable yet. Refresh it from its entry in the integration page to build it." | Data source | Refresh the source, see [Data sources](Data-sources). |
| "Data collection issue: ZIP file not in the correct folder" | Data source | The source's zip is missing from the `gtfs2` folder: refresh the source. |
| "That is not one of the lines of this source: pick one in the list, typing part of its name finds it." | Line | Pick a line from the list. |
| "No route in this datasource has a timetable loaded. Run the update_gtfs service to reload it from the source." | Line (flow ends) | Run `update_gtfs`, see [Actions](Actions). |
| "That line could not be brought back. The datasource was left untouched; pick another line, or try again." | Line | Try again; the log says why. |
| "Some lines could not be brought back: {missing}. ..." | Departure stop | Carry on; load the other lines later by picking them. |
| "Data collection issue: probably no stops for the selected route" | Departure stop (flow ends) | The line has no stops in the timetable: pick another line. |
| "Could not read the stops of this route. Check the logs: the datasource may be busy or being rebuilt." | Departure stop or Towards (flow ends) | Wait for the refresh or import to end, then start again. |
| "No stop can be reached from the selected origin in this direction" | Destination (flow ends) | Pick another departure stop. |
| "A sensor already uses this name. Pick another one." | Sensor | Change the name. |
| "A sensor already has the name the return journey would get: untick the return, or rename that sensor first." | Sensor | Untick the return, or rename the other sensor. |
| "The sensor could not be created. Check the log, then try a different name." | Sensor | Read the log, try another name. |
| "Overall failure, check logs" | Free up disk space (flow ends) | The source was left as it was; try again. |
