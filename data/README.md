# Kad stiže data

Kad stiže is an Android app that shows when a bus in Novi Sad usually arrives at your stop. The app is not published yet.

This folder has the data that the app downloads. The current version is in `v1`.

| File | Content |
|---|---|
| `last-updated.txt` | When the data was last updated, in UTC |
| `data.zip` | Bus stops, lines and arrival times |

The app reads `last-updated.txt` first. It downloads `data.zip` only when the data is newer than what it already has.

## Versions

Each app reads only the version it was built for.

- New times, new stops and new fields go into the current version. Older apps ignore fields they do not know.
- When a field is renamed, removed or changes its meaning, the data goes into a new folder, such as `v2`. The old folder stays, so older apps keep working.

## Good to know

- The times are calculated from real buses. They are not official, and a bus can come earlier or later.
- This project is not connected to JGSP Novi Sad.
- Stops and routes come from [OpenStreetMap](https://www.openstreetmap.org/copyright), under the [ODbL](https://opendatacommons.org/licenses/odbl/). © OpenStreetMap contributors.
