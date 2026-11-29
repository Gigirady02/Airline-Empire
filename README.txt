AIRLINE EMPIRE — BUILD 0.2

CONTENTS
- index.html: complete playable game
- manifest.json: installable web app metadata (orientation: any)
- sw.js: versioned service worker for offline caching

QUICK START
1. Extract the ZIP package.
2. For a quick desktop test, open index.html in a modern browser. Browser local storage saves progress.
3. For iPhone installation and reliable offline caching, host all three files over HTTPS (GitHub Pages works).
4. Open the HTTPS address in Safari, tap Share > Add to Home Screen, then launch from the Home Screen.
5. Load the game once while online. The service worker caches the app shell for later offline use.

LANDSCAPE MODE
Rotate the iPhone sideways. The interface automatically switches to a wide-screen layout with denser dashboards and a landscape-friendly navigation bar. The web app requests orientation:any; iOS Safari controls physical rotation, so no orientation lock is imposed.

NEW IN BUILD 0.2
- Expanded global airport directory (more than 100 airports).
- Timetable editor: departure time, operating days, frequency, aircraft and turnaround target.
- Daily dispatch board with simulated delays, cancellations, aircraft rotation conflicts and airport slot congestion.
- Crew establishment management for pilots and cabin crew, recruitment costs and recurrent training. Crew coverage is checked against planned sectors.
- Component health indices for engines, APU, landing gear and airframe, plus engineering maintenance actions.
- Connecting passenger flow estimates and missed-connection tracking through the home hub.
- AI airline competitors with changing competitive strength that affects market share.
- Slot/capacity pressure overview for airports used by the network.
- Migration of existing v0.1 saves to the v0.2 data structure.
- Versioned service-worker cache to ensure updated files replace the old build.

IMPORTANT SIMULATION LIMITATIONS
This remains an illustrative management game, not a certified airline operations planning tool. Crew duty limits, flight-time limitations, real aircraft maintenance programmes, MEL/CDL rules, real airport slot coordination, real passenger itinerary choice and live operational data are simplified game systems. Airport traffic, costs and performance values are fictionalized estimates. The component health index is not an airworthiness record.

SAVES
Progress is stored locally in the browser. Use More > Export JSON for backups. Import JSON on another device/browser to restore. Local browser storage is not automatically synchronized between devices.
