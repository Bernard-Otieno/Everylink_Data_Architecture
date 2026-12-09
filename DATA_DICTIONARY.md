# Everylink data dictionary

_Generated from the shared architecture page. All money in KES; all dates are real dates._

**Key:** PK = own ID · FK = link to another table · FK? = optional link · auto = filled in automatically · future = not used in the PoC yet

## Lists

### farmers

Everyone who orders goods

| Column | Type | Key | What it means |
|---|---|---|---|
| `farmer_id` | TEXT | PK | e.g. FRM-001 |
| `name` | TEXT |  | farmer's name |
| `phone` | TEXT |  | as given; may be wrong or shared |
| `county` | TEXT | future | future: county or area |
| `language` | TEXT | future | future: English or Kiswahili, for messages |
| `is_voided` | BOOLEAN |  | yes = entered by mistake; hidden, not deleted |

### riders

Drivers who take orders and deliver

| Column | Type | Key | What it means |
|---|---|---|---|
| `rider_id` | TEXT | PK | e.g. RDR-01 |
| `name` | TEXT |  | rider's name |
| `phone` | TEXT |  | rider's number |
| `route` | TEXT |  | optional; milk route, can stay blank |
| `is_voided` | BOOLEAN |  | yes = entered by mistake; hidden, not deleted |

### goods

What we sell (prices in good_prices, expiry in stock_log)

| Column | Type | Key | What it means |
|---|---|---|---|
| `good_id` | TEXT | PK | e.g. GD-06 |
| `name` | TEXT |  | e.g. Sugar |
| `size` | TEXT |  | e.g. 1 kg |
| `barcode` | TEXT | future | future: for scanning at lockers or shops |
| `is_voided` | BOOLEAN |  | yes = entered by mistake; hidden, not deleted |

### good_prices

Every price a good has had, with the date it starts

| Column | Type | Key | What it means |
|---|---|---|---|
| `price_id` | TEXT | PK | e.g. PRC-012 |
| `good_id` | TEXT | FK | which good |
| `sell_price` | NUMERIC |  | farmer pays per pack (KES) |
| `buy_price` | NUMERIC |  | we pay per pack (KES) |
| `currency` | TEXT | future | future: currency code; KES for now |
| `effective_from` | DATE |  | date this price starts; old rows never change |
| `reason` | TEXT |  | why the price changed |

### categories

What money comes in or goes out for, with its budget rule

| Column | Type | Key | What it means |
|---|---|---|---|
| `category_id` | TEXT | PK | e.g. CAT-05 |
| `name` | TEXT |  | e.g. Airtime, Farmer payment |
| `flow` | TEXT |  | in = money in, out = spending |
| `plan_method` | TEXT |  | average = worked out; fixed = typed; none = not budgeted |
| `weekly_amount` | NUMERIC |  | only when fixed, e.g. 500; else empty |
| `currency` | TEXT | future | future: currency code; KES for now |
| `repeat_weeks` | INT |  | 1 = every week, 3 = every 3rd; empty if none |
| `start_week` | INT |  | first budget week it appears |

### budget_settings

Rules for the whole budget (one row)

| Column | Type | Key | What it means |
|---|---|---|---|
| `id` | INT | PK | always 1 (only one row) |
| `start_date` | DATE |  | Monday of budget week 1 |
| `total_weeks` | INT |  | weeks in the plan, e.g. 15 |
| `avg_from` | DATE |  | first day used for averages |
| `avg_to` | DATE |  | last day used for averages |

## Records

### orders

One row per order; entered by operations or admin; needs at least one payment

| Column | Type | Key | What it means |
|---|---|---|---|
| `order_id` | TEXT | PK | e.g. ORD-029 |
| `order_date` | DATE |  | day the farmer ordered |
| `farmer_id` | TEXT | FK | who ordered |
| `rider_id` | TEXT | FK | rider the order is for (route) |
| `phone_on_order` | TEXT |  | number on the card, for checking |
| `source` | TEXT |  | card photo or phone call |
| `status` | TEXT |  | open or cancelled (delivery is in deliveries) |
| `order_value` | NUMERIC |  | total agreed; saved once, locked |
| `currency` | TEXT | future | future: currency code; KES for now |
| `entered_by` | TEXT | FK | operations manager or admin only |
| `entered_at` | TIMESTAMP |  | date and time it was entered |
| `week_start` | DATE | auto | Monday of that week |
| `is_voided` | BOOLEAN |  | yes = entered by mistake; hidden, not deleted |

### order_lines

One row per good in an order

| Column | Type | Key | What it means |
|---|---|---|---|
| `order_id` | TEXT | PK/FK | which order |
| `good_id` | TEXT | PK/FK | which good |
| `quantity` | INT |  | packs of that good |
| `unit_price` | NUMERIC |  | sell price on the order date (copied, frozen) |
| `unit_cost` | NUMERIC |  | buy price on the order date (copied, frozen) |
| `currency` | TEXT | future | future: currency code; KES for now |

### deliveries

One row per delivery trip: who delivered, when, outcome

| Column | Type | Key | What it means |
|---|---|---|---|
| `delivery_id` | TEXT | PK | e.g. DEL-001 |
| `order_id` | TEXT | FK | which order was delivered |
| `rider_id` | TEXT | FK | who delivered (may differ from who took it) |
| `delivered_at` | TIMESTAMP |  | date and time handed over |
| `outcome` | TEXT |  | delivered, part-delivered, not delivered or returned |
| `received_by` | TEXT |  | who collected it, e.g. farmer or relative |
| `delivery_point` | TEXT | future | future: milk point, locker or home |
| `address` | TEXT | future | future: delivery address |
| `gps_location` | TEXT | future | future: map pin, "lat,long" |
| `farmer_feedback` | TEXT |  | anything the farmer said |
| `entered_by` | TEXT | FK | user who recorded it |
| `week_start` | DATE | auto | Monday of that week |
| `is_voided` | BOOLEAN |  | yes = entered by mistake; hidden, not deleted |

### delivery_lines

What was actually handed over (or brought back) on each delivery

| Column | Type | Key | What it means |
|---|---|---|---|
| `delivery_id` | TEXT | PK/FK | which delivery |
| `good_id` | TEXT | PK/FK | which good |
| `quantity` | INT |  | packs handed over (+) or brought back (−) |

### stock_log

Every change to stock on the shelf: purchases with expiry and who bought

| Column | Type | Key | What it means |
|---|---|---|---|
| `log_id` | TEXT | PK | e.g. LOG-040 |
| `entry_date` | DATE |  | day stock changed |
| `good_id` | TEXT | FK | which good |
| `entry_type` | TEXT |  | purchase, count or correction |
| `quantity` | INT |  | packs added (+) or removed (−) |
| `expiry_date` | DATE |  | when this batch expires |
| `bought_by` | TEXT | FK? | who bought it (operations manager or admin) |
| `money_out_id` | TEXT | FK? | the payment for this purchase |
| `entered_by` | TEXT | FK | user who recorded it |
| `is_voided` | BOOLEAN |  | yes = entered by mistake; hidden, not deleted |

## Money and budget

### money_in

Every payment received

| Column | Type | Key | What it means |
|---|---|---|---|
| `money_in_id` | TEXT | PK | e.g. IN-001 |
| `paid_at` | TIMESTAMP |  | date and time of the payment |
| `category_id` | TEXT | FK | e.g. Farmer payment |
| `amount` | NUMERIC |  | KES received |
| `currency` | TEXT | future | future: currency code; KES for now |
| `mpesa_code` | TEXT |  | M-Pesa code; 10 letters/digits; unique |
| `payment_method` | TEXT | future | future: M-Pesa now; bank or card later |
| `party_name` | TEXT |  | who paid us (name on M-Pesa) |
| `party_phone` | TEXT |  | their phone number, as shown |
| `notes` | TEXT |  | anything worth knowing |
| `entered_by` | TEXT | FK | user who recorded it |
| `week_start` | DATE | auto | Monday of that week |
| `is_voided` | BOOLEAN |  | yes = entered by mistake; hidden, not deleted |

### money_out

Every payment we make, incl. incentives (rider_id) and refunds (order_id)

| Column | Type | Key | What it means |
|---|---|---|---|
| `money_out_id` | TEXT | PK | e.g. OUT-001 |
| `paid_at` | TIMESTAMP |  | date and time of the payment |
| `category_id` | TEXT | FK | e.g. Stock purchase |
| `amount` | NUMERIC |  | KES paid |
| `currency` | TEXT | future | future: currency code; KES for now |
| `mpesa_code` | TEXT |  | M-Pesa code; 10 letters/digits; unique |
| `payment_method` | TEXT | future | future: M-Pesa now; bank or card later |
| `party_name` | TEXT |  | who we paid |
| `party_phone` | TEXT |  | their phone number, as shown |
| `rider_id` | TEXT | FK? | rider paid, for incentives |
| `order_id` | TEXT | FK? | order refunded, for refunds |
| `notes` | TEXT |  | anything worth knowing |
| `entered_by` | TEXT | FK | user who recorded it |
| `week_start` | DATE | auto | Monday of that week |
| `is_voided` | BOOLEAN |  | yes = entered by mistake; hidden, not deleted |

### order_payments

Which M-Pesa payment paid which order

| Column | Type | Key | What it means |
|---|---|---|---|
| `order_id` | TEXT | PK/FK | which order |
| `money_in_id` | TEXT | PK/FK | which payment |
| `amount_used` | NUMERIC |  | part of that payment used for this order |
| `currency` | TEXT | future | future: currency code; KES for now |

### budget_changes

Weeks where the plan differs from usual (1 per week + category)

| Column | Type | Key | What it means |
|---|---|---|---|
| `change_id` | TEXT | PK | e.g. CHG-01 |
| `week_start` | DATE |  | week being changed |
| `category_id` | TEXT | FK | which budget row; only 1 per week + category |
| `amount` | NUMERIC |  | plan for that week instead (KES) |
| `currency` | TEXT | future | future: currency code; KES for now |
| `reason` | TEXT |  | why it differs, e.g. Kisii visit |
| `entered_by` | TEXT | FK | admin who set it |

## Users and corrections

### users

People who sign in, and their role

| Column | Type | Key | What it means |
|---|---|---|---|
| `user_id` | TEXT | PK | e.g. USR-01 |
| `name` | TEXT |  | person's name |
| `login` | TEXT |  | email or phone used to sign in |
| `role` | TEXT |  | admin, operations (enters orders, stock), driver (own view), viewer |
| `rider_id` | TEXT | FK? | drivers only: which rider they are |
| `is_active` | BOOLEAN |  | no = can no longer sign in |

### change_log

Every correction an admin makes

| Column | Type | Key | What it means |
|---|---|---|---|
| `change_log_id` | TEXT | PK | e.g. LOG-0001 |
| `changed_at` | TIMESTAMP |  | date and time of the fix |
| `user_id` | TEXT | FK | which admin made the fix |
| `table_name` | TEXT |  | e.g. farmers |
| `record_id` | TEXT |  | e.g. FRM-004 |
| `column_name` | TEXT |  | e.g. phone |
| `old_value` | TEXT |  | before the fix |
| `new_value` | TEXT |  | after the fix |
| `reason` | TEXT |  | why; required |

## Links between tables

| From | To | Through | Meaning |
|---|---|---|---|
| farmers | orders | `farmer_id` | 1 farmer places many orders |
| riders | orders | `rider_id` | 1 rider handles many orders |
| orders | order_lines | `order_id` | 1 order has 1 or more lines |
| goods | order_lines | `good_id` | 1 good appears on many lines |
| goods | good_prices | `good_id` | 1 good has 1 or more dated prices |
| goods | stock_log | `good_id` | 1 good has many log entries |
| deliveries | delivery_lines | `delivery_id` | 1 delivery hands over many goods |
| goods | delivery_lines | `good_id` | 1 good appears on many delivery lines |
| money_out | stock_log | `money_out_id` | 1 payment buys many stock entries |
| riders | money_out | `rider_id` | 1 rider receives many incentive payments |
| orders | money_out | `order_id` | 1 order can have a refund |
| users | stock_log | `bought_by` | 1 user buys many stock entries |
| orders | deliveries | `order_id` | 1 order has 1 or more delivery attempts |
| riders | deliveries | `rider_id` | 1 rider makes many deliveries |
| orders | order_payments | `order_id` | 1 order is paid by 1 or more payments |
| money_in | order_payments | `money_in_id` | 1 payment can cover several orders |
| users | orders | `entered_by` | 1 user enters many orders |
| categories | money_in | `category_id` | 1 category groups many money-in records |
| categories | money_out | `category_id` | 1 category groups many money-out records |
| categories | budget_changes | `category_id` | 1 category can have many weekly changes |
| users | change_log | `user_id` | 1 admin makes many corrections |
| riders | users | `rider_id` | a driver login belongs to 1 rider |

## Views (worked out by the database)

### weeks

Every Monday of the pilot. Reads: budget_settings, money_in. Shown on: used by other views.

| Column | Comes from / worked out as |
|---|---|
| `week_start` | each Monday from the first record |
| `week_no` | 1, 2, 3… from budget start_date |
| `in_plan` | yes if inside the budget weeks |

### current_prices

Each good's price today. Reads: goods, good_prices. Shown on: Stock.

| Column | Comes from / worked out as |
|---|---|
| `good` | goods name + size |
| `sell_price` | latest good_prices row on or before today |
| `buy_price` | same row |
| `since` | its effective_from date |

### order_totals

One row per order, with money worked out. Reads: orders, order_lines, farmers, riders, order_payments, money_out, order_fulfilment. Shown on: Overview, Orders and sales.

| Column | Comes from / worked out as |
|---|---|
| `order_id` | orders |
| `order_date` | orders |
| `farmer_name` | farmers |
| `rider_name` | riders |
| `status` | open / part-delivered / delivered / cancelled, from order_fulfilment |
| `delivered_on` | last delivery delivered_at |
| `items` | sum of quantity |
| `order_value` | orders.order_value (saved, locked) |
| `lines_total` | sum of quantity × unit_price (cross-check) |
| `margin` | sum of quantity × (unit_price − unit_cost) |
| `amount_paid` | sum of order_payments amount_used |
| `refunded` | money_out refunds for this order |
| `balance` | order_value − amount_paid + refunded |
| `payment_status` | part-paid if balance > 0, paid if 0, overpaid if < 0 |

### order_fulfilment

One row per order line: ordered vs delivered. Reads: order_lines, deliveries, delivery_lines, goods. Shown on: Orders and sales.

| Column | Comes from / worked out as |
|---|---|
| `order_id` | order_lines |
| `good` | goods |
| `ordered` | order_lines quantity |
| `delivered` | sum of delivery_lines quantity (returns subtract) |
| `outstanding` | ordered − delivered |
| `value_outstanding` | outstanding × unit_price (deliver later or refund) |

### stock_on_hand

One row per good. Reads: goods, stock_log, delivery_lines, order_fulfilment. Shown on: Overview, Stock.

| Column | Comes from / worked out as |
|---|---|
| `good` | goods name + size |
| `stock_in` | sum of stock_log quantity |
| `next_expiry` | earliest expiry_date still in stock |
| `delivered` | sum of delivery_lines quantity (returns add back) |
| `on_order` | outstanding from order_fulfilment |
| `on_hand` | stock_in − delivered |
| `available` | on_hand − on_order |
| `status` | OK / Low / Not stocked |

### category_average

Average per week for each category. Reads: categories, budget_settings, money_in, money_out. Shown on: used by other views.

| Column | Comes from / worked out as |
|---|---|
| `category_id` | categories |
| `total` | money in/out between avg_from and avg_to |
| `weeks_counted` | weeks between avg_from and avg_to |
| `avg_per_week` | total ÷ weeks_counted |

### categories_live

Each category's weekly amount. Reads: categories, category_average. Shown on: used by other views.

| Column | Comes from / worked out as |
|---|---|
| `category_id` | categories |
| `name` | categories |
| `flow` | categories |
| `weekly_amount` | fixed amount, or avg_per_week |
| `repeat_weeks` | categories |
| `start_week` | categories |

### weekly_plan

Plan per category per week. Reads: weeks, categories_live, budget_changes. Shown on: Budget and top-up.

| Column | Comes from / worked out as |
|---|---|
| `week_start` | weeks |
| `week_no` | weeks |
| `category` | categories_live |
| `planned` | budget change if any, else weekly_amount on its weeks, else 0 |

### weekly_actual

What really happened per week. Reads: weeks, money_in, money_out, categories. Shown on: Money in and out.

| Column | Comes from / worked out as |
|---|---|
| `week_start` | weeks |
| `category` | categories |
| `actual` | sum of money_in / money_out |

### variance

Plan vs actual. Reads: weekly_plan, weekly_actual. Shown on: Budget and top-up.

| Column | Comes from / worked out as |
|---|---|
| `week_start` | weekly_plan |
| `category` | weekly_plan |
| `planned` | weekly_plan |
| `actual` | weekly_actual |
| `variance` | actual − planned |
| `still_to_come` | planned − actual, if more than 0 |

### cash_balance

Cash per week. Reads: weeks, weekly_actual, weekly_plan. Shown on: Overview, Money in and out.

| Column | Comes from / worked out as |
|---|---|
| `week_start` | weeks |
| `opening_cash` | all in − all out before the week |
| `money_in` | weekly_actual (plan for future weeks) |
| `money_out` | weekly_actual (plan for future weeks) |
| `closing_cash` | opening + in − out |

### top_up

Top-up needed. Reads: cash_balance, variance. Shown on: Overview, Budget and top-up.

| Column | Comes from / worked out as |
|---|---|
| `week_start` | cash_balance |
| `expected_closing` | cash now + still to come in − still to come out |
| `top_up_needed` | 0, or the shortfall if closing is below 0 |

### rider_incentives

One row per rider. Reads: riders, orders, deliveries, order_totals, money_out. Shown on: Riders + driver app.

| Column | Comes from / worked out as |
|---|---|
| `rider_name` | riders |
| `orders` | count of orders |
| `delivered` | deliveries by this rider with outcome delivered or part-delivered |
| `sales` | sum of order_value |
| `incentive_earned` | 100 × (delivered ÷ 10, rounded down) |
| `incentive_paid` | money_out with this rider_id, category Rider incentive |
| `to_next_100` | orders left to next KES 100 |

### data_checks

Records to fix. Reads: order_totals, order_fulfilment, money_in, order_payments, stock_on_hand. Shown on: Overview, Data checks.

| Column | Comes from / worked out as |
|---|---|
| `check` | e.g. balance owed, overpaid (refund due), items outstanding, stock expiring soon |
| `table_name` | where the problem is |
| `record_id` | which row |
| `detail` | what is wrong |
| `amount` | money involved, if any |

## Notes

### How to read this

- Tables are typed in by an admin. Views are worked out by the database and never typed. The dashboard reads the views.
- Every list and record has its own ID (e.g. FRM-001, ORD-029). Links use those IDs, never names or phone numbers, because names and numbers can be wrong.

### No order without payment

- Every order must have at least one M-Pesa payment when it is entered. It can be part or full payment, but never 0. M-Pesa only, no cash.
- Installments: later payments are linked to the same order. The order shows part-paid until the balance is 0, then paid. A part-paid order can still be delivered; the balance is paid later by M-Pesa, and Data checks lists who still owes.
- One code can also pay several orders, but a code's money can never be used twice.
- The order, its lines and its first payment save together, or nothing saves.
- Old orders from before this rule are migrated as they are and flagged on Data checks.

### Prices and order value

- Prices live in good_prices, each with an effective_from date. A price change is a new row from today onwards; old rows are never edited.
- When an order is saved, each line copies the price for the order date (unit_price, unit_cost), and the order saves its total (order_value). These are frozen, so later price changes never alter past orders.
- The order_totals view re-adds the lines as a cross-check; Data checks flags any order where the saved value and the lines disagree.

### Money and dates

- All money is in Kenyan shillings (KES). All dates are real dates (dd/mm/yyyy), never text.
- week_start is filled in automatically: the Monday of the record's week.

### Mistakes and corrections

- Nothing is deleted. A wrong row is voided (is_voided = yes): it is hidden from totals but kept.
- Every correction is written to change_log with the old value, new value, who made it and why. A reason is required.

### Roles

- Admin: sees every page and is the only role that can edit or void records, or change categories and budget settings. Can also enter orders, deliveries and stock.
- Operations manager: enters orders, deliveries and stock purchases (usually the one who buys stock). Cannot edit or void; an admin corrects.
- Driver: read only. Sees their own orders, deliveries and incentive in the driver app. Cannot enter orders.
- Viewer: sees every page, read only (team, seniors, Songa).
- Only the operations manager and admin accounts can create orders.

### Budget rules

- budget_settings holds the plan dates and the weeks used for averages.
- Each category sets its own weekly plan: average (worked out), fixed (typed) or none (not budgeted).
- budget_changes overrides one category in one week, e.g. Kisii field visit 31,300 in week 1. Only one change per week + category.

### Deliveries, partial deliveries and returns

- A delivery is one trip. delivery_lines records exactly which goods and how many were handed over, so an order can be part-delivered when some items are missing.
- What is still owed per order line = ordered − all delivery_lines for it (the order_fulfilment view). It is either delivered on a later trip or refunded.
- Returns are a delivery line with a negative quantity, so every trip counts, not just the latest one. Stock goes back up by itself.
- Incentives count only trips with outcome delivered or part-delivered.

### Refunds, incentives and stock purchases

- Refunds (overpayments or items we could not deliver) are money_out rows in the Refund category, with the order_id filled in. The order's balance accounts for them.
- Rider incentives are money_out rows with the rider_id filled in, so payments are tied to the rider, not a typed name.
- Stock purchases in stock_log link to the money_out payment that paid for them (money_out_id), record who bought them (bought_by: usually the operations manager, else admin) and the batch expiry_date.

### Later, not now

- The weeks view starts from the first money_in date for now. Going forward it should start from the earliest date across orders and money.
- Categories have no retire/void flag; left as is for now (small issue).

### Future columns (not used in the PoC)

- Some columns are marked future. They exist so the database won't need restructuring when Everylink grows, but they stay empty during the PoC.
- currency: on every table with money (good_prices, categories, orders, order_lines, order_payments, budget_changes, money_in, money_out). KES for now.
- payment_method: on money_in and money_out. M-Pesa now; bank or card later.
- delivery_point, address, gps_location: on deliveries, for lockers, home delivery and maps.
- county, language: on farmers, for other regions and messages in English or Kiswahili.
- barcode: on goods, for scanning at lockers or shops.
