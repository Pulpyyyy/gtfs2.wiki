# Data sources

A data source is the timetable of one transport network, as the integration keeps it. Every sensor reads from a source: add the source first, then as many journeys or local stops on it as you like.

This page covers everything about a source: adding it, its API keys, its realtime feeds, which lines it imports, keeping it up to date, freeing disk space, its own entities, the Repairs it raises and removing it.

## What a source is

A source is a GTFS file: a zip published by the transport network (for example TAO in Orléans, Palm Bus in Cannes, SNCF for French trains, Filibus in Chartres, BART). For each source the integration keeps:

- **a name**, which you choose. It identifies the source for good and names its files on disk. The address the file comes from can change later; the name, and everything built on it, stays.
- **an address** where the zip is fetched from: a web address (`https://...`), or a file on your Home Assistant machine (`file://...`), which is how a zip you put in the `gtfs2` folder is read. Both kinds are checked and refreshed the same way.
- **the zip itself**, kept whole in the `gtfs2` folder, as downloaded.
- **a database** built from the zip, holding only the lines your sensors follow. Sensors read this database.
- **an entry** on the integration page, named after the source. It holds what belongs to the whole source rather than to one sensor: the address and key of the timetable file, the realtime feeds and their key, and what to do when a new version comes out. Its device ("GTFS - <name>") carries the source's entities.

## Adding a source

On the integration page, click **Add entry** and pick **Add a data source: the GTFS file of a transport network**. The next screen asks:

**Where should the transport data come from?**

- **Download from a web address**
- **Use a file already in the gtfs2 folder**

<!-- capture: the "Where should the transport data come from?" menu -->

Adding a source downloads its zip, but imports nothing yet. The flow then asks for the realtime feeds (optional), and goes on to your first journey: you pick the line, and only then is that line imported. This keeps a large network (a national railway, a whole region) fast to set up.

### From a web address

**Download from a web address** opens a screen with three fields:

- **Web address of the GTFS file**: the `.zip` published by the transport network. It must start with `http://`, `https://` or `file://`.
- **Name to save it under**: your own name for this source. It identifies it later and names the file on disk. Use letters, digits, dashes and underscores, for example `tao` or `palmbus`.
- **This requires an API key**: tick it if the provider gave you a key to download the file. A key screen follows (see [API keys](#api-keys)).

When you submit, Home Assistant downloads the file. The download is refused, and the current file kept, when:

- the answer is not a zip;
- the zip is no GTFS feed: it must hold `routes.txt`, `trips.txt` and `stop_times.txt`;
- the file is over 2 GB, or the download takes more than 30 minutes.

If a source already has this name with another address, the screen says so: pick the existing source from the journey screens instead, or give this one another name. Adding the same name with the same address again is accepted, and reuses what is already there.

![The Download from a web address screen, filled with a feed address and a name](images/data-sources-web-address.png)

### A zip in the gtfs2 folder

If you already have the zip (downloaded by hand, or from a provider that refuses automated downloads), copy it into the `gtfs2` folder of your Home Assistant configuration (`/config/gtfs2/`), for example with the Samba or File editor add-on. Then pick **Use a file already in the gtfs2 folder**:

- **File to use**: the `.zip` files found in your `gtfs2` folder. The file name, without `.zip`, becomes the source's name.

If the folder holds no zip, the flow stops with "No .zip file found in <folder>. Place your GTFS zip file there, then start again."

Such a source gets the `file://` address of that zip (`file:///config/gtfs2/<name>.zip` on Home Assistant OS). To install a new version later, copy the new zip over the old one, under the same name, then refresh the source (see [Keeping the timetable up to date](#keeping-the-timetable-up-to-date)).

### Several networks in one zip

Some publishers serve one zip that holds one zip per network (a bus network and a rail network, for example). The integration notices it and shows:

**Which network**

"This source holds N networks, one ZIP each. Only the one you pick is downloaded."

- **Network**: the zip inside the source, as its publisher named it. The first one is picked by default.

For a web address, the integration reads the list of networks without downloading the whole file, and then downloads only the network you pick (when the host answers partial downloads; otherwise the whole file comes, and the network is taken out of it). The source remembers your pick: every refresh asks for that same network again. For a zip in the `gtfs2` folder, the zip is replaced by the network you picked.

One source follows one network. To follow two networks of the same file, add two sources with different names.

<!-- capture: the "Which network" screen with two networks offered -->

### Realtime feeds, right after the source

The next screen offers the source's realtime feeds. It is optional: submit it empty to go on, and add the feeds later from the source's entry. The fields are described under [Realtime feeds](#realtime-feeds).

### Operator, then the line

If the zip carries several operators, a screen asks:

- **Operator**: pick one to shorten the line list on the next screen, or **All operators** to keep every line.

Then comes the line screen, and the rest of the journey: see [Journeys](Journeys) and [Train journeys](Train-journeys). The first line you pick is imported then (see [Importing only the lines you follow](#importing-only-the-lines-you-follow)).

### When adding a source fails

| Message | What it means |
|---|---|
| This is not a valid address (http://, https:// or file://) | The address is not one: check for spaces or a missing `https://`. |
| Letters, digits, spaces, dashes and underscores only: the name becomes the source's file name. | The name holds a character a file name cannot have, such as a dot or a slash. |
| A source of this name already exists with another address... | Another source already uses this name. |
| Could not download the file. Check the address, and that the source is reachable from Home Assistant. Some providers reject automated downloads. | The host did not answer, refused the request, or answered with something that is not a zip. A wrong key gives the same message. The Home Assistant log says which. |
| This zip is no GTFS feed: it needs routes.txt, trips.txt and stop_times.txt. | The address serves another file of the provider (documentation, a realtime file...). |
| Data collection issue: ZIP file not in the correct folder | The zip picked is no longer in the `gtfs2` folder. |

## Importing only the lines you follow

The zip stays whole on disk, but the database holds only the lines your sensors follow. When you create a journey, the line screen lists every line of the source; a line that is not imported yet goes through one more screen:

**Line X has no timetable loaded**

"Bringing them back means unpacking the network file, which takes a few minutes. It costs the same whether one line or ten come back, so the other missing lines are offered below."

- **Bring back at the same time**: other lines of the source (of the operator you picked) that are not imported. Tick the ones you will want soon: importing them now costs no more time than importing one. Leave it empty to import only this line.

When no other line is missing, the same screen comes without the list.

![The Line EXP has no timetable loaded screen, with three other lines offered to bring back](images/journeys-line-not-loaded.png)

On a new source every line is in this state, since nothing is imported yet: the screen reads the same.

When you submit, the screen **Bringing lines back** shows the import running and how many MB are unpacked so far. You can close this window: the import carries on in the background, and a notification says when it is done ("GTFS: <name> updated"), or which lines could not be brought back. Staying lets you go straight on to the stops. Your other sensors keep working during the import. Do not restart Home Assistant before it ends: a restart stops it.

If the import fails, you are back on the line screen with "That line could not be brought back. The datasource was left untouched; pick another line, or try again." If only some of the lines came in, the next screen of the journey says which did not; pick them again later to try once more.

<!-- capture: the "Bringing lines back" progress screen -->

### Adding lines later

There is no separate screen to add a line. Create a journey on it: the line screen offers every line of the source, and a line that is not loaded is imported as above. The screen's help says how many lines have timetables loaded out of the total.

### Sources read whole

Some sensors match across every line of the source, so their source keeps every line:

- a [local stops](Local-stops) entry reads all lines around a person or zone;
- a [train journey](Train-journeys) keeps every rail line of its line code, however a new version of the feed numbers them.

A source read by a local stops entry imports every line of the new version at each refresh. If you add local stops on a source that holds only a few lines, they show the departures of those lines until the next refresh: press the source's refresh button to bring every line in now. A source that has no database yet cannot be used for local stops: the screen says "This source has no timetable yet. Refresh it from its entry in the integration page to build it." Press the source's **Refresh static feed** button (see [The refresh button](#the-refresh-button)): a source that follows no line yet is built whole.

## API keys

Some providers ask for a key to download their timetable or their realtime feeds. The key screen has three fields:

- **API key**: the key itself, copied from the provider.
- **Name the provider expects**: the name under which the provider expects your key, to copy exactly, capitals included: `apikey`, `api_key`, `app_key`, `Authorization`... Default `api_key`.
- **Where the key goes**:
  - **In the web address** (the default): the address gets `?apikey=YOUR_KEY` (or `&apikey=...` when it already asks something).
  - **In the request header**: sent as a header, for example `x-api-key: YOUR_KEY`.
  - **As an HTTP Basic login (the key is encoded for you)**: sent as a Basic login, the key as the user with no password, or as `user:password` when the key holds a colon. The name is then not used.

The realtime key screen has one more box: **Also send Accept: application/x-protobuf**, which only applies when the key goes in the header. Tick it only if the provider asks for it.

![The key screen, the key hidden in its field](images/data-sources-api-key.png)

Where the keys live:

- The **timetable file's key** is stored on the source's entry, with the file's address. Change it under **Timetable file and updates** (see below).
- The **realtime key** is stored on the source's entry too, with the realtime feeds: one key for the three realtime feeds of the source. It is separate from the timetable file's key, since the provider may differ.
- Journey and local stops entries hold no key and no address: they read their source's.

How the keys are hidden:

- On the key screens, a stored key comes back in a password field: hidden, shown on demand by the field's eye. A rotated key only means typing the new one.
- The integration's log lines write `*****` wherever a known key shows up, in an address, a header or an error message.
- The addresses the update entity shows (`source_url`, `configured_url`) have their key masked.
- A key sent in a header goes only to the host it was given for, not to another host a redirect points to.

To stop sending a key, untick **This requires an API key** on the screen that holds it: the key is dropped.

## Realtime feeds

Realtime feeds give delays, cancelled and skipped trips, vehicle positions and service alerts. They belong to the whole source: every sensor reading the source uses them, journeys and local stops alike.

You set them right after adding a source, or later: from the source's entry (**Configure**, then **Realtime feeds**), or from the main menu (**Set the realtime feeds of a data source**, then pick the source).

![The realtime feeds screen of the palmbus source](images/data-sources-realtime-feeds.png)

The screen's fields:

- **Departures feed address**: the trip updates feed (often ending in `trip-updates`). It gives the real delay on your sensors instead of the timetable, and the trips the operator cancels or that skip your stop. This is the feed that switches realtime on for the departures.
- **Vehicle positions feed address (optional)**: where the vehicles are, for a map card (often ending in `vehicle-positions`). Leave empty if you do not want it. See [Maps and files](Maps-and-files).
- **Maximum age of a vehicle position**: minutes after which a vehicle whose position has not been updated leaves the map; some feeds keep publishing the vehicles back at the depot. Default 10, from 0 to 1440; 0 keeps every vehicle.
- **Service alerts feed address (optional)**: disruption messages from the operator (often ending in `service-alerts`). Leave empty if you do not want it.
- **This requires an API key**: tick it if the provider gave you a key for these feeds. The key screen follows.

Each address must start with `http://`, `https://` or `file://`. Empty a field to drop that feed; empty them all to remove realtime from the source.

A change reaches every sensor of the source within a minute, with no restart and no reload. What realtime changes on a sensor is told on [Sensors](Sensors).

### Shared by every sensor

Each feed is downloaded once for all the sensors of the source, not once per sensor: ten journeys on TAO read one download of the TAO trip updates. A feed that fails is said once in the log, and the sensors carry on with the timetable meanwhile.

### Switching realtime off for a while

The source's switch **Realtime enabled** stops every read of its realtime feeds, within a minute, without touching the addresses or the key. Switch it back on and everything is where it was. Use it during a provider outage, or for a test. Its state survives restarts.

### The realtime window

The integration knows the timetable, so it reads the realtime feeds only while the source's lines run:

- from 10 minutes before the first departure of the service day,
- to 20 minutes after the last arrival.

The window covers the lines the source holds, so on a source cut down to your lines, it follows your lines. On a day without service, no feed is read at all. The times are taken in the time zone of the network.

At the close, if the last read of the departures feed still announces a vehicle on its way (a late bus or train), the window stays open 10 minutes more, again and again, up to two hours past the close. After a restart past the close, the feed is read once to find out.

If the timetable cannot be read, realtime stays on. The source's **Realtime** sensor shows the window and why realtime is paused (see [The source's entities](#the-sources-entities)).

## The source settings

The **Configure** button of a source's entry opens a menu, **Datasource**: "Everything this source owns, shared by every sensor reading it: its realtime feeds, and its timetable file with where it comes from and what to do about new versions."

- **Realtime feeds**: the screen above.
- **Timetable file and updates**: the screen below.

The main menu's **Set the realtime feeds of a data source** and **Change the timetable file of a data source and its updates** open the same screens, after a screen that asks **Data source**. If a source has no entry yet (its files are in the folder but Home Assistant has not restarted since), the flow stops with "This data source has no settings yet: they appear once Home Assistant restarts."

<!-- capture: the Datasource menu of a source's Configure button -->

## Keeping the timetable up to date

Transport networks publish new versions of their timetable: every season, every week, or every day for some. Past the last day a timetable covers, its sensors have no departure to show. The integration can check for new versions and install them.

### Timetable file and updates

**Timetable file and updates**: "Where this source's timetable file comes from, and what to do about new versions."

- **Feed address**: where the zip is downloaded from. Change it when the provider moves or renumbers its addresses: the name and everything built from the feed stay. Every refresh uses this address and the key below, whatever starts it.
- **This requires an API key**: tick it if the provider gave you a key. Untick it to drop a key the source no longer needs. When ticked, the screen **Timetable file key** follows, with the key already stored filled in.
- **On a new version**:
  - **Do nothing** (the default): nothing runs by itself. The refresh button still refreshes on demand.
  - **Notify, install on demand**: the integration asks the host at the chosen rhythm and says when a new version exists. You, or an automation, decide when to install.
  - **Install automatically**: the new version is installed at the first check that finds it.
- **Check frequency**: in hours, from 1 to 360. Default 24 (daily); 360 is every 15 days.

![The Timetable file and updates screen of the tao source](images/data-sources-timetable-updates.png)

### When the checks run

You pick a frequency, never a moment. Each source gets its own slot between 03:00 and 05:59 (local time), always the same for that source, so that two sources never rebuild at the same minute. A frequency under 24 hours adds checks through the day, spaced from that night slot. A frequency over 24 hours skips nights until its time has come.

If Home Assistant was off at the slot, or you just switched the checks on, the source is checked 10 minutes after the start when its last check is overdue.

A check costs one small request: the integration asks the host whether the file changed since the version it holds. A host that cannot say (no date or tag on its answers) has the file downloaded, and its content compared with the kept zip. A source from the `gtfs2` folder is checked the same way: a new zip copied over the old one is a new version.

In **Notify** mode, a new version shows on the update entity, and the event `gtfs2_source_update_available` fires once per version, with `file` (the source name), `installed` and `latest`.

### What a refresh does

A refresh, whether started by a check in **Install automatically** mode, the update entity's **Update** button, the refresh button, a Repairs fix or the `update_gtfs` action:

1. **Downloads** the new zip from the source's address (with its key), beside the current one. Nothing is replaced until the download is complete and proven to be a GTFS feed.
2. **Checks** the new version: every line your sensors read must still have trips in it. If one has none (the operator renumbered or removed it), the refresh is refused and the current timetable stays; a Repairs issue names the lines (see [Repairs](#repairs)). A line nobody reads that disappeared simply goes.
3. **Rebuilds** the database from the new zip, with the lines the source follows (every line for a source read whole), beside the current one, and compacts it.
4. **Switches** to the new database in one step.

Your sensors keep answering on the current timetable during the whole refresh, and read the new one from their next update. They keep their names, their settings and their history: nothing is created again. Only one refresh of a source runs at a time; a second one asked meanwhile is dropped.

If anything fails, the current zip and database stay in place, the sensors keep running on them, and a Repairs issue says the update did not go through.

If the download went through but the rebuild did not, the new zip is already kept: the next refresh, the button and the Repairs fix rebuild from it without downloading it again.

An `update_gtfs` action call can set `check_source_dates`, which refuses a new file whose dates are all in the future. See [Actions](Actions).

### The update entity

Each source has an update entity, **Static feed** (for example `update.gtfs_tao_static_feed`; your entity id may differ). It shows:

- the **installed version**: what the database was built from;
- the **latest version**: what the last check learned from the host;
- **update available** when the two differ, and the **Update** button to install it;
- a progress state while a refresh runs, whatever started it.

A version is named by the host's `Last-Modified` date, else the start of its `ETag`, else the start of the file's hash, else the download date. In **Do nothing** mode, nothing checks, so the latest version always equals the installed one and there is nothing to install: use the button.

![The Static feed update entity of the tao source, up to date](images/data-sources-update-entity.png)

Its attributes:

| Attribute | Meaning |
|---|---|
| `file` | the source name |
| `last_check`, `last_check_result` | when the host was last asked, and its answer: `unchanged`, `changed`, `unknown` (the host gives no date or tag) or `error` |
| `zip_version` | the version of the kept zip |
| `built_at`, `downloaded_at` | when the database was built, and when its zip was downloaded |
| `version_source` | `recorded` when the build was recorded, `assumed` when the installed version is read from the kept zip |
| `source_url` | the address the last download came from (key masked) |
| `configured_url` | the address the next download will ask (key masked) |
| `source_size` | the size of the zip, in bytes |
| `refresh_mode`, `check_interval`, `next_check` | the mode, the frequency in hours, and when the next check runs |
| `feed_version`, `last_service_day` | what the kept zip says of itself, and the last day it has service |

### The refresh button

Each source has a button, **Refresh static feed**. It refreshes the source now, whatever the versions say and whatever the mode: for a file republished without a new date, a source with checks off, or a source whose database is missing. When the kept zip is newer than the database (a rebuild that failed), the button rebuilds from it instead of downloading again.

If a refresh of the source is already running, the button says so. If the refresh fails, it says "The refresh of <name> failed, the current data stays".

### Installing at a time of your choice

In **Notify** mode, an automation can install at an hour that suits you:

```yaml
automation:
  - alias: Install a new TAO timetable at 01:30
    triggers:
      - trigger: time
        at: "01:30:00"
    conditions:
      - condition: state
        entity_id: update.gtfs_tao_static_feed
        state: "on"
    actions:
      - action: update.install
        target:
          entity_id: update.gtfs_tao_static_feed
```

You can also trigger on the event `gtfs2_source_update_available` to be told when a version comes out.

## Freeing disk space

When you remove a sensor, the timetable of its line stays in the source: you may want it back tomorrow. Nothing is removed by itself. Three ways free the space:

- **The Repairs fix of a line nobody reads** drops that one line (see [Repairs](#repairs)).
- **Free up disk space** on the closing screen of a journey (**Sensor created**) opens:

  **Free up disk space**: "The source **<name>** takes **<size>**. Most of it is timetables for lines no sensor reads. **K** line(s) kept, **D** removed."

  Submit to remove the lines no sensor reads and compact what remains. The lines just imported in this flow are kept. It takes a few seconds, and ends with "Disk space freed. The source now takes <size>." A removed line can be added back later, by creating a journey on it.

- **The actions** `prune_datasource` (remove the lines no sensor reads) and `intern_datasource` (compact the database), on one source or all of them, with a dry run. See [Actions](Actions).

A source read whole (local stops, or a train journey holding to no line code) keeps every line: nothing is removed from it, it is only compacted. Sensors keep reading during all of these.

![The Free up disk space screen of the palmbus source](images/data-sources-free-up-disk-space.png)

## Disk use

What a source takes on disk:

- **the zip**, as published, kept whole: it is what every rebuild starts from. Shapes (the drawing of the lines) are read from it and never imported.
- **the database**, with only the lines your sensors follow, compacted at every refresh. A few lines of a national network stay small; a source read whole by a local stops entry holds the whole network.
- small record files, and while an import or a refresh runs, a temporary copy of the database beside the real one. Keep free space for that copy.

The source's update entity gives the zip's size (`source_size`); the **Free up disk space** screen gives the database's.

## Files on disk

All in the `gtfs2` folder of your configuration, named after the source:

| File | What it is |
|---|---|
| `<name>.zip` | the feed as downloaded, the only full record of it |
| `<name>.zip.meta.json` | what the host said of that zip (address, date, tag), its hash, size and dates |
| `<name>.sqlite` | the database the sensors read |
| `<name>.sqlite.meta.json` | which version the database was built from |
| `<name>.zip.rail`, `<name>.zip.shapes` | the trains and the line drawings read from the zip, kept to be faster next time |

While an import or a refresh runs, you also see `<name>.zip.new`, `<name>.import.sqlite`, `<name>.refresh.sqlite` and `.sqlite-journal` files. They go away when the work ends, or at the next run after a crash. Do not edit or delete files while a refresh runs.

Map files go to `www/gtfs2/`: see [Maps and files](Maps-and-files).

## The source's entities

Each source's device ("GTFS - <name>") holds:

| Entity | Kind | What it says or does |
|---|---|---|
| **Static feed** | update | installed and latest version, **Update** (see [The update entity](#the-update-entity)) |
| **Refresh static feed** | button | refresh now (see [The refresh button](#the-refresh-button)) |
| **Realtime enabled** | switch | read the realtime feeds or not, settings kept |
| **Realtime** | diagnostic sensor | whether realtime runs, and why not |
| **Timetable** | diagnostic sensor | the last day the timetable runs |

![The device page of the tao source with its five entities](images/data-sources-device-page.png)

### Realtime sensor

Its state:

- `off`: the source has no realtime feed;
- `disabled`: the **Realtime enabled** switch is off;
- `unknown`: no sensor of the source has run yet since the start;
- `active`: the feeds are read;
- `paused`: the feeds are not read now, outside the realtime window.

Its attributes: `rt_paused` (why: `out_of_window` when today has service but not now, `no_service_today`, or `overtime_cap` when the two hours of extension ran out), `window_start` and `window_end` (the current or today's window), `extended_until` (how far a late vehicle stretched it), `checked_at`.

### Timetable sensor

Its state is the last day the kept timetable has service, read from the zip's calendars. Its attributes:

- `timetable`: `valid` (more than 7 days left), `ending` (7 days or less), `expired` (past), or `unknown` (the zip does not say);
- `days_left`: days until the last service day, 0 on that day, negative past it;
- `first_service_day`;
- `feed_start_date`, `feed_end_date`, `feed_version`, `feed_publisher`: what the feed's `feed_info.txt` says of itself, when it has one.

The last service day is read from the calendars, not from `feed_end_date`, which some publishers set far from the real end. When a timetable reads `expired`, every sensor of the source shows nothing: refresh the source, or check whether the provider publishes a new file at another address.

## Repairs

Problems that last and can be acted on appear in **Settings > System > Repairs**, and go away with their cause.

### GTFS: <name> was not updated (refresh failed)

"The update of <name> did not go through. The current timetable stays in place and the sensors keep running on it. The log says why. The next check tries again."

Raised when any refresh fails: the download (host down, wrong address or key, not a feed), the import, or the switch to the new database. **Submit** tries the update now, in the background: from the kept zip when it is newer than the database, from the host otherwise. If it fails again, the issue comes back. A refresh that goes through clears it.

### GTFS: <name> was not updated (lines missing)

"The new version of <name> no longer carries any trip for **<lines>**. The current timetable stays in place and the sensors keep running on it."

The new version lost lines your sensors read, so the refresh is refused. This issue has no fix button, because only you can tell a renumbered line from a removed one:

- if the operator renumbered the line, recreate its sensor on the new line;
- if the line is gone, remove its sensor.

The next update then goes through. If every line is listed, the file itself is probably broken: wait for the next version. Meanwhile the timetable runs out at some point: watch the source's **Timetable** sensor.

### GTFS: <name> keeps a line nobody reads (line orphaned)

"The last sensor reading line **<line>** was removed, but its timetable is still in <name>."

Raised when you remove the last sensor of a line. **Submit** drops the timetable of this line alone from the source; the other lines stay, and the sensors keep reading meanwhile. Keeping it only costs disk space, and adding a sensor on the line again clears the issue. The fix refuses when:

- a train or local stops sensor reads the source whole: nothing is removed;
- a sensor reads the line again: it stays;
- the source is being updated: try again once it is done;
- it is the source's last line: remove the source instead.

### GTFS: <name> no longer feeds any sensor (source unused)

"The last sensor of **<name>** was removed (line **<line>**). Its timetable and its zip stay on disk until you remove the source."

Raised when you remove the last sensor of the only line the source holds. It has no fix: remove the source from the main menu (**Remove a data source and free up disk space**), or add a sensor on it again, which clears the issue.

## Removing a source

On the integration page, click **Add entry** and pick **Remove a data source and free up disk space**:

- **Data source to remove**: the source. "The `.zip` and the database are both removed from `gtfs2`."

<!-- capture: the "Remove a data source" screen -->

What goes:

- the zip, the database and every file of the source in the `gtfs2` folder;
- the source's entry and its five entities.

What stays:

- the journey and local stops entries of that source. Their sensors stop working: remove them yourself, from the integration page. Removing them first is tidier.
- the map files in `www/gtfs2/` of those sensors, until you remove the sensors.

The removal waits for a refresh or an import of the same source to end.

Deleting only the source's entry from the integration page (its three-dot menu) removes no file, and the entry comes back at the next start while the database is in the folder. Use the menu above to remove a source.
