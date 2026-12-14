# Supplier Management System API

This Express service keeps supplier deliveries and inventory in a MySQL database. When a manager records a delivery, the service looks up the supplier and stock type, adds a supply record, and updates the quantity on hand. The two writes share a database transaction.

![A signed-in client submits a delivery through Express. The database service writes the delivery and stock update in one MySQL transaction.](docs/images/supply-record-workflow.svg)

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

## Use the API

| Route family | Operations |
| --- | --- |
| `/user` and `/manager` | Sign in and out, manage accounts, read or update a manager profile |
| `/supplier` | Create, find, edit or remove suppliers |
| `/storage` and `/good` | Maintain stock types and quantities, list goods and their types |
| `/supplyRecord` | Record deliveries, list a supplier’s history, edit or remove records |

Sign in with `POST /user/login` using a local test account’s `email` and `password`. Keep the access and refresh cookies returned by the API for protected requests. The browser configuration expects the frontend at `http://localhost:3000` and sends secure, HTTP-only cookies. The browser client is a separate project.

For a delivery, `POST /supplyRecord/create` expects an existing supplier (`sup_ID`), an existing stock `type`, an `amount`, a `received_date` and the unit price under its original API spelling, `unit_prize`. A successful insert returns HTTP 201. [Route definitions](api/routes) · [Request validation](api/validation/user_inputs.js) · [Delivery controller](api/controllers/supplyRecord.js) · [Database writes](api/services/database/SupplyRecord.js)

## Verify a local setup

There is no automated test script in the package manifest. With the API running on its default port, this read-only check should return HTTP 401 before login.

```sh
curl -i http://localhost:8087/good/alltypes
```

After signing in, the same route with valid cookies returns available stock types in the `data` field. Treat this as a local demonstration with disposable accounts and records. The repository includes sample data and historical environment settings. [Package metadata](package.json)
