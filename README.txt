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
