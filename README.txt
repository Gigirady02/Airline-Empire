AIRLINE EMPIRE v0.12.3

Fixes and improvements:
- Replaced the connection desk with a home-hub directional selector. The first leg must arrive at the home hub; the second leg must depart from it.
- The second-leg list is rebuilt every time the first leg changes and cannot contain unrelated routes.
- Added optional creation of a missing onward route from the home hub.
- Connection creation validates both route directions, assigned aircraft, estimated arrival, minimum transfer time and duplicate itineraries.
- Rebuilt aircraft schedule as a seven-day timeline with a 00:00–24:00 horizontal axis divided into hourly intervals.
- Timeline bars show outbound and return sectors from departure to estimated arrival; linked protected connections are also listed.
- Added estimated arrival times alongside departures in airport slot coordination, timetable tables, dispatch board and aircraft schedule.

Installation:
1. Export a save backup from More.
2. Extract this ZIP.
3. Upload all files inside airline_empire to the GitHub Pages repository root, replacing previous files.
4. Commit and reopen the GitHub Pages site in Safari. If the previous version remains cached, close the tab and reopen the site.

Timing note:
Arrival times are estimates based on route distance, aircraft cruise speed and a fixed 35-minute allowance. They do not model winds, air traffic control, airport taxi times or local time zones. The schedule timeline is a planning visualisation, not an operational dispatch release.
