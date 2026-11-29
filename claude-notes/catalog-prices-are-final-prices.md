---
name: catalog-prices-are-final-prices
description: "catalog.js grids hold each sheet's FINAL PRICE (foam + cover + layers + upgrades), not the foam-only table — a flat offset vs the foam list is correct, not a bug."
metadata:
  node_type: memory
  type: project
  originSessionId: e5691b43-fc58-4576-89b2-090ef32ef989
  modified: 2026-10-23T11:40:25.934Z
---

The Southern Production Schedule sheets (one CSV per foam family, e.g. "Southern Production
Schedule - Reflex.csv") price a mattress in stages: foam-only base → + fabric cover supplement
→ + extra layers → + foam upgrades (qty × each) → + supplier surcharge %. The grids in
[catalog.js](catalog.js) hold the **FINAL PRICE** block at the bottom of each section.

So the app's prices sit a flat amount above the foam-only table people usually photograph.
Verified 12 Oct 2026 against the Reflex sheet, all 84 cells exact:
- Essential 30/130 White = base + £5 (cover £5)
- Essential 33/175 Blue = base + £15 (cover £5 + 1 upgrade × £10)
- Novo / RF39/120 Peach = base + £35 (cover £5 + layers £10 + 2 upgrades × £10)

**Why:** a uniform offset across every cell looks like a systematic pricing bug and invites a
"fix" that would silently reprice every order and break what past invoices reconcile against.

Only Essential and Novo have been checked against a sheet. Body, Cool, Grand, BodyT, CoolT (Southern)
and Comfi, Imperial (Mattressshire) were typed in when the tool was built and remain unverified.
Angelo was expecting a big supplier price update as of 23 Oct 2026 and chose to leave both the check
and any corrections until it arrives — don't chase him for the other sheets before then. When it lands,
the plan is to verify and re-price together, and to build a CSV importer that rewrites every grid from
each sheet's FINAL PRICE block instead of hand-editing hundreds of cells.

**How to apply:** before treating a mismatch as an error, check which block of the sheet the
figure came from. The sheet's levers (foam increase %, cover supplement, layers, upgrade qty/price,
supplier surcharge) don't reach the app — when one changes, the FINAL block moves and catalog.js
must be updated by hand. Note the Reflex sheet heads the white foam "30/125" while the app and the
Peach section say "30/130"; unresolved as of 12 Oct 2026. Unrelated to the invoice-level foam
surcharge in [[southern-foam-surcharge-schedule]].
