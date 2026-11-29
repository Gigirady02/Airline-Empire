AIRLINE EMPIRE v0.9
===================

Offline-first global airline management game for iPhone, iPad and desktop browsers. Designed for GitHub Pages and Safari Add to Home Screen. No online API is required for the game simulation or embedded world map.

NEW IN v0.9 — FLEET, ENGINEERING & OPERATIONS
--------------------------------------------
- Engine variants by aircraft family, including CFM56-5B / V2500-A5, LEAP-1A, PW1100G-JM, PW1500G, CFM56-7B, LEAP-1B, Trent 7000, Trent XWB, GEnx-1B, Trent 1000, GE90 and selected regional-aircraft engines.
- Engine selection changes fuel burn, maintenance expense and acquisition price using explicit game-balance factors. Existing aircraft can be retrofitted for a fee.
- Aircraft procurement orders now use deposits, production lead times, delivery queues and a final payment on delivery. Secondary-market orders have shorter lead times and a lower purchase price.
- Detailed cabin configuration: Economy, Premium Economy, Business and First seat allocations; seat pitch, business pitch, seat layout, product tier, IFE, Wi-Fi, seat power and premium galley.
- Airport slot desk: local departure time and requested slot duration, 30-minute slot coordination, approved / conditional / denied outcomes, and simulated operating impact for denied or conditional slots.
- Protected two-flight connections: choose two routes meeting at the same hub, set a protected seat limit and minimum connection time, and track connection inventory and missed-connection events.

ENGINE DATA & SIMULATION NOTES
------------------------------
Engine factors are simplified game-balancing assumptions rather than certified fuel-burn, shop-visit or acquisition-cost data. Some aircraft families have only one engine option in this build. Cabin Premium Economy is stored separately but shares the existing economy booking inventory to preserve compatibility with the current revenue-management model. Connection inventory is a strategic two-leg seat-capacity approximation; it does not yet perform full departure-time matching, ticket re-accommodation workflows or per-flight PNR-level seat locking. Airport slot coordination is a simplified 30-minute capacity model, not real-world IATA slot coordination.

PREVIOUS BUILDS RETAINED
------------------------
- v0.8 interactive offline world map: select airports, inspect simulated airport information and demand, and open route setup.
- v0.7 embedded vector world basemap, route arcs, airport markers, hub highlighting and zoom.
- v0.6 aircraft catalogue, weekly rotation editor, competitor network overview, airport infrastructure controls and route analysis.
- Booking curves, fare classes, route demand, fleet operations, cargo, historical starts, save export/import and other earlier game systems.

INSTALL / UPDATE
----------------
1. Export a save backup from More before updating.
2. Extract this ZIP.
3. Upload the contents of the airline_empire folder to the ROOT of your GitHub Pages repository.
4. Replace index.html, sw.js, manifest.json and README.txt. The service-worker cache is versioned to v0.9.
5. Commit changes and wait for GitHub Pages to publish.
6. Open the Pages URL in Safari. If the previous version remains visible, close the installed web app and reload once while online.
7. Add to Home Screen from Safari if not already installed.

SAVE DATA
---------
The game saves locally in the browser. Existing v0.8 saves are upgraded when loaded; a backup is strongly recommended before replacing the previous version. Browser storage can be cleared by device settings, so export backups regularly.

MODEL LIMITATIONS
-----------------
This is a management-game prototype, not airline dispatch, maintenance release, crew legality, airport slot coordination or commercial revenue-management software. Airport traffic, passenger demand, aircraft performance, engine factors, prices, congestion and connection outcomes are simulated. Full aircraft production contracts, delivery financing, per-flight connection inventory locks, connection protection and re-accommodation remain simplified.
