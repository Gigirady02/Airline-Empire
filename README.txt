AIRLINE EMPIRE — BUILD 0.1

CONTENTS
- index.html: complete playable game
- manifest.json: installable web app metadata
- sw.js: service worker for offline caching

QUICK START
1. Extract airline-empire-iphone.zip.
2. Open index.html in a modern browser to play. The game stores progress in that browser's local storage.

INSTALL ON IPHONE (RECOMMENDED)
The installable offline app requires the files to be hosted over HTTPS (for example, GitHub Pages).
1. Create a GitHub repository and upload index.html, manifest.json and sw.js to its root.
2. Enable GitHub Pages in the repository Settings > Pages.
3. Open the published HTTPS address in Safari on your iPhone.
4. Tap Share > Add to Home Screen.
5. Launch Airline Empire from the Home Screen. After the first successful load, the service worker caches the app for offline use.

SAVE DATA
The game autosaves to the browser's local storage. Use More > Export JSON to create a portable backup. Import JSON on another device/browser to restore it. Local browser storage is not automatically synced between devices.

CURRENT SCOPE
This is an early playable prototype. Financial and demand figures are illustrative simulation values. Crew legality, full passenger itinerary/connection modelling, component-level maintenance, airport slot coordination, real weather, detailed flight timetables, AI competitors and real-world data validation are not yet implemented.
