# GTFS2 for Home Assistant

GTFS2 brings the timetables of your bus, tram, metro, ferry and train networks into Home Assistant. It reads the GTFS files transport networks publish (the static timetable, and the realtime feeds when the network has them) and turns them into sensors: the next departures of your commute, the departures around your home, the vehicles on a map.

Everything is set up from the Home Assistant interface. You do not edit `configuration.yaml`.

![Trams A and B and bus 40 at Gare d'Orléans, shown by the GTFS2 Live Card: departures board and line map](https://raw.githubusercontent.com/Pulpyyyy/gtfs2-live-card/main/images/hero-light.png)

## What it does

**Timetables**

- A **journey sensor** gives the next departures of one line from one stop to another, with the arrival time at your destination and the ride time.
- **Several stops at each end**: board at whichever of two stops comes first, get off at the stop that suits you; a stop on the way can be a connection. See [Journeys](Journeys).
- **Trains**: pick the departure and arrival stations, then the lines; you get one sensor a line. See [Train journeys](Train-journeys).
- **Local stops**: the departures of every stop around a zone or a person. See [Local stops](Local-stops).
- A **return journey** can be created at the same time as the outward one.

**Data sources**

- Download a network's file from its web address, or use a zip you put in the `gtfs2` folder. Providers that ask for an API key are supported.
- **Only the lines you follow are imported.** A few lines of a national network stay small and fast to set up; more lines can be added at any time.
- **New timetables are found and installed for you** if you want: a check each night, an update entity with an Install button, or a refresh button. A refresh never breaks what works: the current timetable stays until the new one is built and checked.
- **Repairs** tell you when an update failed, when a line you follow disappeared from the new timetable, or when a line no sensor reads still takes disk space.
- A **Timetable** sensor per source says until when the timetable runs.

**Realtime**

- Delays, cancelled trips and skipped stops from the trip updates feed, applied to each listed departure.
- Vehicle positions for a map, and service alerts with their cause and effect.
- Set once per source and shared by all its sensors: one download for all of them. Feeds are read only while your lines run.

**Maps and cards**

- Files for map cards: the drawing of the line, the stops, the vehicles, the full ride of each listed departure. See [Maps and files](Maps-and-files).
- Actions to list the departures or arrivals of a stop and the stops of a trip, for scripts and cards. See [Actions](Actions).

**Languages**: English, French, German, Spanish, Portuguese.

## The card

The [GTFS2 Live Card](https://github.com/Pulpyyyy/gtfs2-live-card) is a Lovelace card made for this integration. It shows the departures board of your lines and journeys (realtime delays, struck trips, alerts, where a run really ends) and draws them on a map with the vehicles. It is installed separately, through HACS or by hand: see its README. [Maps and files](Maps-and-files) says what it reads.

## Requirements

- Home Assistant 2026.3 or newer.
- The GTFS file of your network. Most networks publish it on their open data page; national open data portals and the Mobility Database list most of them.

## Pages

1. [Installation](Installation): install, first start, the main menu, where files go.
2. [Data sources](Data-sources): add a source, API keys, realtime feeds, which lines are imported, keeping the timetable up to date, disk space, Repairs.
3. [Journeys](Journeys): a bus, tram, metro or ferry journey, screen by screen; stops on the way and connections; the return journey.
4. [Train journeys](Train-journeys): stations first, then the lines, one sensor a line.
5. [Local stops](Local-stops): departures around a zone or a person.
6. [Sensors](Sensors): every entity, its state and attributes, and what realtime changes.
7. [Actions](Actions): every action, its fields and an example.
8. [Maps and files](Maps-and-files): the files written for map cards, and the GTFS2 Live Card.
9. [Performance](Performance): setup time, disk, memory and CPU, measured on real networks.
10. [Troubleshooting](Troubleshooting): what to check when something does not show.

## About this fork

This integration is a fork, rebuilt around a few problems that keep coming back with real networks: a setup made for GTFS specialists, very large feeds, timetables to keep up to date by hand, refreshes that could break a working install, inconsistent feeds. Three documents in the repository tell more:

- [WHY_FORK.md](https://github.com/Pulpyyyy/gtfs2/blob/refactor/architecture/WHY_FORK.md): why the fork exists, the problems it fixes and what it costs.
- [CONCEPTS.md](https://github.com/Pulpyyyy/gtfs2/blob/refactor/architecture/CONCEPTS.md): the concepts it is built on (source, datasource, edition, journey, place, station...), in plain words.
- [ARCHITECTURE.md](https://github.com/Pulpyyyy/gtfs2/blob/refactor/architecture/ARCHITECTURE.md): for developers, where each responsibility lives and why.

## Credits

This integration is a fork of [gtfs2](https://github.com/vingerha/gtfs2) by Arjan ([@vingerha](https://github.com/vingerha)). Many thanks to him: his integration is what this work grew from, and its ideas and its wiki inspired this one. Thanks also to those he thanked for helping it along: [@joostlek](https://github.com/joostlek), [@mxbssn](https://github.com/mxbssn), [@mark1foley](https://github.com/mark1foley) for his GTFS realtime integration, and [@mordyovits](https://github.com/mordyovits) for the documentation.

Issues and ideas: [github.com/Pulpyyyy/gtfs2/issues](https://github.com/Pulpyyyy/gtfs2/issues).
