# Sales fields

`assisty:get_sales_summary` reports sales as the Assisty dashboard's Sales
Overview does. Money is in the store currency (`meta.currency`); `meta.unit`
names the unit of every field.

## Fields

| Field | Unit | Meaning | In rows by |
|---|---|---|---|
| `net_units_sold` | units | Units sold minus units returned | all |
| `gross_units_sold` | units | Units sold | all |
| `orders` | orders | Orders | all |
| `gross_sales` | money | Sales before discounts and returns | all |
| `discounts` | money | Signed: usually negative | all |
| `returns` | money | Signed: usually negative; by location, day or month it also holds order-level refund adjustments and can be positive | all |
| `net_sales` | money | `gross_sales` + `discounts` + `returns` | all |
| `tax` | money | Tax | all |
| `shipping` | money | Shipping charged | location, day, month |
| `total_sales_incl_tax` | money | `net_sales` + `tax` + `shipping` (the dashboard's Total Sales) | all |
| `cogs` | money | Cost of goods sold, for the sales with a recorded cost | all |
| `gross_profit` | money | `net_sales` - `cogs`, for the sales with a recorded cost | all |
| `gross_margin_percent` | percent | `gross_profit` / `net_sales_with_cost` x 100 | all |
| `net_sales_with_cost` | money | The part of `net_sales` that has a recorded cost (`cogs` + `gross_profit`) | all |
| `cost_coverage_percent` | percent | `net_sales_with_cost` / `net_sales` x 100; null when net sales are 0 or less | all |
| `average_order_value` | money | `total_sales_incl_tax` / `orders` | location, day, month |

Each row also has its label: `product` (with `product_id`), `variant` (with
`product_id` and `variant_id`), `location`, `day` (YYYY-MM-DD) or `month`
(YYYY-MM).

In product and variant rows, `cogs`, `gross_profit` and
`gross_margin_percent` are null for an item with no recorded cost: "no cost
recorded", not zero.

## Quoting gross profit and margin

`gross_profit` and `gross_margin_percent` cover only `net_sales_with_cost`,
the part of net sales with a recorded cost; `cost_coverage_percent` is that
part's share of net sales. Every row has all three, so every row's margin has
its own coverage: the period total, each month, each product, each variant.

Wherever a margin or a gross profit is written, its coverage percentage is
written with it, in the same sentence or the same table row:

- "Gross margin 74.4% on the 98.1% of net sales that have a recorded cost."
- "Gross profit 964.00, cost coverage 98.1%."
- a table row with a Cost coverage column: `| 2026-10 | 485.00 | 73.9% | 100.0% |`

When `cost_coverage_percent` is null (net sales 0 or less), there is no
percentage: write "cost coverage not available: net sales 0 or less" in its
place. A coverage figure in another row or sentence, a label such as "on
costed sales", or "yes" / "no" does not count. An item with no recorded cost has
coverage 0.0% and no margin: write "no cost recorded", never a margin of 0.

## Adding month rows up to period totals

Add these fields over the rows: `net_units_sold`, `gross_units_sold`,
`orders`, `gross_sales`, `discounts`, `returns`, `net_sales`, `tax`,
`shipping`, `total_sales_incl_tax`, `cogs`, `gross_profit`,
`net_sales_with_cost`.

Work these out again from the sums; never add or average the row values:

- gross margin = sum of `gross_profit` / sum of `net_sales_with_cost` x 100
- cost coverage = sum of `net_sales_with_cost` / sum of `net_sales` x 100
- average order value = sum of `total_sales_incl_tax` / sum of `orders`

With one month row, use its own values.

## Product rows against the totals

Product and variant rows leave out the rows that are not products: each
order's shipping line and each order's refund adjustment.
`meta.non_product_rows_excluded` counts them. So product rows add up to less
than the period totals: never present their sum as the period's sales.

## Statuses specific to this tool

- `not_in_plan`: sales are not in the store's current plan. Say so; offer
  nothing in its place.
- `unavailable`: sales reporting is not set up or not reachable now. Retry
  once as the results reference says, then say the report could not be made.
- `invalid_input` about `cursor`: a cursor is bound to `from`, `to` and
  `group_by`, and to the data. Start that list again without `cursor`.
- `empty`: no sales were recorded in the period.
