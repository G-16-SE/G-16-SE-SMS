# Supplier Management System API

Receiving a delivery changes both the supplier’s delivery history and the store’s inventory. This Express and MySQL service keeps a delivery history alongside the current inventory. Its central operation records a delivery against an existing supplier and goods type, then writes the new stock balance in the same database transaction.

[Data model](#data-model) · [Delivery transaction](#recording-a-delivery) · [Local setup](#set-up-a-local-instance) · [Verify the sample database](#verify-the-sample-database)

## Data model

![Five application tables, distinguishing SQL foreign keys from the application-level lookup between delivery and inventory](docs/images/supplier-inventory-data-model.svg)

| Table | What one row represents | How the API uses it |
| --- | --- | --- |
| `supplier` | A supplier and its contact details | Looks up the supplier before accepting a delivery. |
| `supply_record` | One delivery with supplier ID, type, quantity, unit price and received date | Preserves the delivery history for a supplier. |
| `storage` | The current balance, unit and price for one unique goods type | Supplies the current stock level and receives the updated balance. |
| `user` and `manager` | A login account and a manager profile | The profile references the account’s ID. The login and profile routes read different tables. |

The database enforces foreign keys from `supply_record.supplier_id` to `supplier.id` and from `manager.user_id` to `user.id`. Goods are linked differently. The delivery stores a type string, and the application looks it up against the unique `storage.type` column. This is why a new stock type must exist before its first delivery can be recorded. [SQL schema](dbSql/db.sql) · [Storage queries](api/services/database/Storage.js)

## Recording a delivery

1. A signed-in client submits `POST /supplyRecord/create` with `sup_ID`, `type`, `amount`, `received_date` and `unit_prize`. The historical spelling of the price field is part of both the API and the schema.
2. The controller validates the incoming fields and reads the supplier and storage rows. An unknown supplier or type returns HTTP 400 before the write.
3. For an existing type, the controller calculates the next stock balance. The database service inserts the delivery and updates the storage balance and last-refilled date. Its transaction helper attempts a rollback if either SQL statement fails. Successful creation returns HTTP 201. [Controller](api/controllers/supplyRecord.js) · [Delivery queries](api/services/database/SupplyRecord.js) · [Transaction helper](api/services/database/DB.js)

The transaction covers the two writes. The balance lookup and calculation happen earlier in the controller, so simultaneous deliveries of the same type can race on the starting balance. The validator accepts numeric strings, and the controller adds the submitted quantity to the stored integer using JavaScript `+`. Check the persisted quantity before relying on a delivery total. [Request validation](api/validation/user_inputs.js) · [Request flow diagram](docs/images/supply-record-workflow.svg)

## Set up a local instance

Use Node.js and npm, a local MySQL-compatible server, and its command-line client. Start with an **empty development database**. Import [dbSql/db.sql](dbSql/db.sql) into that database. It defines the five application tables, their keys and sample rows. The older schema under `api/services/database/scripts/` lacks columns used by the current storage and supplier services. The HTTP server does not initialize tables on startup.

Set the following variables in your shell with values for your own instance. The application also loads `.env`. Use fresh, locally controlled values for the database connection and both token-signing keys.

| Variables | Purpose |
| --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_NAME` | Local database address, port (default 3306) and schema |
| `DB_USER`, `DB_PWD` | Database user and password |
| `ACCESS_TOKEN_KEY`, `REFRESH_TOKEN_KEY` | Independent signing secrets for the session cookies |
| `PORT` | HTTP port, default 8087 |

### Install and start

The lockfile references `run-my-sql-file@1.0.0`, whose npm tarball returns 404. Only the unused table-creation helper imports it. With the schema imported manually, the server can run with the other dependencies. From the repository root, this Unix shell example installs them in a temporary directory so the project manifest and lockfile stay intact.

```sh
runtime_dir=$(mktemp -d)
node - "$runtime_dir" <<'JS'
const fs = require('node:fs')
const path = require('node:path')
const dependencies = { ...require('./package.json').dependencies }
delete dependencies['run-my-sql-file']
const manifest = { private: true, dependencies }
fs.writeFileSync(path.join(process.argv[2], 'package.json'), JSON.stringify(manifest))
JS
npm install --prefix "$runtime_dir"
NODE_PATH="$runtime_dir/node_modules" node server.js
```

This fallback resolves the remaining version ranges from the manifest. The server attempts a database connection at startup and closes its listener if the connection fails.

## Verify the sample database

On a freshly imported copy of `dbSql/db.sql`, this read-only query checks whether each delivery resolves through both links in the data model.

```sql
SELECT COUNT(*) AS delivery_rows,
       COUNT(s.id) AS matched_suppliers,
       COUNT(g.id) AS matched_stock_types
FROM supply_record AS r
LEFT JOIN supplier AS s ON s.id = r.supplier_id
LEFT JOIN storage AS g ON g.type = r.type;
```

| delivery_rows | matched_suppliers | matched_stock_types |
| ---: | ---: | ---: |
| 5 | 5 | 5 |

Those counts were reproduced after importing the bundled dump into MySQL 8.0.33. The query checks that the historical delivery types can be joined to inventory. Starting stock and subsequent adjustments would also be needed to reconcile the quantities.

## HTTP interface

| Task | Endpoint | Expected behavior |
| --- | --- | --- |
| Sign in | `POST /user/login` | A valid local account receives access and refresh cookies. |
| List goods types | `GET /good/alltypes` | A protected read. Before login it returns 401. With valid cookies it returns 201 and an array in `data`. |
| Inspect a supplier’s deliveries | `GET /supplyRecord/single/:supId` | Retrieves delivery records associated with the supplier ID. |
| Inspect stock | `GET /storage/all` | Returns inventory through the storage controller. |

For a read-only smoke test, run `curl -i http://localhost:8087/good/alltypes`. Against the bundled database, the same request in a signed-in session returned six stock types. The Express service expects requests from a separate browser client at `http://localhost:3000`. Session cookies are secure and HTTP-only.

The package has no automated test script. Use disposable local records for write testing. The repository contains historical environment settings and sample account data. The package manifest declares the ISC license. [Route definitions](api/routes) · [Package manifest](package.json)
