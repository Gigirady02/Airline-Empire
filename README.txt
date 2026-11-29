AIRLINE EMPIRE v0.6
===================

Offline-first global airline management game for iPhone, iPad and desktop browsers. Designed for GitHub Pages and Safari Add to Home Screen. Landscape and portrait layouts are supported.

NEW IN v0.6
-----------
- Expanded catalogue with 38 additional distinct aircraft variants across Airbus, Boeing, Embraer, Bombardier, ATR and De Havilland families. Variants have separate seat capacity, range, fuel use, maintenance, acquisition and lease values.
- Historical aircraft availability is filtered by scenario year in the acquisition catalogue. Out-of-production aircraft can remain available as used-market types in later eras. Starting aircraft are also replaced with period-appropriate models when the default starter fleet would be anachronistic.
- Searchable aircraft catalogue and per-variant specifications.
- Weekly aircraft rotation editor: assign aircraft to routes, set round-trip frequency, departure time and turnaround target.
- Basic same-aircraft departure overlap checks and range validation.
- Fleet assignment optimiser for unassigned routes, using range, runway compatibility, aircraft condition, capacity and fuel consumption.
- Competitor airline networks with hubs, route portfolios, fleet scale and direct-route capacity pressure affecting passenger demand.
- Airport infrastructure investment for gates, terminal capacity, handling quality and daily slot throughput.
- Route analysis now includes competitor route pressure, route-level overbooking caps and market-based fare recommendation.
- Connecting passenger records now carry linked itinerary-leg references and transfer-time metadata (simplified game model).
- Offline cache updated to v0.6.

INSTALL / UPDATE
----------------
1. Extract this ZIP.
2. Upload the contents of the airline_empire folder to the ROOT of your GitHub Pages repository.
3. Replace index.html, sw.js, manifest.json and README.txt.
4. Commit changes and wait for GitHub Pages to publish.
5. Open the Pages URL in Safari. If the previous version remains visible, close the installed web app and reload once while online.
6. Add to Home Screen from Safari if not already installed.

SAVE DATA
---------
The game saves locally in the browser. Export a JSON backup from More before updating. Existing v0.5 saves are migrated when loaded; v0.6 settings are initialised automatically.

MODEL LIMITATIONS
-----------------
Aircraft performance, prices and maintenance values are simplified game-balancing estimates, not certified aircraft performance data. Historical introduction/retirement years are approximate. Competitor networks are strategic market simulations, not complete airline operational schedules. Connecting itineraries are linked as simplified game records and do not yet guarantee inventory across both legs. The rotation editor checks obvious same-aircraft time overlaps but is not a full day-of-week tail assignment optimiser; it does not yet solve all positioning, curfew, slot, crew legality or maintenance constraints. Airport infrastructure upgrades affect the game model and are not real airport capacity data.

This is a management-game prototype, not airline dispatch, crew legality, maintenance release or commercial revenue-management software. Export backups regularly because browser storage can be cleared by device settings.
