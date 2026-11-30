AIRLINE EMPIRE v0.13.0

New systems:
- Individual aircraft flight-leg planning, with weekday and local departure time per leg.
- Multi-sector rotations can depart away from the home base when a preceding leg positions the aircraft there.
- Aircraft location continuity, route range, chronological order and 40-minute minimum turnaround checks.
- A weekly seven-day schedule view with a 00:00–24:00 hourly timeline.
- Passenger-demand planning modifiers for brand, digital and route marketing and loyalty-programme participation.
- A tiered loyalty programme with configurable earning rate, membership count and lifetime points tracking fields.
- Engine family validation: aircraft with missing or incompatible engine names are assigned the first compatible engine option from the game's aircraft-specific engine catalogue.
- Simplified pre-owned aircraft market with age, condition, cycles, asking price and instant acquisition.
- New aircraft purchase and operating lease ordering remains available through the procurement page.
- Multi-currency display conversion (USD, EUR, GBP, CHF, MAD, AED); underlying game accounting remains USD.

Important implementation notes:
- The new individual-leg scheduler is a planning and aircraft-rotation layer. The legacy route-level passenger/financial simulator is not yet fully converted to operate each new individual leg as a separate dispatch event.
- Passenger simulation is still aggregate rather than named individual passenger agents; marketing and loyalty currently provide demand-planning modifiers and programme settings, not a complete CRM/points redemption engine.
- Engine defaults use the existing aircraft-specific engine options where defined; unspecified types retain the game's generic factory-engine fallback.
- FX rates are illustrative and static, not live market rates.

Installation:
1. Export your save from More before updating.
2. Extract this ZIP.
3. Upload all files inside airline_empire to the GitHub Pages repository root, replacing the previous files.
4. Commit and reopen the site in Safari. If the previous build remains cached, close the tab and reopen the site.
