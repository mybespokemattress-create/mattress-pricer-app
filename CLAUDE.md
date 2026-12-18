# mattress-pricer-app

The mattress price calculator and invoiced-orders log. Prices a build from the
supplier catalogue, saves the order, and reconciles the **calculated** price
against what the supplier actually **invoiced**.

**Repo:** private, `mybespokemattress-create/mattress-pricer-app`
**Local folder:** `Mattress Invoice Calculator` (the names differ — same thing)
**Runs on:** Railway, project **ideal-strength**
**Live URL (Southern):** https://mattress-pricer-app-production.up.railway.app/ — the
`mattress-pricer-production…` address in DEPLOY.md is dead ("Application not found").

Node + Express + Postgres. `server.js` is the server and API (`/api/orders`),
`public/index.html` is the calculator itself, `catalog.js` holds the price data.

## One deployment per supplier — on purpose

`server.js` injects **one** supplier's catalogue into the page, chosen by the
`SUPPLIER` environment variable. Each deployment and URL therefore only ever
sends its own supplier's prices to the browser — **separation with no login**.

```
SUPPLIER = southern | mattressshire | combined
```

`combined` is internal only and shows both behind a supplier picker. That is
why there are two Railway services (`mattress-pricer-app` and
`pricer-mattressshire`) rather than one app with a login.

## THE RULE: catalogue prices are FINAL prices

> **A flat offset above the foam-only sheet is correct. It is not a bug, and
> "fixing" it would silently reprice every order.**

The Southern Production Schedule sheets (one CSV per foam family, e.g.
*Southern Production Schedule - Reflex.csv*) price a mattress in stages:

```
foam-only base
  + fabric cover supplement
  + extra layers
  + foam upgrades (qty x each)
  + supplier surcharge %
  = FINAL PRICE
```

The grids in `catalog.js` hold the **FINAL PRICE block from the bottom of each
section**. So the app's prices sit a flat amount above the foam-only table that
people usually photograph.

Verified 12 Oct 2026 against the Reflex sheet, **all 84 cells exact**:

| Build | Offset | Made up of |
|---|---|---|
| Essential 30/130 White | base + £5 | cover £5 |
| Essential 33/175 Blue | base + £15 | cover £5 + 1 upgrade x £10 |
| Novo / RF39/120 Peach | base + £35 | cover £5 + layers £10 + 2 upgrades x £10 |

A uniform offset across every cell **looks** like a systematic pricing bug and
invites a correction that would break what past invoices reconcile against.

**Before treating a mismatch as an error, check which block of the sheet the
figure came from.**

### What is and isn't verified

Only **Essential** and **Novo** have been checked against a sheet. **Body,
Cool, Grand, BodyT, CoolT** (Southern) and **Comfi, Imperial**
(Mattressshire) were typed in when the tool was built and remain
**unverified**.

Angelo was expecting a large supplier price update and chose to leave both the
check and any corrections until it arrives. **Don't chase him for the other
sheets.** When it lands, the plan is to verify and re-price together, and to
build a **CSV importer that rewrites every grid from each sheet's FINAL PRICE
block** rather than hand-editing hundreds of cells.

The sheet's levers — foam increase %, cover supplement, layers, upgrade
quantity and price, supplier surcharge — **do not reach the app**. When one
changes, the FINAL block moves and `catalog.js` must be updated by hand.

**Unresolved:** the Reflex sheet heads the white foam **30/125** while the app
and the Peach section say **30/130**.

## New ranges coming (names only — announced 18 Dec 2026)

Specs (depths, firmness, factory codes, prices) are **not decided**. Don't add anything to `catalog.js`
until Angelo sends them.

| Range | Supplier | Name the calculator must use (= order app SKU code) | Topper, if any |
|---|---|---|---|
| Wayfarer | Southern | `Wayfarer` (already live in the order app) | `WayfarerT` |
| Signature | Southern | `Signature` | `SignatureT` |
| Sovereign 4000 (pocket spring) | Mattressshire | `Sovereign` — renamed from "Imperial Sovereign" | `SovereignT` |

When specs arrive: add a SKU per range to `SOUTHERN_SKUS` / `MATTRESSSHIRE_SKUS` with `name` exactly as
above (the order app's foam name is matched to it whole, case-insensitive), its builds, depths and
four-size price grid (FINAL PRICE block), and a `codeMatch` per build taken from the new factory codes.
Until then an order for one of these simply doesn't auto-fill the recipe.

## Who can do what (Southern)

Southern is gated by an owner code. Supplier and owner use the **same URL**; the page starts locked and
the owner code unlocks the reconciliation features.

- **Locked (supplier):** can save orders, see invoiced prices, and **delete a whole invoice**
  (`POST /api/invoices/delete`, added 6 Dec 2026 at Angelo's request so whoever double-enters can clear it).
  Cannot see calculated prices, differences, breakdowns or the "Already costed" box; cannot delete single orders.
- **Every saved order records `saved_by`** (`owner` / `supplier`), set by the server from the owner code
  — never from the request body. Orders saved before 6 Dec 2026 have it blank.
- "Already costed <date>" is the date the order was **saved into the calculator**, not the invoice date.

Duplicated lines on an invoice almost always mean the same order was saved twice: pressing Save again
creates a new row rather than updating. To change a saved order, use **Open this costing → load it into
the calculator**, which updates the existing row.

## When an invoice is higher than the calculated price

If the gap is because work was **agreed after the order was placed** — e.g.
`#CARA2394`, £235 calculated per the published spec, £634.50 invoiced — record
the difference as a **Miscellaneous** extra in section 4 (Finishing & extras),
with a description and amount. Confirmed working well on 30 Sep 2026.

**Do not suggest overriding the Calculated figure as the first option.**

Calculated vs Invoiced drives the reconciliation — the per-invoice "all match"
or mismatch flag, and the winner chip. Overriding Calculated makes those agree
**while losing the reason**. A Miscellaneous line keeps the explanation in the
saved breakdown, the price-query e-mail, the print-out and the CSV export.

Three different situations, three different homes:

| Situation | Where it goes |
|---|---|
| Work agreed after the order | **Miscellaneous** extra |
| A genuine mistake — mistyped invoiced price, or a calculated price saved before a pricing fix | **Edit prices** on the saved order |
| A whole job quoted up front | the order app's **Quoted price**, which this calculator treats as the reference instead of the grid |

## Related

The order processing app (`shopify-mattress`) reads this calculator's sizes
through `/api/pricing/lookup` as `widthA` / `lengthB`.

## Keeping this up to date

**Durable knowledge about this project goes in this file and gets committed** —
not into machine-local memory, which exists on one PC and never reaches a
Claude Code web session.

---

## Angelo is not a coder — keep the work on your side

He owns and runs the business this software serves. He is not going to read a
stack trace, run a terminal command, or edit config by hand. **Don't hand him
technical tasks.**

- **Verify a deploy by fetching the public URL** — `/api/health`, or the page
  itself. That confirms a change is live and needs no Railway access.
- **A web session has no Railway access, and should never ask for a Railway
  token.** That token can delete services, read every secret and change
  production; it does not belong in a throwaway cloud machine.
- **If something genuinely needs Railway** — a failed build's log, or an
  environment variable — give him one plain sentence of what to copy, e.g.
  *"Open the service in Railway, click Deployments, open the failed one, and
  paste me the red error text."* Then carry on from what he pastes.
- **If a job can't be finished from here, say so plainly** and say what the
  alternative is — usually "this one needs doing from the home PC."

Never leave him guessing what to do next. One instruction at a time, in plain
words, with no jargon.

## Claude's notes

Claude's notes about this project are in `claude-notes/` (start with `claude-notes/MEMORY.md`). They were copied from the PC on 2026-11-29 so cloud sessions have them. In a cloud session, read and edit them there, and commit changes with the rest of the work. They describe where keys live but must never contain key values.
