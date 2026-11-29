AIRLINE EMPIRE v0.5
===================

Offline-first airline management simulation for iPhone, iPad and desktop browsers.
Designed for GitHub Pages and Safari Add to Home Screen.

NEW IN v0.5
-----------
- Flight-level passenger booking inventory with a rolling 60-day booking horizon.
- Progressive ticket sales rather than treating all passengers as last-minute demand.
- Economy booking buckets Q/H/M/B/Y, business D/C/J and premium A/F.
- Dynamic fare multipliers based on advance-purchase lead time, remaining inventory and demand pressure.
- Overbooking, simulated no-shows and denied-boarding indicators.
- Booking ledger by route and departure, including sold seats, capacity, booked load and ticket value.
- Individual aircraft schedule viewer from each aircraft card in Fleet.
- Seven-day aircraft operating programme with flight number, date, departure time, sector and block time.
- Offline cache updated to v0.5.

INSTALL / UPDATE
----------------
1. Extract this ZIP.
2. Upload the contents of the airline_empire folder to the ROOT of your GitHub Pages repository.
3. Replace index.html, sw.js, manifest.json and README.txt.
4. Commit the changes and wait for GitHub Pages to publish.
5. Open the Pages URL in Safari. If the previous version remains visible, close the installed web app and reload the website once while online.
6. Add to Home Screen from Safari if not already installed.

SAVE DATA
---------
The game saves locally in the browser. Before replacing versions, use the in-game save export in More and keep the JSON backup. Existing v0.2-v0.4 saves are upgraded when loaded. The new booking ledger starts accumulating from the current simulated date; it cannot recreate tickets sold before v0.5 was installed.

IMPORTANT MODEL LIMITATIONS
---------------------------
This is a management-game simulation, not airline reservation, dispatch, crew legality, maintenance release or revenue-management software. Booking curves, fare buckets, no-shows, overbooking and aircraft rotations are simplified approximations. The aircraft schedule is a planning view generated from route assignments, weekly frequency, preferred departure time and turnaround targets; it is not a conflict-free operational flight plan. Review schedules for overlapping duties and positioning constraints.

The app is offline-capable after the first successful online load through GitHub Pages. Browser storage may be cleared by device settings; export save backups regularly.

PASSENGER MODEL DETAILS
-----------------------
The v0.5 booking engine creates individual ticket records (PNR, booking date, flight date, passenger segment, cabin, booking class, fare, sales channel, loyalty flag and itinerary choice). It estimates connecting itineraries through the airline hub and includes loyalty demand in the booking pool. The route-share model compares the airline offer with AI competitor utility. Ticket records are kept for a rolling history and capped to protect local device storage.
