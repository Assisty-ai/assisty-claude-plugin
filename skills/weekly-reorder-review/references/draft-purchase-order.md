# Drafting a purchase order from the review

A draft purchase order is saved in Assisty only. Nothing is sent to the
supplier and no Shopify stock changes. The merchant reviews and sends it from
Assisty.

## Before the first call

1. **Is drafting possible on this connection?** When the connector lists no
   `assisty:create_draft_purchase_order` tool, the connection is read-only:
   say so and give the order list instead (see
   [assisty-results.md](assisty-results.md), "Read-only connections").
2. **Supplier.** One draft is for one supplier. Lines with no supplier cannot
   be drafted.
3. **Receiving location.** `location_id` is required. When the review was for
   one location, use it. Otherwise call `assisty:list_locations {}`: with one
   location, use it; with several, ask which location receives the order.
4. **Lines.** One line per variant: `variant_id` from the suggestion row and
   `quantity` = `suggested_quantity`, unless the merchant changed it. Leave
   `unit_price` out: the supplier's own price for that variant is then used,
   in the supplier's currency. At most 150 lines; each variant once. With more
   than 150 lines, make two drafts (for example split by product type) and
   say why.
5. **Expected date (optional).** Offer today plus the supplier's
   `lead_time_days`, written YYYY-MM-DD. Leave it out when the merchant does
   not want one.
6. **An existing draft for this supplier.** When the review found one, ask
   whether to add the lines to it. If yes, use
   `assisty:update_draft_purchase_order` (below) instead of creating a new one.

## Preview

```
assisty:create_draft_purchase_order {"supplier_id": "<supplier_id>", "location_id": "<location_id>", "items": [{"variant_id": "<variant_id>", "quantity": 24}], "expected_date": "<YYYY-MM-DD>", "notes": "<notes>"}
```

Leave `expected_date` and `notes` out when there are none.

The result is `status: "preview"`. Show:

- supplier, receiving location, expected date;
- a table: product, SKU, quantity (units), unit price, line total, in the
  purchase order's `currency`;
- subtotal, tax (with `tax_name`), total, and the currency;
- every entry of `warnings`, word for word (for example a total below the
  supplier's minimum order quantity);
- "Nothing is saved yet."

Then ask: "Save this as a draft purchase order in Assisty?"

## Refusals

- `invalid_input` with a line message (no price for a variant, a quantity
  that is not a whole number above 0, a variant listed twice): fix that line
  with the merchant, for example by asking for a `unit_price`, and preview
  again.
- `invalid_input` with `reason: "currency_not_set"`: the store has no
  currency in Assisty. Nothing can be drafted until it is set.
- `invalid_input` with `reason: "read_only_store"`: read-only connection.
- `not_found`: the supplier, location or a variant is not in this store. Look
  it up again; never guess an id.

## Save

Only after a clear yes, call the same tool with exactly the same arguments
plus the preview id:

```
assisty:create_draft_purchase_order {"supplier_id": "<supplier_id>", "location_id": "<location_id>", "items": [{"variant_id": "<variant_id>", "quantity": 24}], "expected_date": "<YYYY-MM-DD>", "notes": "<notes>", "preview_id": "<preview_id>"}
```

`status: "created"`: give the `po_number`, say it is a draft in Assisty and
that nothing was sent to the supplier, and give the `url`.

When the merchant changes anything after the preview, preview again with the
new arguments; do not send `preview_id` with changed arguments.
`preview_expired_or_mismatched` or `preview_outdated`: preview again and show
the new preview before saving.

## Adding to an existing draft

```
assisty:update_draft_purchase_order {"po_id": "<po_id>", "changes": {"add_items": [{"variant_id": "<variant_id>", "quantity": 24}], "update_items": [{"variant_id": "<variant_id>", "quantity": 30}]}}
```

`add_items` are variants not yet on the draft; `update_items` change the
quantity of variants already on it. Get the draft's lines first with
`assisty:get_purchase_order {"po_id": "<po_id>"}` to know which is which. The
preview shows each line's `previous_quantity` and new `quantity`: show both.
Save with the same arguments plus `"preview_id": "<preview_id>"` after a clear
yes. Only a purchase order whose status is `draft` can be changed here.
