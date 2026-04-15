# Tyze Delight

Tyze Delight is a small operations app for:

- customers
- products
- orders and sales
- payments
- expenses
- account snapshots

The backend now uses PostgreSQL and expects the application tables to live in the schema configured by `DB_SCHEMA` or `TYZE_DB_SCHEMA`. For a first move from local Postgres to Supabase, the safest option is to keep the same schema name, `tyzedelight`, on both sides.

## Data model

The original Google Sheets `sales` tab was split into:

- `customers`
- `products`
- `orders`
- `order_items`
- `payments`
- `expenses`
- `account_snapshots`

This is what makes these workflows possible:

- customer pays now, collects later
- order is delivered, payment is still pending
- part payment before or after delivery

`order_items` store a price snapshot and cost snapshot at order time, so old sales do not change when product prices change later.

## Margin after discount

For each order item:

```text
subtotal = quantity * unit_price
discount_amount = amount discount OR subtotal * percentage discount
line_total = subtotal - discount_amount
margin = line_total - (quantity * unit_cost)
```

That is the margin after discount.

## PostgreSQL setup

The schema DDL is in [sql/postgres_tyzedelight.sql](sql/postgres_tyzedelight.sql).

The app will load a local `.env` file automatically from the project root. It also accepts already-exported shell variables.

Database settings can use either the legacy `TYZE_*` names or plain `DB_*` names:

- `DB_HOST` or `TYZE_DB_HOST`
- `DB_PORT` or `TYZE_DB_PORT`
- `DB_NAME` or `TYZE_DB_NAME`
- `DB_USER` or `TYZE_DB_USER`
- `DB_PASSWORD` or `TYZE_DB_PASSWORD`
- `DB_SCHEMA` or `TYZE_DB_SCHEMA`
- `DB_SSLMODE` or `TYZE_DB_SSLMODE`
- `DB_CONNECT_TIMEOUT` or `TYZE_DB_CONNECT_TIMEOUT`

App server settings:

- `APP_HOST` or `TYZE_APP_HOST`
- `APP_PORT` or `TYZE_APP_PORT`
- `CORS_ALLOWED_ORIGINS` or `TYZE_CORS_ALLOWED_ORIGINS`

Reminder settings can use either naming style as well:

- `REMINDERS_ENABLED` or `TYZE_REMINDERS_ENABLED`
- `SMTP_HOST` or `TYZE_SMTP_HOST`
- `SMTP_PORT` or `TYZE_SMTP_PORT`
- `SMTP_USER` or `TYZE_SMTP_USER`
- `SMTP_PASSWORD` or `TYZE_SMTP_PASSWORD`
- `SMTP_SENDER` or `TYZE_SMTP_SENDER`
- `ALERT_RECIPIENT` or `TYZE_ALERT_RECIPIENT`
- `SMTP_STARTTLS` or `TYZE_SMTP_STARTTLS`
- `REMINDER_INTERVAL_MINUTES` or `TYZE_REMINDER_INTERVAL_MINUTES`

Defaults:

- host: `localhost`
- port: `5432`
- database: `tyzedelight`
- user: `postgres`
- schema: `tyzedelight`
- connect timeout: `5`

Keep only one active `DB_*` block in `.env`. If the same key appears more than once, the last value now wins.

## Apply schema

```dotenv
DB_HOST=localhost
DB_PORT=5432
DB_NAME=tyzedelight
DB_USER=postgres
DB_PASSWORD=your-password
DB_SCHEMA=tyzedelight
DB_SSLMODE=
DB_CONNECT_TIMEOUT=5
```

Then apply the schema:

```powershell
python server.py init-db
```

## Audit the current schema

Before and after any migration, print the database audit so you can compare row counts and money totals:

```powershell
python server.py audit-db
```

JSON output is available if you want to diff the results:

```powershell
python server.py audit-db --json
```

## Move local Postgres to Supabase

For vital sales data, use `pg_dump` and `pg_restore` for the schema instead of a CSV import. That preserves tables, rows, sequences, indexes, triggers, and views.

1. Run a local audit and save the output.
2. Create a Supabase project.
3. In Supabase, use a dedicated schema for this business. For the first migration, keep the name `tyzedelight` so the dump restores cleanly.
4. Use the Supabase session pooler connection string on port `5432`.
5. Restore the dump into Supabase.
6. Run the audit again against Supabase and confirm the numbers match before switching the app over.

Example local dump:

```powershell
pg_dump `
  --format=custom `
  --no-owner `
  --no-privileges `
  --schema=tyzedelight `
  --file=tyzedelight.backup `
  "postgresql://postgres:your-local-password@localhost:5432/tyzedelight"
```

Example restore to Supabase:

```powershell
pg_restore `
  --no-owner `
  --no-privileges `
  --clean `
  --if-exists `
  --dbname "postgresql://postgres.your-project-ref:your-supabase-password@aws-0-your-region.pooler.supabase.com:5432/postgres?sslmode=require" `
  tyzedelight.backup
```

Example Supabase `.env` values after the move:

```dotenv
DB_HOST=aws-0-your-region.pooler.supabase.com
DB_PORT=5432
DB_NAME=postgres
DB_USER=postgres.your-project-ref
DB_PASSWORD=your-supabase-password
DB_SCHEMA=tyzedelight
DB_SSLMODE=require
DB_CONNECT_TIMEOUT=5
```

If you really want a different target schema name, the app supports it, but do that after the first verified cutover. Renaming the schema during the first migration adds avoidable risk.

## Run the app locally

```powershell
python server.py serve
```

Then open `http://127.0.0.1:8000`.

You can also pass connection settings as flags:

```powershell
python server.py --db-host localhost --db-port 5432 --db-name tyzedelight --db-user postgres --db-password your-password --db-schema tyzedelight serve
```

## Deploy backend and frontend separately

If you deploy the frontend to Netlify, the backend must run on a separate Python host. A small Render web service is the simplest fit for this project.

Backend environment variables:

- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `DB_SCHEMA`
- `DB_SSLMODE=require`
- `DB_CONNECT_TIMEOUT=5`
- `CORS_ALLOWED_ORIGINS=https://your-site.netlify.app`

Recommended Render commands:

```text
Build command: pip install -r requirements.txt
Start command: python server.py serve --host 0.0.0.0 --port $PORT
Health check path: /api/health
```

The frontend can now call a different backend host. Set the API base URL in [static/config.js](static/config.js):

```javascript
window.TYZE_CONFIG = {
  apiBaseUrl: "https://your-backend.onrender.com",
};
```

If you serve the frontend from the same backend host, leave `apiBaseUrl` blank.

## Pending-order email reminders

The app can send a reminder email for orders that are still `pending`, `processing`, or `ready`:

- 2 days before `requested_collection_date`
- 1 day before `requested_collection_date`

Each reminder is logged in `order_reminder_notifications` so it is not sent twice for the same order/day offset.

Set these environment variables for Gmail SMTP:

```dotenv
REMINDERS_ENABLED=true
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=tyzedelight@gmail.com
SMTP_PASSWORD=your-gmail-app-password
SMTP_SENDER=tyzedelight@gmail.com
ALERT_RECIPIENT=tyzedelight@gmail.com
```

Send reminders once manually:

```powershell
python server.py --db-password your-password send-reminders
```

Preview the email without sending anything:

```powershell
python server.py --db-password your-password send-reminders --dry-run
```

When you run `python server.py serve` with reminders enabled and SMTP configured, the server will also check and send reminders on the configured interval.

## Import Google Sheets CSV exports

Export each sheet tab to CSV first, then run:

```powershell
python server.py import `
  --customers path\to\customers.csv `
  --products path\to\products.csv `
  --sales path\to\sales.csv `
  --expenses path\to\expenses.csv `
  --accounts path\to\accounts.csv
```

If you want a clean reload into the current schema:

```powershell
python server.py import `
  --clear-existing `
  --customers path\to\customers.csv `
  --products path\to\products.csv `
  --sales path\to\sales.csv `
  --expenses path\to\expenses.csv `
  --accounts path\to\accounts.csv
```

## Expected CSV columns

Customers:

- `customer_id`
- `customer_name`
- `phone_number`
- `location`

Products:

- `product_id`
- `product_name`
- `selling_price`
- `cost_price`

Sales:

- `date`
- `product_id`
- `product_name`
- `customer_id`
- `customer_name`
- `quantity`
- `cost_price`
- `selling_price`
- `discount`

For the legacy sales sheet import, `cost_price` and `selling_price` are treated as line totals from the sheet and converted to per-unit values internally using `quantity`.
The `discount` column is preserved only as an import note because the sheet's selling prices already represent the final sale amount used for totals.

Optional sales columns the importer will also use when present:

- `payment_status`
- `amount_paid`
- `fulfillment_status`
- `payment_method`
- `payment_date`
- `requested_collection_date`

Expenses:

- `date`
- `expense_category`
- `product_id`
- `description`
- `quantity`
- `uom`
- `amount`

Accounts:

- `date`
- `opening_balance`
- `money_in`
- `money_out`
- `balance_in_bank`
- `amount_in_account`
- `difference`

## Legacy sales import assumption

If the sales CSV does not include payment or fulfillment columns, imported rows are treated as:

- `fulfillment_status = delivered`
- `payment_status = paid`

That matches a historical sales register better than a pending order queue.
