# Performance

How long a source takes to set up, how much disk and memory it uses, and what the integration costs while it runs, compared with [gtfs2](https://github.com/vingerha/gtfs2), the integration this one was forked from. Both were measured on the same feeds, from the same zips.

The short version: following a few lines of a network, the setup is 3 to 77 times faster and the database 2 to 380 times smaller, because only those lines are imported. Importing every line costs about the same on both sides. At rest, this integration uses about half the CPU.

## Following a few lines

This is the normal use: a source holds only the lines your sensors follow. The other integration imports the whole feed whatever you follow.

### On the test virtual machines (2026-10-04)

Two Home Assistant 2026.10.0b0 virtual machines on the same host (HAOS, 2 vCPU, 3.8 GB each), the same zips on both, the same 17 journeys and 4 local stops created through each side's setup screens.

| Source (lines in the feed) | This integration: lines followed | Time | Database | Whole-feed import: time | Database |
|---|---|---|---|---|---|
| Zou! rail (43) | 1 line | 1.4 s | 0.6 MB | 21 s | 37 MB |
| Filibus, Chartres (84) | 3 lines | 12 to 13 s | 10 to 13 MB | 35 to 36 s | 46 MB |
| Palm Bus, Cannes (45) | 3 lines | 45 s | 40 to 50 MB | 122 to 125 s | 155 MB |
| A US light rail and bus network (81) | 3 lines | 77 to 81 s | 64 to 77 MB | 457 to 468 s | 570 MB |
| BART (14) | all | 9 s | | 9 to 9.5 s | |

### On a desktop computer, larger feeds (2026-09-01)

The same code of both integrations run outside Home Assistant on a desktop computer (NVMe disk), one line followed against the whole feed:

| Feed (zip size) | Line followed | Time | Database | Whole feed: time | Database | Faster / smaller |
|---|---|---|---|---|---|---|
| Palm Bus (15 MB) | B | 11.4 s | 11.8 MB | 113.7 s | 161.8 MB | 10x / 14x |
| TAO, Orléans (21 MB) | 40 | 13.7 s | 27.8 MB | 473.2 s | 826.1 MB | 35x / 30x |
| SNCF trains (4 MB) | K8+ | 2.5 s | 0.8 MB | 154.2 s | 167.8 MB | 62x / 210x |
| Netherlands, national (193 MB) | GVB 1 | 25.1 s | 5.4 MB | 1931 s (32 min) | 2057 MB | 77x / 380x |

On a Home Assistant box, the national Dutch feed takes about an hour to import whole; the one line took 27 s.

## Importing every line

When a source must hold every line (a [local stops](Local-stops) entry reads them all), both integrations import the whole feed. Measured on the test virtual machines, one at a time:

| Source | This integration | Whole-feed import | Difference |
|---|---|---|---|
| Zou! rail | 22.0 s | 21.0 to 22.6 s | +1 % |
| Palm Bus | 122 s | 117.6 to 125 s | about 0 % |
| The US network above | 488 s | 465 s | +5 % |

Database sizes are close too (583 MB against 570 MB, 158 MB against 155 MB). The few percent left are the filter that drops stops and calendars no trip uses, and the direction repair.

## Memory

| | This integration | Whole-feed import |
|---|---|---|
| Home Assistant memory during an import, lines followed | +30 to 50 MB | |
| Same, every line | +456 to 719 MB | +665 MB to 1.6 GB |
| Temporary disk during an import | about the size of the final database | about the size of the final database |

The other integration imports in a separate process, which is where its memory peak comes from.

## While it runs

Measured over 30 minutes at rest, realtime on, same journeys on both sides:

| | This integration | Other integration |
|---|---|---|
| CPU | 78 s per hour (45 sensors) | 160 to 182 s per hour (31 to 35 sensors) |
| CPU, sources holding every line | 96 s per hour (50 sensors) | |
| Memory | 571 to 622 MB | 547 to 686 MB |

Here realtime feeds are downloaded once per source for all its sensors, and only while its lines run; the other integration reads them per sensor. How much of the difference each part explains was not measured.

## Setup screens

Median time of a screen while creating the 17 journeys, in seconds (slowest in brackets):

| Screen | This integration | Other integration |
|---|---|---|
| Line | 0.06 (0.44) | 0.07 (0.26) |
| Departure stop | 0.20 (2.42) | 0.20 (0.82) |
| Towards | 0.24 (0.88) | 0.66 (0.89) |
| Destination | 0.08 (0.49) | 0.58 (0.94) |

The slowest departure stop screen is the first journey of a source, right after its import.

## Actions

`extract_departures` and `extract_arrivals` answer 1.5 to 7 times faster on most stops (0.03 s against 0.20 s on Zou! rail), a little slower on two Palm Bus lines (0.3 to 0.46 s against 0.21 to 0.23 s). `extract_trip_stops` answers in about 0.015 s on both sides.

## What it costs

- **The interface answers a little slower during an import**: about 300 ms instead of about 15 ms, never more than half a second, because the import runs inside Home Assistant rather than in a separate process. That is also why it uses so much less memory.
- **Start-up**: on 2026-10-04 the sensors came back 63 s after a restart against 47 s. Since 2026-10-05, the local stops sensors and the route drawings no longer hold the start: all sensors are back 47 to 50 s after the restart call (measured on this integration alone).

## How it was measured

- Test virtual machines: the same host, the same zips (checksums compared), each side's own setup screens, measured in parallel unless said otherwise, one or two runs per case. CPU and memory are those of the Home Assistant container, the other integration's import process included. The interface wait is a request to Home Assistant every 100 ms.
- Versions: this integration as of 2026-10-04, the other integration as of the same day.
- Figures move with versions and with your hardware: take them as orders of magnitude.
