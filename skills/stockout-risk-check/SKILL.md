---
name: stockout-risk-check
description: Checks which products of a Shopify store connected to Assisty will run out before the next delivery can arrive, and says what to do about each - order now from the supplier, or move stock from another location with a draft transfer that is previewed first and saved only after the merchant confirms. Use when the merchant asks what is about to run out, what is low on stock, what will sell out before the next delivery, or whether to transfer stock between locations.
---

# Stockout-risk check

Find the variants that run out before new stock can arrive, and give one
action for each: **order now**, **transfer** from another location, or
**watch**. Transfers and orders are only drafted in Assisty, after the merchant
confirms.

In every answer, state the units, the time window, the currency and how
current the data is (`meta.as_of`). Call only the Assisty tools in your tool list and never
guess another tool name: when a write tool is not listed, the connection is
read-only. When no Assisty tool is listed or the connection is refused
(`store_not_allowed`), say Assisty is not available for this store and that
the store owner can allow AI assistants on the Connected assistants page in
Assisty, then reconnect. Read [references/assisty-results.md](references/assisty-results.md) before the
first call: statuses, `meta`, paging, the call budget and read-only
connections. The transfer steps are in
[references/transfers.md](references/transfers.md).

## Defaults

- Horizon: `within_days` 30, or what the merchant asks ("next two weeks" is
  14). The horizon is days of stock left, not a date range.
- Scope: all locations together. When the store has 2 to 5 locations and the
  merchant asks about locations or transfers, check each location separately
  (one call per location).
- Pages: the first page per call (the 50 most at risk: fewest days of stock
  first). `meta.already_out_of_stock` and `meta.risk_counts` count every
  match, so say how many there are without reading more. A second page only
  when the merchant asks for more.

## Steps

1. **Locations.** `assisty:list_locations {}`. With one location, transfers
   are not possible: skip steps 4 and 5.

2. **Risk list.**
   `assisty:get_stockout_risk {"within_days": 30}`
   For one location: `assisty:get_stockout_risk {"location_id": "<location_id>", "within_days": 30}`.
   Follow `meta.next_cursor` with `"cursor": "<next_cursor>"` and the same
   arguments only as the page limit allows. `meta.already_out_of_stock` counts
   the variants that are out already; `meta.risk_counts` how many run out
   within 7, 14 and 30 days and before an order placed today could arrive.

3. **Classify each row** (first match wins):
   - **Out of stock**: `already_out_of_stock` is true.
   - **Late already**: `days_of_stock` is less than `lead_time_days`. An order
     placed today arrives after the stock runs out, unless `incoming` covers
     the gap.
   - **Order now**: `days_to_reorder` is 0 or less.
   - **Watch**: everything else; the order date is `days_to_reorder` days away.
   A null `lead_time_days` means the supplier has no lead time in Assisty: say
   "lead time not set" and classify on `days_to_reorder` alone.

4. **When is the next delivery?** For out-of-stock and late-already rows with
   `incoming` above 0 (at most 10 rows), find the open purchase order:
   `assisty:search_purchase_orders {"query": "<sku>", "status": "confirmed"}`
   and, when none is found, `assisty:search_purchase_orders {"query": "<sku>", "status": "partial_received"}`.
   Take the earliest `expected_date`. When it is after the row's
   `estimated_stockout_date`, the gap in days is the time the shelf stays
   empty. Rows with `overdue: true` are late deliveries: mention them.

5. **Can another location cover it?** For the out-of-stock and late-already
   variants (at most 50 ids):
   `assisty:get_stock_levels {"variant_ids": ["<variant_id>"]}`
   Rows are per variant and location. A location is a source only when it has
   `available` units of that variant and that variant is not at risk there.
   To know that, run step 2 for each candidate source location once (at most
   5 locations):
   `assisty:get_stockout_risk {"location_id": "<source location_id>", "within_days": 30}`.
   A variant missing from that page is not at risk there only when the page
   is the whole list (`meta.next_cursor` is null). Otherwise follow
   `meta.next_cursor` until the variant appears or no cursor is left (later
   pages of one list are quick); until then, do not offer that location as a
   source.
   Check pending transfers first, as
   [references/transfers.md](references/transfers.md) says, so the same stock
   is not moved twice.

6. **Answer** in the shape below. Then offer the next step: a draft transfer
   for the transfer rows, and the `weekly-reorder-review` skill (or
   `assisty:get_reorder_suggestions {"supplier_id": "<supplier_id>"}`) for the
   order-now rows, which gives the suggested quantities for a draft purchase
   order.

## What the numbers mean

- `available`, `incoming`: units. `days_of_stock`, `lead_time_days`,
  `days_to_reorder`: days. `average_daily_units_sold`: units per day.
- `estimated_stockout_date` is today plus the whole days of stock left. It is
  an estimate (`estimated: true`); say so once.
- Units a transfer should cover: `average_daily_units_sold` x the days until
  the next delivery (or the lead time when there is none), minus `available`.
  Round up to whole units. This is a guide for the merchant, not a figure
  from Assisty: say so.

## Output shape

```
Stockout risk: <N> variants run out within <within_days> days (<M> already
out of stock). Data as of <meta.as_of, date and time UTC>. Quantities in
units, rates in units per day. Stockout dates are estimates. <Scope: all
locations | location>. <K> rows not read, when paging stopped early.

### Out of stock (<count>)
| Product / variant | SKU | Location | Incoming | Next delivery | Supplier | Action |

### Runs out before a new order can arrive (<count>)
| Product / variant | SKU | Days of stock | Lead time | Stockout ~ | Next delivery | Action |

### Order now (<count>)
| Product / variant | SKU | Days of stock | Order by (days) | Supplier |

### Watch (<count>)
One line: the number of variants and the earliest order-by date.
```

"Action" is one of: "Transfer <units> from <location> (has <available>)",
"Order now from <supplier>", "Delivery <PO number> overdue since <date>:
chase the supplier", or "No supplier linked: link one in Assisty".

End with at most two questions: "Shall I draft the transfer from <location>?"
(only when the draft tools are available) and "Shall I run the reorder review
for <supplier>?". On a read-only connection, say it is read-only and present
the transfers as a list to enter in Assisty.
