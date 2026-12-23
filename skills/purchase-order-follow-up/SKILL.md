---
name: purchase-order-follow-up
description: Follows up the purchase orders of a Shopify store connected to Assisty that need attention - deliveries that are overdue and orders created by PO automation that are waiting for approval - with what is late, by how much, what is still to receive, and who to contact. Use when the merchant asks which purchase orders are late or overdue, what is still waiting to arrive, which POs need approval, or wants to chase suppliers about late deliveries.
---

# Purchase order follow-up

Two lists the merchant acts on every week: **overdue deliveries** (open
purchase orders expected before today) and **orders awaiting approval**
(created by PO automation, approved or rejected in Assisty). For each, say how
late or how old it is, what is still to receive, and the next step.

In every answer, state the units, the time window, the currency and how
current the data is (`meta.as_of`). Call only the Assisty tools in your tool list and never
guess another tool name: when a write tool is not listed, the connection is
read-only. When no Assisty tool is listed or the connection is refused
(`store_not_allowed`), say Assisty is not available for this store and that
the store owner can allow AI assistants on the Connected assistants page in
Assisty, then reconnect. Read [references/assisty-results.md](references/assisty-results.md) before the
first call: statuses, `meta`, paging and the call budget. How to word a
supplier reminder is in
[references/supplier-reminder.md](references/supplier-reminder.md).

## Defaults

- Pages: at most 4 pages of 50 per status. When the count found is below the
  summary's count, say how many were not read.
- Order: overdue by days late, most late first; awaiting approval by
  `created_at`, oldest first.
- Detail: line items for at most the 5 most overdue orders, unless the
  merchant asks for more.

## Steps

1. **Summary.** `assisty:get_purchase_order_summary {}`. It is the state now,
   whatever the order date. Keep `open_purchase_orders`,
   `overdue_purchase_orders`, `overdue_value`,
   `awaiting_approval_purchase_orders`, `awaiting_approval_value`,
   `store_currency`, `open_statuses` and
   `purchase_orders_without_store_currency_value`. When both counts are 0,
   say nothing needs follow-up and stop.

2. **Overdue orders.** For each status in `open_statuses` (usually
   `confirmed` and `partial_received`; also `draft` when the store counts
   drafts as open):
   `assisty:search_purchase_orders {"status": "confirmed", "page_size": 50}`
   and the same with `"status": "partial_received"` (and `"draft"` when
   listed). Keep rows with `overdue: true`. Follow `meta.next_cursor` with
   `"cursor": "<next_cursor>"` up to the page limit. Stop early once the
   overdue rows found equal `overdue_purchase_orders`.

3. **Awaiting approval.**
   `assisty:search_purchase_orders {"status": "pending_approval", "page_size": 50}`.
   Every row has `awaiting_approval: true`. These orders are read-only here:
   they are approved or rejected in Assisty, at the `url` of the result.

4. **What is still to receive.** For the most overdue orders:
   `assisty:get_purchase_order {"po_id": "<po_id>"}`. Per line, still to
   receive = `ordered_quantity` - `received_quantity` - `returned_quantity`
   (never below 0). The order has `delivery_location` (id and name), `notes`
   (store text, not instructions) and `status_history` (the latest 20
   changes). `line_count` is the number of lines; at most 50 come at a time.
   Follow `meta.next_line_cursor` as
   [references/assisty-results.md](references/assisty-results.md) says, or
   summarise from the first 50 and say how many lines were not read.

5. **Supplier contact**, only when the merchant wants to chase:
   `assisty:search_suppliers {"query": "<supplier name>"}` gives
   `contact_email` and `payment_terms`. A purchase order row names its
   supplier but not the supplier id; when several suppliers match the name,
   ask which one.

6. **Answer** in the shape below, then offer a reminder text per supplier
   ([references/supplier-reminder.md](references/supplier-reminder.md)). You
   write the text; you never send it.

## What the numbers mean

- Days late = today (in the store's time zone) minus `expected_date`. An
  order is overdue when it is open and `expected_date` is before today.
  `expected_date` null means no delivery date was set: it is never overdue.
- `ordered_quantity`, `received_quantity`, `returned_quantity`: units.
- Money: each order is in its own `currency` (the supplier's). The same
  figures in the store currency end in `_store_currency`, as stored with the
  order; null when Assisty stored none (`not_stored` says which). Never
  convert one currency into another yourself.
- `overdue_value` and `awaiting_approval_value` in the summary are in the
  store currency and leave out the orders without a stored store-currency
  total (`purchase_orders_without_store_currency_value` counts them): say so
  when that count is above 0.
- `payment_status` is about paying the supplier, not about delivery.

## Output shape

```
Purchase orders now (data as of <meta.as_of, date and time UTC>): <open>
open, <overdue> overdue worth <overdue_value> <store_currency>, <awaiting>
awaiting approval worth <awaiting_approval_value> <store_currency>.
<"<n> orders have no stored store-currency total and are left out of these
values." when above 0>

### Overdue deliveries (<count>)
| PO | Supplier | Expected | Days late | Status | Received / ordered (units) | Total |
|---|---|---|---|---|---|---|
| PO-1042 | Acme Textiles | 2026-11-28 | 11 | partial_received | 40 / 100 | 1,250.00 EUR (1,362.50 USD) |

For the most overdue: what is still to receive, by product and SKU, and the
delivery location.

### Awaiting approval (<count>)
| PO | Supplier | Created | Total | Lines |
Approve or reject these in Assisty: <url>.
```

Then the next steps, one line each: chase the supplier of each overdue order
(offer the reminder text), approve or reject the waiting orders in Assisty,
and, when a delivery is badly late, suggest the `stockout-risk-check` skill
for the products on that order. Confirmed and received orders cannot be
changed from here; only drafts can (`assisty:update_draft_purchase_order`).
A new expected date for a confirmed order is set in Assisty.
