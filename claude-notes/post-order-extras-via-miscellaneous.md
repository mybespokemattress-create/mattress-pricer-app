---
name: post-order-extras-via-miscellaneous
description: "Extras agreed after an order is placed go in the Miscellaneous extra line, not as an override of the Calculated price."
metadata:
  node_type: memory
  type: feedback
  originSessionId: e5691b43-fc58-4576-89b2-090ef32ef989
  modified: 2026-09-30T20:44:56.244Z
---

When an invoice is higher than the calculated price because work was agreed after the
order was placed (e.g. #CARA2394: £235 calculated per the published spec, £634.50
invoiced), Angelo records the difference as a **Miscellaneous** extra with a description
and amount — confirmed as working well on 30 Sep 2026. Do not suggest overriding the
Calculated figure as the first option.

**Why:** Calculated vs Invoiced drives the reconciliation — the per-invoice "all match" /
mismatch flag and the winner chip. Silently overriding Calculated makes those agree while
losing the reason, whereas a Miscellaneous line keeps the explanation in the saved
breakdown, the price-query email, the print-out and the CSV export.

**How to apply:** For a price gap caused by agreed extra work, point at the Miscellaneous
row in section 4 (Finishing & extras). Reserve Edit prices on a saved order for correcting
genuine mistakes — a mistyped invoiced price, or a calculated price saved before a pricing
fix. A whole job quoted up front is different again: that belongs in the order app's Quoted
price, which the calculator treats as the reference instead of the grid.
