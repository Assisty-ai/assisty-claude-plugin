---
name: sales-margin-report
description: Builds a sales and margin report for a Shopify store connected to Assisty over a period - net sales, orders, units, discounts, returns, gross profit and margin, top products - and always states how much of the sales the cost figures cover whenever a margin is quoted. Use when the merchant asks how sales went last week, month or quarter, for revenue, best sellers, gross profit or margin, or to compare one period with another.
---

# Sales and margin report

One period, as the Assisty dashboard's Sales Overview reports it: the totals,
the margin **with its cost coverage**, and the products behind them.

In every answer, state the units, the time window, the currency and how
current the data is (`meta.as_of`). Call only the Assisty tools in your tool list and never
guess another tool name: when a write tool is not listed, the connection is
read-only. When no Assisty tool is listed or the connection is refused
(`store_not_allowed`), say Assisty is not available for this store and that
the store owner can allow AI assistants on the Connected assistants page in
Assisty, then reconnect. Read [references/assisty-results.md](references/assisty-results.md) before the
first call: statuses, `meta`, paging and the call budget. The field meanings
and how to quote a margin are in
[references/sales-fields.md](references/sales-fields.md); read it before
quoting any margin.

## Defaults

- Period: what the merchant names, as two dates `from` and `to` (YYYY-MM-DD,
  both included, in the store's time zone, at most 366 days apart). Without
  one: the last full calendar month. Say which period you used.
  "Last week" is the last full Monday-to-Sunday week; "this month" runs from
  the 1st to today.
- Comparison: only when asked, the period of the same length just before.
- Products: the top 10 by net sales, plus every product with a negative
  gross profit, plus the count of products with no recorded cost.
- Pages: at most 4 pages of products (200 rows).

## Steps

1. **Period totals.**
   `assisty:get_sales_summary {"from": "<from>", "to": "<to>", "group_by": "month"}`
   One row per calendar month in the period (a part month counts only its
   days in the period). Add the rows up for the period totals: see
   [references/sales-fields.md](references/sales-fields.md) for which fields
   add up and which are worked out again.

2. **Products.**
   `assisty:get_sales_summary {"from": "<from>", "to": "<to>", "group_by": "product"}`
   Rows come by net sales, highest first. Follow `meta.next_cursor` with
   `"cursor": "<next_cursor>"` and the same arguments, up to the page limit.
   When `meta.truncated` is true and there is no `next_cursor`, only the first
   50 products can be read: say so.

3. **Only when asked:**
   - by location: the same call with `"group_by": "location"`;
   - a daily trend: `"group_by": "day"` (paged with `cursor`);
   - by variant: `"group_by": "variant"`;
   - the comparison period: step 1 again with the earlier dates.

4. **Answer** in the shape below.

## The coverage rule

Gross profit and margin count only the sales that have a recorded cost.
`net_sales_with_cost` is that part of net sales and `cost_coverage_percent` is
its share. Every row has its own `cost_coverage_percent`: the period, each
month, each product.

**Every margin and every gross profit you write carries its own coverage
figure, in the same sentence or the same table row.** No exceptions:

- In a sentence, write the coverage as a percentage in one of these two
  forms: "Gross margin 41.2% on the 62.4% of net sales that have a recorded
  cost." or "Gross profit 3,210.00, cost coverage 62.4%."
- In a table that shows a margin or a gross profit, give the row its
  coverage: a **Cost coverage** column with that row's percentage, or the
  percentage in the same cell ("41.2% (cost coverage 62.4%)").
- Not enough: a coverage figure in another row or another sentence, a label
  such as "on costed sales", or "yes" / "no" in place of the percentage.
  Write the percentage, even when it is 100.0%.
- Summaries and trends count too. "The margin stayed around 73-75%" needs
  its coverage ("on 95-100% of net sales with a recorded cost"). Otherwise
  describe the trend without a margin figure ("the margin held steady month
  to month; see the table").
- `cost_coverage_percent` is null when net sales are 0 or less: there is no
  percentage. Write "cost coverage not available: net sales 0 or less" where
  the percentage would go.

Never call it the store's margin when coverage is below 100%. When coverage
is below 50% (less than half of the sales have a cost), add that the margin
says little about the whole store and that recording product costs in
Shopify or Assisty fixes it.

## Output shape

```
Sales <from> to <to> (<n> days), in <meta.currency or "no currency set">.
Data as of <meta.as_of, date and time UTC>.

| | <period> | <earlier period, if asked> |
|---|---|---|
| Net sales | 12,480.00 | ... |
| Gross sales | 14,020.00 | |
| Discounts | -1,140.00 | |
| Returns | -400.00 | |
| Orders | 312 | |
| Average order value | 46.10 | |
| Net units sold | 905 | |
| Gross profit | 3,210.00 (cost coverage 62.4%) | |
| Gross margin | 41.2% (cost coverage 62.4%) | |
| Sales with a recorded cost | 7,790.00 (62.4% of net sales) | |

Margin: <one sentence that follows the coverage rule, e.g. "Gross margin
41.2% on the 62.4% of net sales that have a recorded cost.">

### By month (only when the period spans more than one month)
| Month | Net sales | Orders | Gross profit | Gross margin | Cost coverage |
|---|---|---|---|---|---|
| 2026-09 | 4,100.00 | 98 | 1,050.00 | 42.0% | 61.0% |

### Top products by net sales
| Product | Net units | Net sales | Gross profit | Margin | Cost coverage |
|---|---|---|---|---|---|
| Linen shirt | 120 | 3,600.00 | 1,440.00 | 40.0% | 100.0% |
| Wool scarf | 40 | 1,200.00 | - | - | 0.0% (no cost recorded) |

<k> products have no recorded cost, worth <net sales> of net sales.
<Products with a negative gross profit, one line each, e.g. "Wool hat: gross
profit -12.00, margin -5.0%, cost coverage 100.0%.">
```

Before you send the answer, read every line and table row that has a margin
or a gross profit: each must show its own coverage percentage (or, when it is
null, "cost coverage not available: net sales 0 or less").

Notes to add when they apply, one line each:

- Discounts and returns are signed: a negative value lowers net sales.
  Period returns include order-level refund adjustments and can be positive.
- Product rows leave out shipping lines and refund adjustments
  (`meta.non_product_rows_excluded`), so they add up to less than the totals.
- A comparison: give the change as an amount and a percent; compare margins
  only when both periods have similar coverage, otherwise say the coverage
  differs. Each period's margin keeps its own coverage beside it.

Write money with the currency code once per table, two decimals, and percents
with one decimal.
