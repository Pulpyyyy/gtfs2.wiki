# Installation

This page shows how to install the integration, what you see the first time you open it, and where it keeps its files.

## Requirements

- Home Assistant 2026.3.0 or newer.
- The `person` and `zone` integrations, which Home Assistant loads by default. The integration depends on them for [Local stops](Local-stops).
- Enough disk space for the timetable of your network. The integration imports only the lines you follow, so a few lines of a large network stay small. See [Data sources](Data-sources#disk-use).

Home Assistant installs the Python libraries the integration needs (pygtfs, the GTFS realtime bindings, protobuf) by itself the first time the integration loads.

## Install with HACS

[![Open your Home Assistant instance and open this repository inside HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Pulpyyyy&repository=gtfs2&category=integration)

The button opens the repository in the HACS of your Home Assistant. Without it:

1. In HACS, open the three-dot menu and pick **Custom repositories**.
2. Enter `https://github.com/Pulpyyyy/gtfs2` as the repository and pick **Integration** as the category.
3. Find **GTFS2 for Home Assistant (Pulpyyyy)** in HACS and download it.
4. Restart Home Assistant.

Releases are pre-releases for now: allow pre-releases for this repository in HACS, or it offers none.

<!-- capture: the HACS custom repositories dialog with the gtfs2 url and the Integration category -->

## Install by hand

1. Open https://github.com/Pulpyyyy/gtfs2/releases and download `gtfs2.zip` from the latest release.
2. Unpack it into a folder `custom_components/gtfs2` of your Home Assistant configuration, so that you end with `config/custom_components/gtfs2/manifest.json`. Create `custom_components` if it does not exist.
3. Restart Home Assistant.

To update by hand, replace the `gtfs2` folder with the new one and restart.

## Add the integration

Go to **Settings > Devices & services > Add integration** and search for **GTFS 2**. Its full name is "GTFS 2 (General Transit Feed Specification)".

Every later action also starts here: each time you want to add a source, a journey or local stops, you click **Add entry** on the integration's page and the same menu opens.

## First start

With no data source yet, the menu offers a single choice:

**Add a data source: the GTFS file of a transport network**

The text above it says: "You have no data source yet. Add one first: it holds the timetable of a transport network, and every sensor reads from it."

A data source is the timetable of one transport network (for example TAO in Orléans, or Palm Bus in Cannes). Every sensor reads from a source, so the source comes first. Adding it is described on [Data sources](Data-sources). Once the source is in, the same flow carries on with your first journey.

<!-- capture: the first-start menu with only "Add a data source" -->

## The main menu

Once you have at least one source, **Add entry** opens the full menu. Its text reads: "A **data source** holds the timetable of one transport network. **Sensors** read from it: as many as you like, on the same source."

| Menu choice | What it does | Page |
|---|---|---|
| **Add a data source: the GTFS file of a transport network** | Download a timetable from a web address, or use a zip already in the `gtfs2` folder | [Data sources](Data-sources) |
| **Add a journey between two specific stops** | A sensor with the next departures of one line, from one stop to another. Trains are picked from here too | [Journeys](Journeys), [Train journeys](Train-journeys) |
| **Add every departure around a location, all routes** | Departures of every stop around a person or a zone | [Local stops](Local-stops) |
| **Set the realtime feeds of a data source** | Delays, vehicle positions and service alerts for every sensor of a source | [Data sources](Data-sources#realtime-feeds) |
| **Change the timetable file of a data source and its updates** | The address and key of the timetable file, and what to do when a new version comes out | [Data sources](Data-sources#keeping-the-timetable-up-to-date) |
| **Remove a data source and free up disk space** | Delete a source, its zip and its database | [Data sources](Data-sources#removing-a-source) |

![The main menu with its six choices](images/installation-main-menu.png)

The two source settings choices ask which source first, then open the same screens as the source's own **Configure** button (see below).

## What appears on the integration page

The integration page lists one entry per item you created:

- **One entry per data source**, named after the source (for example `tao`). Its device is called "GTFS - tao" and carries the source's own entities: the update entity, the refresh button, the realtime switch and two diagnostic sensors. See [Data sources](Data-sources) and [Sensors](Sensors).
- **One entry per journey**, named after its sensor, with one sensor.
- **One entry per local stops setup**, with one sensor per stop around the person or zone.

The **Configure** button of each entry opens different screens:

- on a data source: its realtime feeds, and its timetable file and updates ([Data sources](Data-sources#the-source-settings));
- on a journey: its refresh interval, walking time and stops on the way ([Journeys](Journeys), [Train journeys](Train-journeys));
- on local stops: refresh interval, radius, time range, walking time and stop limit ([Local stops](Local-stops)).

![The integration page with the palmbus data source and two journeys on it](images/installation-integration-page.png)

## Where the files go

The integration writes in two folders of your Home Assistant configuration folder (`/config` on Home Assistant OS):

- `gtfs2/`: the data sources. For each source, its zip as downloaded (`<name>.zip`), the database the sensors read (`<name>.sqlite`), and a few small record files beside them. The folder is created the first time you add a source. To use a zip you already have, put it here. See [Data sources](Data-sources#files-on-disk).
- `www/gtfs2/`: the files for map cards (the line drawn, the vehicles, the ride of the next departure, the timetable export). Home Assistant serves this folder as `/local/gtfs2/`. See [Maps and files](Maps-and-files).

Do not edit the `.sqlite` files: a refresh replaces them.

## Languages

The setup screens, the repairs and the notifications are translated into English, French, German, Spanish and Portuguese. Home Assistant shows them in the language of your profile.

## Updating from an earlier version

Entries made by earlier versions keep working. At each start, every source found in the `gtfs2` folder or named by an existing sensor gets its own data source entry, if it has none yet. The address, the API key and the realtime feeds that the older sensors carried move to that entry. A source made from a zip in the folder gets the `file://` address of that zip.

### Coming from vingerha/gtfs2

This integration and [vingerha/gtfs2](https://github.com/vingerha/gtfs2) install into the same folder, `custom_components/gtfs2`, so only one of them can be installed. This one takes over the existing entries and sensors as described above: nothing to set up again.

1. In HACS, remove vingerha/gtfs2 (**Remove**). Your entries in **Devices & services** stay.
2. Install this one, [with HACS](#install-with-hacs) or [by hand](#install-by-hand).
3. Restart Home Assistant.

The migration is one way: going back to vingerha/gtfs2 afterwards is not supported.
