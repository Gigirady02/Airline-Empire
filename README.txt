AIRLINE EMPIRE — VERSION 0.4
Offline-first global airline management simulation for iPhone and desktop browsers.

INSTALL / UPDATE ON GITHUB PAGES
1. Download and extract this ZIP archive.
2. Open your existing GitHub Pages repository.
3. Upload the contents of the airline_empire folder to the repository ROOT.
4. Replace index.html, manifest.json, README.txt and sw.js when prompted.
5. Commit the changes and wait for GitHub Pages to publish.
6. Open the HTTPS Pages URL in Safari and reload. The service worker cache is versioned v04.

VERSION 0.4 — PASSENGER AI AND ROUTE INTELLIGENCE
- Replaced the old low-range fixed-looking route market estimate with a larger city-pair market model based on airport throughput, distance, airport quality, domestic/international markets, historical era, seasonality and macroeconomic conditions.
- Passenger choice is segmented into business, leisure and VFR demand.
- Market share responds to fare competitiveness, business fares, frequency, brand awareness, reputation, service standard, aircraft condition, network presence and AI competitor capacity/strength.
- Route demand is calculated per departure and constrained by the actual cabin configuration; unsatisfied demand is tracked rather than silently converted into passengers.
- Variable route frequency uses a saved flight accumulator so low-frequency routes still operate over time instead of rounding to zero every day.
- Corrected route sector, passenger, fuel, maintenance and airport-cost scaling to use actual scheduled sectors rather than double-counting round trips.
- Every opened route stores a rolling 90-day history of passengers, load factor, revenue, direct costs, contribution, market share and unserved demand.
- Network view includes route performance comparison and an individual route analysis panel.
- Route launch preview now estimates addressable market, estimated share, demand per departure, load factor, weekly revenue/cost and break-even load factor before opening a route.
- Demand view includes passenger AI market intelligence and route-by-route analysis shortcuts.
- Existing v0.3 saves are upgraded in place. Version 0.4 saves are recognised on subsequent launches.
- Service worker cache updated to v0.4 to prevent the previous version from being served after deployment.

SAVE COMPATIBILITY
Existing v0.2/v0.3 browser saves are upgraded in place. Export a save backup before updating as a precaution. Saves are local to the browser/device and are not automatically synchronised between devices.

SIMULATION LIMITATIONS
Passenger volumes, fare elasticity, competition, airport catchments, historical scaling and operating economics are illustrative game models. Airport annual throughput is used as a proxy for catchment and market size; this is not a real airline market forecast. The game is not certified for real-world airline dispatch, crew legality, engineering, airworthiness or financial use.
