# Dartmouth Campus Shuttle Map Redesign

![Trip finder showing a ride from Brockway SB to Tuck Circle on the Summit on Juniper Campus Connector](assets/trip-finder-demo.webp)

*Trip finder showing a ride from Brockway SB to Tuck Circle on the Summit on Juniper Campus Connector*

A redesign of the Dartmouth campus shuttle map ([original](https://maps.trilliumtransit.com/map/feed/dartmouth-vt-us)), where the goal is to take a map that only shows lines and pins and make it answer the question riders actually have: *which bus do I take, and when does it come?*

Open by visiting ([`forrestleung.com/#redesign`](https://forrestleung.com/#redesign)) in any browser.

## What it Does

- Trip finder: "Where are you headed?" asks for a start (or current location) and a destination, then recommends a route, with a transfer if needed.
- Focused map: The recommended route stays bright and everything else fades. The boarding stop pulses, and a dotted line in the route's color traces the ride to your destination.
- Recent trips: The last three searches are saved on your device for one-tap repeats.
- Next bus times: Calculated from the real timetables in EST. Sachem's Saturday service links to [Advance Transit](https://ride.advancetransit.com/saturday-blue-red).
- Simulated buses: Bus icons move along each route during service hours, timed from the schedule and labeled as simulated.
- Route toggles: On/off switches show or hide each route, with your choice remembered.
- Readable stops: Numbered stop dots in each route's color, plus a popup showing the next stop, the next bus, and a "Go here" shortcut.
- Phone layout: On small screens the sidebar becomes a bottom sheet.

## Design Decisions

| Problem in Original | Change |
|---|---|
| The map shows routes but never asks where you are going | The trip finder leads the sidebar |
| Every route is drawn equally loud | Only the recommended route is highlighted, and the rest fade |
| A loop's first and last stop sit on the same spot, so one hides the other | Merged into one dot labeled "1/13" |
| The legend did not look clickable | Replaced with on/off switches, a familiar toggle signifier |
| Times depended on the viewer's time zone | All times are computed in America/New_York |

## Tech Stack

- [Leaflet](https://leafletjs.com/) (First iteration was generated with [Folium](https://python-visualization.github.io/folium/))
- Esri World Light Gray basemap tiles
- Plain HTML, CSS and JavaScript, with no framework

## Limitations

- No live bus positions, asthe official live feed is not publicly available. The simulated buses show the design idea of the  With access to the agency's GTFS-realtime vehicle positions feed, real positions could replace the simulation.
- Timetables are entered by hand from the published schedules and need updating if service changes.

## Credit

Route and stop data comes from Dartmouth's shuttle service via Trillium Transit. Map tiles are from Esri, HERE, Garmin and © OpenStreetMap contributors.