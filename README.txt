AIRLINE EMPIRE v0.13.1

Corrective release
- Fixed the economic simulation regression caused by reusing the legacy numeric loyalty balance for the new loyalty-programme settings. Loyalty programme configuration now lives in a separate loyaltyProgram field; the original numeric balance is preserved where possible.
- Kept the individual aircraft-leg scheduler as a dedicated Flight Operations page, separate from Network Planning.
- Airport labels now include the airport code and name and remain inside the zoomed map group, so labels scale with map zoom.
- Removed flight/service numbers from the main route, schedule and operational presentation; aircraft registration is the primary aircraft identifier.
- Applied a consistent styling layer to cards, tables, forms, buttons and section layouts.

Compatibility and notes
- Existing saves remain supported. If a v0.13.0 save has already converted the old loyalty balance into a string, that corrupted value is reset to zero; the new loyalty programme settings are migrated when they remain available as an object.
- Individual flight legs remain a separate planning/rotation layer. The legacy route-level economic and passenger simulator continues to dispatch from the Network route portfolio; it is not yet a full leg-by-leg dispatch engine.
- FX rates and pre-owned market listings remain illustrative game systems, not live market data.
- No physical iPhone test was performed. Validate with an exported save backup before replacing your live GitHub Pages files.

INSTALLATION
1. Export your current save from More before updating.
2. Extract this ZIP.
3. Upload all files inside airline_empire to the GitHub Pages repository root, replacing the previous files.
4. Commit, close the old Safari tab, and reopen the site. If needed, clear the site cache.
