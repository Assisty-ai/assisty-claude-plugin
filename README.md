# Assisty for Claude

Run the weekly inventory and purchasing jobs of a Shopify store from a
conversation with Claude. The plugin bundles the Assisty connector with four
skills that tell Claude which Assisty tools to call, in what order, and how
to present the answer:

| Skill | What it does |
|---|---|
| `weekly-reorder-review` | What to order, from which supplier and by when, from Assisty's reorder suggestions. Can end in a draft purchase order, previewed first and saved only after you confirm. |
| `stockout-risk-check` | What runs out before the next delivery can arrive, and what to do about each item: order now, or move stock from another location with a draft transfer. |
| `purchase-order-follow-up` | Purchase orders whose delivery is overdue and orders created by PO automation that wait for approval, with what is still to receive and a reminder text for the supplier. |
| `sales-margin-report` | Sales, orders, discounts, returns, gross profit and margin for a period, with the share of sales that has a recorded cost stated every time a margin is quoted. |

You need Assisty installed on your Shopify store, with AI assistants turned
on for the store in Assisty (**Settings > Connected assistants**), and a
Shopify login that can open Assisty in the store's Shopify admin.
Forecasting, reorder, stock and sales tools depend on your Assisty plan; when
a tool is not in your plan, Claude says so and carries on with the rest.

## Install

### Claude on the web and in the desktop app

1. Open **Customize > Plugins** and find **Assisty** in the directory. Until
   the listing is live, select **Add > Add marketplace** and enter this
   repository's address, then install **Assisty** from it.
2. On the plugin's page, under **Connectors**, add or connect the Assisty
   connector. Shopify opens: sign in if it asks you to, and pick your store
   under **Your stores**. Assisty's page then opens inside the Shopify admin.
   Choose what Claude may do (read your store's data, and optionally prepare
   drafts) and click **Allow**. You return to Claude.
3. Start a conversation and ask one of the questions below.

On Team and Enterprise plans an Owner adds the connector for the
organization first; each member then connects and approves in the Shopify
admin with their own Shopify login.

### Claude Code

```sh
claude plugin marketplace add assisty-ai/assisty-claude-plugin
claude plugin install assisty@assisty
```

Start a session, run `/mcp`, select `assisty` and authenticate: your browser
opens Shopify, where you pick the store and click **Allow** as above. The
skills are available as `/assisty:weekly-reorder-review`,
`/assisty:stockout-risk-check`, `/assisty:purchase-order-follow-up` and
`/assisty:sales-margin-report`, and Claude also picks them up from plain
questions.

## Example prompts

**Weekly reorder review**

- "What do I need to reorder this week?"
- "What should I order from Acme Textiles, and by when?"
- "Draft a purchase order for everything that has to be ordered from Acme
  Textiles this week, delivered to the main warehouse."

**Stockout-risk check**

- "What's going to run out in the next two weeks?"
- "Which products will sell out before my next delivery arrives?"
- "Can I move stock from the warehouse to the downtown store to cover what's
  running low there?"

**Purchase order follow-up**

- "Which purchase orders are overdue?"
- "Which POs are waiting for my approval?"
- "Write a reminder to the supplier of my most overdue order."

**Sales and margin report**

- "How did sales go last month?"
- "What were my net sales and gross margin from 1 to 30 November?"
- "Compare this quarter's sales with last quarter's, by month."

## What the plugin reads and writes

The skills call the tools of the Assisty connector at `mcp.assisty.ai`, for
the one store you connected. They read:

- products and variants (title, SKU, barcode, selling price, vendor, product
  type, status) and your store's locations;
- stock levels, incoming units, unit costs and inventory value per variant
  and location;
- Assisty's reorder suggestions, stockout risk and demand forecasts;
- sales totals by product, variant, location, day or month: no customer,
  shopper or individual order data;
- purchase orders (supplier, dates, status, lines, amounts and notes),
  suppliers (name, lead time, minimum order quantity, currency, payment
  terms and contact e-mail) and transfers between locations.

They write only drafts in Assisty, and only after you confirm a preview: a
draft purchase order, a change to a purchase order that is still a draft, or
a pending transfer. Nothing is sent to a supplier and no stock changes in
Shopify. On a read-only connection the skills give you the list to enter in
Assisty yourself. Whether AI assistants may read your store, read and draft,
or nothing is set on the Connected assistants page in Assisty.

The data goes from Assisty to the Claude app you use, under your Claude
account's terms. The plugin itself contains only instructions and the
connector address: it runs no code, stores nothing and contacts no other
service.

## Privacy

Assisty's privacy policy: https://www.assisty.ai/privacy.html

## Licence

MIT: see `LICENSE`.

## Support

Ask Assisty support from your Assisty dashboard, write to
customer.services@assisty.ai, or see https://help.assisty.ai. To stop
Claude's access, disconnect it from the Connected assistants page in Assisty
or remove the connector in Claude.
