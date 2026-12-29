# Kad stiže

Kad stiže is an Android app that shows when a bus in Novi Sad usually arrives at your stop. The app is not published yet.

For now, this repository only has the data that the app downloads.

| File | Content |
|---|---|
| `data/last-updated.txt` | When the data was last updated, in UTC |
| `data/data.zip` | Bus stops, lines and arrival times |

The app reads `last-updated.txt` first. It downloads `data.zip` only when the data is newer than what it already has.

## Good to know

- The times are calculated from real buses. They are not official, and a bus can come earlier or later.
- This project is not connected to JGSP Novi Sad.
- Stops and routes come from [OpenStreetMap](https://www.openstreetmap.org/copyright), under the [ODbL](https://opendatacommons.org/licenses/odbl/). © OpenStreetMap contributors.
