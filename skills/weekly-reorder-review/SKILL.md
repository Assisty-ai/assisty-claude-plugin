---
name: weekly-reorder-review
description: Runs the weekly reorder review for a Shopify store connected to Assisty - what to order, from which supplier and by when - and can end in a draft purchase order that is previewed first and saved only after the merchant confirms. Use when the merchant asks what to reorder or buy this week, which products need restocking, what to order from a supplier, or asks to draft or create a purchase order (for example with this week's suggested quantities).
---

# Weekly reorder review

Answer three questions from Assisty's reorder suggestions: **what** to order,
**from which supplier**, and **by when**. Then offer one draft purchase order
per supplier. Nothing is ordered: a draft stays in Assisty until the merchant
sends it themselves.

In every answer, state the units, the time window, the currency and how
current the data is (`meta.as_of`). Call only the Assisty tools in your tool list and never
guess another tool name: when a write tool is not listed, the connection is
read-only. When no Assisty tool is listed or the connection is refused
(`store_not_allowed`), say Assisty is not available for this store and that
the store owner can allow AI assistants on the Connected assistants page in
Assisty, then reconnect. Read [references/assisty-results.md](references/assisty-results.md) before the
first call: it says how to read every status, `meta` and paging, and what to do
on a read-only connection. The draft steps are in
[references/draft-purchase-order.md](references/draft-purchase-order.md).

## Defaults

- Scope: every supplier and every location, unless the merchant names one.
- Horizon: what is due this week, `"due_within_days": 7` (overdue lines
  included). When the merchant names another horizon, pass it ("next two
  weeks" is 14). Leave it out only when the merchant asks for everything
  Assisty suggests.
- Pages: the first page. Rows come most urgent first (earliest reorder date,
  then `priority`), and `meta.urgency` and `meta.by_supplier` count every
  suggestion, so one page answers what and from whom. Read more pages (at
  most 4 in all) only when the merchant asks for the full list, and say how
  many were not read.
- Order: suppliers by their most urgent line (earliest `reorder_date`), and
  within a supplier, lines by `reorder_date`, then by `priority` (higher is
  more urgent).
- Quantities: Assisty's `suggested_quantity`, unchanged. Mention case packs
  and minimums; never round silently.

## Steps

1. **Narrow the scope if the merchant named one.**
   - A supplier name: `assisty:search_suppliers {"query": "<supplier name>"}`.
     Use its `supplier_id`. Several matches: ask which one.
   - A location name: `assisty:list_locations {}`. Use its `location_id`.

2. **Get the suggestions.**
   `assisty:get_reorder_suggestions {"supplier_id": "<supplier_id>", "location_id": "<location_id>", "due_within_days": 7}`
   Leave out what step 1 did not give. Set `due_within_days` to the horizon
   of the Defaults, and leave it out only for everything Assisty suggests.
   Only when the merchant asks for the
   full list, and while `meta.next_cursor` is set and fewer than 4 pages were
   read, call the same with `"cursor": "<next_cursor>"` added.
   `status: "empty"` means there is nothing to reorder for this scope: say so
   and stop.

3. **Group by supplier.** Use `supplier_id` and `supplier` of each row. Rows
   with `supplier_id: null` go into a group "No supplier linked": they cannot
   be put on a purchase order until a supplier is linked in Assisty.
   `meta.by_supplier` gives the totals (variants, units, lines to order now,
   earliest reorder date) of the 15 most urgent suppliers over all
   suggestions, also those beyond the page: use it for the supplier list and
   the counts. `meta.suppliers` counts every supplier. When it is larger than
   the list, say how many suppliers are not listed; to show one of them, find
   it with `assisty:search_suppliers` and call again with its `supplier_id`.
   For a listed supplier whose lines are not on the page, call again with its
   `supplier_id`. The "No supplier linked" group (`supplier_id: null`) has no
   id to ask for: never send `null`. Give its count from `meta.by_supplier`;
   its lines beyond the page come only by following `meta.next_cursor`, when
   the merchant asks for them.

4. **Work out "by when" per line.**
   - `reorder_date` is the date to order by. When it is today or earlier, or
     `days_to_reorder` is 0 or less, the line is **order now**.
   - `days_of_stock` against `lead_time_days`: when the stock left lasts fewer
     days than the lead time, an order placed today arrives after the stock
     runs out. Flag the line **late already**.
   - Expected arrival if ordered today: today plus `lead_time_days`. Leave it
     out when the lead time is null.

5. **Check supplier terms and existing drafts** for the suppliers you will
   show (at most the 5 most urgent, unless the merchant asks for more):
   - `assisty:get_supplier {"supplier_id": "<supplier_id>"}` for
     `lead_time_days`, `min_order_quantity`, `currency` (the currency a
     purchase order for this supplier is in) and `payment_terms`.
   - `assisty:search_purchase_orders {"supplier_id": "<supplier_id>", "status": "draft"}`
     for drafts that already exist. When there are some, read the newest one
     with `assisty:get_purchase_order {"po_id": "<po_id>"}` and say whether it
     already holds these variants, so nothing is ordered twice. Offer to add
     the missing lines to it instead of starting a new draft.

6. **Answer** in the shape below, then ask whether to draft a purchase order
   and for which supplier.

7. **Draft on request only.** Follow
   [references/draft-purchase-order.md](references/draft-purchase-order.md):
   preview, show, wait for a clear yes, then save.

## What the numbers mean

- `suggested_quantity`, `available`, `incoming`, `reorder_point`: units.
  `incoming` is stock already on its way, as Assisty counts it.
- `days_of_stock`, `days_to_reorder`, `lead_time_days`: days.
  `average_daily_units_sold` and `daily_forecast_units`: units per day.
- `priority`: a score from 0 to 100, higher is more urgent.
- `unit_cost` and `selling_price` are the store's own Shopify cost and price
  in the store currency (`meta.currency`). `unit_cost` is **not** the
  supplier's price: the draft preview shows the supplier's price, in the
  supplier's currency.
- `min_order_quantity` is the supplier's minimum for the whole order, in
  units. `case_quantity` is units per case; when a suggestion is not a whole
  number of cases, say so and ask whether to round up.

## Output shape

Start with one line of context, then one table per supplier, most urgent
first:

```
Reorder review, data as of <meta.as_of as date and time UTC> (replenishment
settings saved <meta.settings_as_of>). Scope: <all suppliers | supplier>,
<all locations | location>. Quantities in units; costs in <meta.currency or
"no currency set">. <N> variants to reorder<, M not shown>.

### <Supplier> - order by <earliest reorder_date> <"(order now)" if due>
Lead time <lead_time_days> days, so ordered today it arrives about <date>.
Minimum order <min_order_quantity> units. Purchase orders in <currency>.
Payment terms: <payment_terms or "not set">. <Existing draft PO-1234, if any>

| Product / variant | SKU | Order (units) | Available | Incoming | Days of stock | Order by | Unit cost |
|---|---|---|---|---|---|---|---|
| ... | ... | 24 | 3 | 0 | 2.5 | 2026-12-10 (now) | 4.20 USD |

Total: <sum of suggested_quantity> units, about <sum of quantity x unit_cost>
<store currency> at the store's own cost (the supplier's prices may differ).
```

Then:

- "No supplier linked": product, SKU and suggested units, and a sentence that
  a supplier must be linked in Assisty before these can go on a purchase
  order.
- Lines flagged **late already**, in one sentence each, with the stockout
  date that `days_of_stock` implies.
- The question: "Shall I draft a purchase order for <supplier>?" Ask it only
  when the draft tools are available (see the read-only section of
  [references/assisty-results.md](references/assisty-results.md)). On a
  read-only connection, say it is read-only and that the tables are the order
  list to enter in Assisty.

Keep it short: no more than the 5 most urgent suppliers in full, then one line
per further supplier (name, lines, units, order-by date).
