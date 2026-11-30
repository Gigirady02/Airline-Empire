AIRLINE EMPIRE v0.13.3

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
