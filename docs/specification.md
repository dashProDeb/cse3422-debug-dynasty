# Product specification: Kitchly

> **Living document.** The first draft is due before Class 3; coding starts as soon as it is merged. After the instructor's review it is tagged `spec-v1`, which the MVP is graded against. Keep it in step with the code: changes go through pull requests, and MVP-scope changes need the instructor's approval in the pull request.

## 1. Problem, users and roles

- **Problem:** Cloud kitchen owners receive orders by phone, Foodpanda, Pathao and meal-plan customers, and track each one separately (several tablets, calls, notebooks). Stock is guessed, so dishes get sold that cannot be made, and nobody knows the true profit per channel after delivery-app commissions. Today they cope with paper, chat messages and memory, which is slow and causes cancelled orders and unknown margins.
- **Users and roles:**

| Role | What they do |
|---|---|
| Owner | Runs the kitchen. Enters orders, manages menus, recipes, prices and markup, tracks stock, reads reports, adds helpers. |
| Helper (optional) | Added by the owner. Can only enter orders and update their status. Cannot see prices, profit or reports. |
| customer/consumer | created account to have experice of cloud kitchen's foods.

## 2. User stories (MVP of 8, in priority order)

Jira keys below are placeholders (`KIT-n`); replace them with the real keys.

### KIT-1: As an owner, I want to enter an order and pick its own kitchen channel, so that all my orders are in one place.

- **Given** I am on New order **when** I add dishes, choose the channel and confirm **then** the order is saved with that channel and appears in the queue.
- **Given** a dish in the cart is unavailable **when** I confirm **then** the order is rejected and the unavailable dish is named. *(unhappy path)*

### KIT-2: As an owner, I want one queue sorted by order time where I can mark each order Preparing, Ready or Picked up, so that I cook in the right sequence and know what is done.

- **Given** several open orders **when** I open Orders **then** they are listed oldest first, each showing channel, time, items and status.
- **Given** an order is Ready **when** I mark it Picked up **then** it leaves the open queue and keeps its history. An order cannot skip backwards to New. *(unhappy path)*

### KIT-3: As an owner, I want each order to deduct ingredients using its recipe, so that my stock is always current.

- **Given** Chicken Biryani uses 0.20 kg chicken per portion **when** an order for 2 is confirmed **then** stock drops by 0.40 kg in the same transaction.
- **Given** an ingredient has less stock than the order needs **when** I confirm **then** the whole order is rejected and no stock changes. *(unhappy path)*

### KIT-4: As an owner, I want a dish to become unavailable when an ingredient runs out, so that I don't accept orders I can't make.

- **Given** any ingredient of a dish has less stock than one portion needs **when** I view the menu or New order **then** the dish is shown as unavailable and cannot be added.
- **Given** I add stock so every ingredient covers one portion **when** the menu reloads **then** the dish is available again.

### KIT-5: As an owner, I want a base price and a markup per channel, so that each channel's price covers its commission.

- **Given** base price 200 BDT and Foodpanda markup 25% **when** I view Menu & prices **then** the Foodpanda price is 250 BDT (base × (1 + markup), rounded to the nearest 5 BDT).
- **Given** I enter a negative markup or a non-number **when** I save **then** it is rejected with a message and nothing changes. *(unhappy path)*

### KIT-6: As an owner, I want a daily profit report by channel, so that I know my real earnings.

- **Given** orders exist for today **when** I open Reports **then** I see sales, ingredient cost, channel commission and net profit, in total and per channel.
- **Given** there are no orders for the chosen day **when** I open Reports **then** I see an empty state with zero values, not an error. *(unhappy path)*

### KIT-7: As an owner, I want an alert when an ingredient runs low, so that I can reorder in time.

- **Given** an ingredient falls below its low-stock level **when** an order is confirmed **then** an email alert is sent to the owner once for that drop.
- **Given** the email service is down **when** an alert should be sent **then** the order still succeeds and the alert is saved and retried later. *(unhappy path)*

### KIT-8: As an owner, I want to add a helper who can only enter and update orders, so that I can share the work without showing my profit.

- **Given** I add a helper **when** they sign in **then** they can use Orders and New order only.
- **Given** a helper opens a price, profit or report page (by link or API) **when** the server checks their role **then** access is denied. *(unhappy path)*

## 3. Non-functional requirements (measurable)

| Quality | Requirement | How we will check it |
|---|---|---|
| Performance | Order queue loads in under 1 s with 500 open orders; confirming an order takes under 2 s at 5 writes/s | Seeded load test, response-time log |
| Consistency | Stock never goes below zero, even when 50 orders compete for the last portion at once | Concurrency test in CI |
| Security | Passwords stored hashed (bcrypt or argon2); role checks enforced on the server; a user can read only their own kitchen's data | Unit and API tests, including a cross-kitchen access test that must return 403/404 |
| Usability / accessibility | Touch targets at least 44 px; text contrast at least 4.5:1; a 3-dish order can be entered in under 60 s | Manual timing with 3 testers; contrast check on the wireframe palette |
| Reliability | If the email service is down, orders still succeed and alerts are retried | Test with the email client stubbed to fail |

## 4. Scope

- **MVP:** The owner flow. Manual order entry with channel, one queue with status, recipes with automatic stock deduction, automatic unavailable dishes, channel prices with markup, daily profit report by channel, low-stock email alert, helper role.
- **Out of scope** (we will not build these):
  - Live Foodpanda/Pathao integration, auto-accept, and syncing stock or prices to the apps (only if partner access is obtained in time).
  - Customer app: Discover, kitchen selection, cart, checkout with demo payment, order tracking (**good to have**; wireframes exist, see section 5).
  - Real payment processing, delivery rider tracking, multi-language UI.

## 5. Wireframes

Mobile wireframes use one shared palette (cream `#FFF8F1`, ink `#2B2118`, orange `#F26B21`, sand `#F1E2D2`) and one type scale. Live design canvas: <https://claude.ai/artifact/Wm5gKmMnmbofiZjg1vWHeA> (export the images below from it into `docs/img/`).

### 5.1 Owner flow (MVP)

| Story | Screen | Image |
|---|---|---|
| KIT-1 | New order | ![New order](img/New-order.png) |
| KIT-1, KIT-2 | Orders queue | ![Orders queue](img/Order.png) |
| KIT-3, KIT-4, KIT-7 | Stock | ![Stock](img/Stock.png) |
| KIT-3 | Recipe | ![Recipe](img/Recipe.png) |
| KIT-5 | Menu & prices | ![Menu and prices](img/Menu-and-prices.png) |
| KIT-6 | Reports | ![Reports](img/Reports.png) |
| KIT-8 | Team | ![Team](img/team.png) |

### 5.2 Customer flow (good to have, not in the MVP)

Customers choose a kitchen instead of a restaurant. Discover shows the best-selling and top-rated dishes of nearby kitchens. A cart holds items from one kitchen only.

| Step | Screen | Image |
|---|---|---|
| 1 | Discover (top picks and nearby kitchens) | ![Discover](img/Discover.png) |
| 2 | Kitchen menu | ![Kitchen menu](img/Kitchen-menu.png) |
| 3 | Cart | ![Cart](img/Cart.png) |
| 4 | Payment (demo) | ![Payment](img/Payment-demo.png) |
| 5 | Order status | ![Order status](img/Order-status.png) |

## 6. Main entities and relationships (at least 5)

| Entity | Key fields | Related to |
|---|---|---|
| Kitchen | id, name, owner_id | has many Brands, Users, Ingredients, Orders |
| User | id, kitchen_id, name, email, password_hash, role (owner/helper) | belongs to Kitchen |
| Brand | id, kitchen_id, name | has many MenuItems |
| MenuItem | id, brand_id, name, base_price | has many RecipeLines, OrderItems |
| Ingredient | id, kitchen_id, name, unit, stock_qty, low_stock_level, unit_cost | used in RecipeLines, changed by StockMovements |
| RecipeLine | id, menu_item_id, ingredient_id, qty_per_portion | joins MenuItem and Ingredient |
| Channel | id, kitchen_id, name, markup_pct, commission_pct | has many Orders |
| Order | id, kitchen_id, channel_id, status, created_at, total, customer_name (optional), customer_phone (optional) | has many OrderItems |
| OrderItem | id, order_id, menu_item_id, qty, unit_price | belongs to Order |
| StockMovement | id, ingredient_id, order_id (nullable), qty_change, reason, created_at | belongs to Ingredient |

Future (customer flow): Customer, Cart, CartItem, Payment (demo), Rating.

**Business rules**

1. A dish is unavailable when any ingredient in its recipe has less stock than one portion needs.
2. Channel price = base price × (1 + markup%), rounded to the nearest 5 BDT (for example 200 × 1.25 = 250).
3. Confirming an order deducts every recipe line × quantity in one transaction; if any ingredient is short, the whole order is rejected.
4. A user sees only the data of their own kitchen.
5. A helper cannot see prices, profit or reports.
6. Net profit = sales − ingredient cost − channel commission.

## 7. Risks, KPIs and scale estimate

- **Biggest risks** (50 words or fewer): Two orders use the last of an ingredient at the same moment and stock goes below zero. Mitigation: deduct inside a database transaction with row locking, and reject orders when stock is insufficient.
- **KPIs** (targets are proposals for the team to confirm):
  1. Stock accuracy: at most 5% difference between Kitchly stock and a physical count.
  2. Order entry time: a 3-dish order entered in under 60 s.
  3. Share of a kitchen's daily orders entered in Kitchly: at least 90%.
- **Scale estimate** (first year):
  - Kitchens: 500, of which 80% are active on a day, so 400. About 3 users per active kitchen gives roughly 1,200 daily active users out of 3,000 registered.
  - Orders: 400 × 100 = 40,000 per day. With 80% in a 6-hour busy window, 32,000 / 21,600 s is about 1.5 orders/s; a peak of 3× is about 5 writes/s.
  - Reads: 400 kitchen screens refreshing every 5 s give about 80 reads/s; with other pages, about 100 reads/s.
  - Storage: 40,000 orders × 1 KB = 40 MB/day, about 15 GB/year.
  - Meaning: one small server and one PostgreSQL database are enough; no microservices, Kafka or Kubernetes in V1.

## 8. Privacy and ethics

- **Data we store:** owner and helper name, email and hashed password; orders with optional customer name and phone (for phone and delivery orders); stock, prices and sales figures.
- **Why:** to run the kitchen's orders, stock and reports. We do not store payment card data.
- **Who can see it:** only users of the same kitchen. Helpers cannot see prices, profit or reports.
- **How long:** account and order data are kept while the account is active; the owner can delete the account and its data on request. Customer name and phone on an order are removed after 12 months (proposal for the team to confirm).
- **Seeds and tests:** only invented data; no real names, phones or addresses.

## 9. External API

- **API:** Email service for low-stock alerts, [provider name, for example Resend or Brevo].
- **Use:** send the owner an email when an ingredient falls below its low-stock level (KIT-7).
- **Free or sandbox limits:** [fill in from the provider's current pricing page].
- **Fallback when it is down:** the order still succeeds; the alert is saved in a queue and retried later, and the low-stock state remains visible on the Stock screen.