# Restoration notes (2026)

Sources recovered:
- iMine-en.apk - the original 2010 PhoneGap 0.9.2 build (package com.phonegap.imine,
  versionName 1.0), complete with an internal pre-release development snapshot
  (assets/www.zip).
- A SPIP CMS cache export from i-mine.org, dated 2018-06-14, containing the
  project's About page, credits and license statement.

What was rebuilt:
- The PHP/MySQL backend (accounts, paydays, death rolls) is gone; it is now
  simulated locally and persisted in the browser via localStorage, keyed by
  miner name - the original's login, minus the server.
- Shake-to-dig kept (devicemotion), tap-to-dig added.
- Mineral prices panel: tin / tantalum / tungsten reference values, live gold
  (gold-api.com), and the "smartphone = N hours of mining" line.
- Shovel upgrade ($1, 5g/dig) with miner artwork from the Johannesburg
  presentation version of the project.
- Value-mined tally and the exploitation rate (savings / value mined).

Known deviations from 1.0: the server-driven wage/risk economy is rebalanced
client-side; country flags and the global miners map are not included.


## Original economy recovered (2026-12-10)

The complete original server was recovered from the site's source and is now
ported into the client, replacing the first-pass simulated economy:

- static/imine_exec/diging.php  - per-sync stats, attrition, global price, death roll
- static/imine_exec/pay.php     - salary + theft (flat random $0.00-1.00 by fate(cot))
- static/imine_exec/user.php    - name-only lifecycle; dead names locked forever
- static/imine_inc/imine_functions.php - cod_cot table, iphone_price, fate, attrition

The shipped server contained three bugs that pinned risk at 40% for everyone
(limit_range collapsing mid-range values to the floor, calc_attr1 referencing
an undefined variable, and an operator-precedence error in diging.php). This
build implements the documented intent; the original broken code is preserved
in the site archive for the historical record.

"Global" averages are now simulated by a persistent ghost-miner pool stored
locally, preserving the original design where your risk comes from a
collective you cannot control. config.php (containing production database
credentials) is deliberately excluded from this repository.
