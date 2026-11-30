AIRLINE EMPIRE v0.12.2

Connection desk correction:
- First-leg choices are restricted to routes arriving at the airline's home hub.
- Second-leg choices are restricted to routes departing from the first leg's destination (the home hub).
- Connection creation validates both directions against the home hub.
- For an MXP-based airline, valid journeys now take the form LHR -> MXP -> FCO, not MXP -> LHR -> FCO.

Installation:
1. Export a save backup from More.
2. Extract this ZIP.
3. Upload all files inside airline_empire to the GitHub Pages repository root, replacing the previous files.
4. Commit and reopen the game in Safari. If the old version persists, close the old tab and reopen the site.

Note: This corrects the route-direction logic. A protected connection still requires both scheduled route legs to exist and have sufficient inventory.
