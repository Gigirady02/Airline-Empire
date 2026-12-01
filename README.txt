AIRLINE EMPIRE v0.13.4

Changes
- Aircraft line/internal numbers are hidden from user-facing page text and replaced by each aircraft registration. Internal IDs remain only as save/database keys.
- The individual-leg scheduler now lists only routes already opened in Network. A leg stores the selected route reference and inherits its origin/destination; arbitrary airport pairs can no longer be scheduled directly.
- Network route creation and aircraft leg scheduling remain separate workflows.

Install
1. Back up/export your current game save if available.
2. Extract this ZIP.
3. Upload the contents of airline_empire to the GitHub Pages repository root, replacing the previous files.
4. Commit, then close and reopen the game in Safari.

Notes
- Aircraft internal IDs remain in saved data to preserve references and save compatibility; they are not intended to be displayed.
- This build is syntax- and archive-validated, but has not been physically tested on an iPhone.


Version 0.13.3
- The Legs scheduler offers both directions for every opened Network route: outbound (A → B) and return (B → A).
- Each scheduled leg stores its route reference and direction, and aircraft-position validation uses the selected direction.


Version 0.13.4
- Corrected the in-game build label to 0.13.4 on the setup and simulation information screens.
- Strengthened service-worker updates: the app shell is checked against the network first, with the cached copy retained for offline use. Old Airline Empire caches are removed on activation.
- The page requests a service-worker update without relying on the browser's HTTP cache.

IMPORTANT GITHUB PAGES INSTALL
Open the ZIP and enter the airline_empire folder. Upload the FILES INSIDE that folder (index.html, sw.js, manifest.json, icons, README.txt) to the ROOT of the GitHub Pages repository, replacing the existing files. Do not upload the outer airline_empire folder as a nested folder. Then commit the changes. Open the site in Safari, reload it, and if the old version remains, close all tabs for the site and reopen it. Your saved airline data is stored in browser local storage and is not deleted by this update.


 v0.13.5
- Leg scheduler: copy the selected weekday rotation to all seven days. Existing weekly individual-leg schedules for that aircraft are replaced; the copy is validated day-by-day before saving.

 v0.13.6
 - Connection Builder now exposes each opened route as separate Outbound and Return flight options, so a round-trip route can supply an inbound connection leg.
 - Saved protected itineraries retain the selected direction for each leg.

v0.13.7
- Connection Builder now selects actual individual scheduled flight legs from the Legs page.
- Outbound and return sectors are independent records with their own weekday and departure time.
- Protected connections store references to the exact inbound and outbound scheduled legs.
- Aircraft seven-day timeline now reflects individual leg schedules when present, rather than auto-generating both directions from a route.
- Connection Builder no longer creates a separate onward route or a competing schedule.

v0.13.8
- Removed the weekly rotation editor and automatic route-level schedule distribution from the user workflow. The Legs page is the only flight scheduling editor.
- Route frequency is no longer capped at 21; individual flight legs are counted and displayed from the Legs schedule. Multiple individual flights can be scheduled on the same route.
- Fixed Copy selected day to all seven days: validation no longer sees a copied leg as conflicting with itself, and all seven days are checked before saving.
- Added drag and drop on the Legs page: move a flight to another weekday or drop it on another flight in the same day to swap their departure order. Aircraft position and turnaround checks run before changes are saved.
- Bumped the offline service-worker cache to v0.13.8.


v0.13.9
- Today's dispatch board is now generated exclusively from the individual weekday flight legs configured on the Legs page.
- Each scheduled sector is dispatched independently with its own aircraft, STD, block time, route, and operational status.
- Removed route-level weekly frequency/departure generation from daily dispatch.
- Aircraft location continuity, turnaround, range, crew, technical condition and airport slot checks are applied to the day's leg sequence.
- Previous route-frequency dispatch is intentionally not migrated; legacy route schedules no longer create dispatch flights.
- Bumped the offline service-worker cache to v0.13.9.


VERSION 0.14.0 — UNIFIED AIRLINE MANAGEMENT UPDATE
- Daily dispatch board is generated directly from individual Legs-page schedules.
- Aircraft rotations propagate inbound delays and enforce aircraft location continuity.
- Added flight-level passenger, revenue and operating-cost estimates.
- Added maintenance planning, component recovery, crew establishment and fatigue indicators.
- Added alliance and codeshare management settings.
- Aircraft procurement now supports detailed specifications and initial cabin/equipment selections.
- Aircraft cabin editor includes a schematic visual seat map, seat mix, pitch/width, galleys, lavatories, crew rest, equipment and passenger comfort amenities.
- Simulation and technical values are illustrative game mechanics, not real-world operational or airworthiness data.


VERSION 0.14.1 — FLIGHT OPERATION & REVENUE FIX
- Manually confirming a flight as Departed or Arrived now records it as operated and posts passenger revenue and operating cost.
- Flight accounting is idempotent per flight and operating date, preventing duplicate revenue when the day is processed afterwards.
- Route lookup falls back to matching the leg's airport pair when imported schedules have a missing or stale route ID.

v0.14.2 — Passenger booking forecast fix
- Fixed passenger demand generation for individual scheduled flight legs.
- Aircraft capacity now falls back to the certified type capacity when a saved cabin configuration has no valid seat mix.
- Flight demand no longer collapses to zero solely because a route record cannot be matched; a fallback fare model is used.
- Added a minimum baseline load factor so scheduled flights generate a plausible passenger forecast even on thin or newly opened markets.
- Passenger booking desk now shows the expected passenger count before the flight operates; manual confirmed bookings remain an override.
- Offline cache updated to v0142.
