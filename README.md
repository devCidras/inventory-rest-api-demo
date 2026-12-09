<h1 align="center">📦 Inventory REST API</h1>

<p align="center">
  A small, self-contained REST API for a product catalog:<br>
  CRUD, search, CSV import/export and API-key auth, backed by a real SQL database.
</p>

<p align="center">
  <a href="https://inventory-rest-api-demo.onrender.com/"><b>🚀 Live demo</b></a> ·
  <a href="#run-it-yourself">Run it yourself</a> ·
  <a href="#example-requests">Example requests</a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?logo=sqlalchemy&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-8%20tests-0A9EDC?logo=pytest&logoColor=white">
</p>

<p align="center">
  <img src="sample-output/api-docs-screenshot.png" width="860" alt="Interactive Swagger UI of the Inventory API">
</p>

> [!TIP]
> **Try it in the browser:** open the [live demo](https://inventory-rest-api-demo.onrender.com/), click **Authorize** and enter `demo-key-123`. Every endpoint can be tried from there.
> It runs on a free tier, so the first load can take 30–50 seconds while the server wakes up.

## The problem

A business keeps its product and stock data in a spreadsheet, or in a system that other tools can't read or update. Every time a website, a dashboard or an internal script needs that data, someone exports a file by hand and emails it around, and it's out of date the moment it's sent.

## The solution

| | |
|---|---|
| 🧾 **Full CRUD** | Create, read, update and delete products |
| 🔎 **Search & filtering** | By name/SKU, category, or a `low_stock` flag that returns everything at or below its reorder level |
| 📥 **CSV bulk import** | Upload a spreadsheet to create or update many products at once. Existing SKUs are updated, new ones created, and bad rows are reported one by one instead of failing the whole batch |
| 📤 **CSV export** | Download the current catalog as CSV |
| ✅ **Same validation everywhere** | The same rules apply to `POST`, `PUT` and CSV import: no negative prices or blank names sneaking in through a file. `PUT` rejects an explicit `null` for a required field instead of letting it reach the database |
| 🔑 **API-key auth** | Every endpoint except `/health` requires an `X-API-Key` header |
| 📖 **Interactive docs** | Generated automatically at `/docs` (Swagger UI) and `/redoc`, so there are no separate docs to maintain |
| 🧪 **Automated tests** | `pytest` suite covering auth, CRUD, validation, CSV import/export and the low-stock filter |

## How it's built

```
app/
├── models.py    SQLAlchemy ORM model (Product)
├── schemas.py   Pydantic request/response schemas + validation
├── crud.py      Database operations (search, create, update, delete)
├── csv_io.py    CSV import/export, with row-by-row error reporting
├── auth.py      API-key dependency (X-API-Key header)
└── main.py      FastAPI routes wiring it all together
tests/           pytest suite, runs against an isolated in-memory database
```

SQLite is used for the demo. The same SQLAlchemy models work with MySQL or Postgres by changing one connection string.

## Run it yourself

```bash
python -m venv .venv
.venv\Scripts\activate        # or: source .venv/bin/activate
pip install -r requirements.txt

uvicorn app.main:app --reload --port 8000
```

Then open <http://127.0.0.1:8000/docs>, click **Authorize** and enter the demo key.

- **Demo API key:** `demo-key-123` (override it with the `API_KEY` environment variable).
- **No setup step:** the API seeds its own catalog on first startup if the database is empty. Running `seed_data.py` by hand is optional, which is also why it deploys to a host with an ephemeral disk as is.

### Example requests

<details>
<summary>Show <code>curl</code> examples</summary>

```bash
# List products (auth required)
curl -H "X-API-Key: demo-key-123" http://127.0.0.1:8000/products

# Create a product
curl -X POST http://127.0.0.1:8000/products \
  -H "X-API-Key: demo-key-123" -H "Content-Type: application/json" \
  -d '{"sku":"TST-001","name":"New Product","category":"Test","unit_price":19.90,"stock_qty":25,"reorder_level":10}'

# Bulk import from CSV
curl -X POST http://127.0.0.1:8000/products/import \
  -H "X-API-Key: demo-key-123" -F "file=@data/products_import_sample.csv;type=text/csv"

# Export the full catalog as CSV
curl -H "X-API-Key: demo-key-123" http://127.0.0.1:8000/products/export -o products.csv
```

</details>

### Deploying (e.g. Render free tier)

The repository includes a [`render.yaml`](render.yaml) blueprint. To set it up by hand:

| | |
|---|---|
| Build command | `pip install -r requirements.txt` |
| Start command | `uvicorn app.main:app --host 0.0.0.0 --port $PORT` |

## Tests

```bash
pytest
```

8 tests covering: auth required/rejected, the full CRUD lifecycle, duplicate SKU conflict (409), input validation (422), rejecting a `null` update, CSV import creating vs. updating vs. rejecting invalid rows, and the low-stock filter.

## Known limitation

Prices are stored as `float` for simplicity. For real financial work (invoicing, accounting exports) this would use `Decimal` end to end to avoid floating-point rounding on money. It's a deliberate scope cut for a demo, not an oversight.

## Adaptable to your data

This demo models a product catalog. The same pattern (SQL database, typed CRUD, search and filtering, CSV in/out, API-key or JWT auth, auto-generated docs) applies to orders, customers, bookings, or whatever your business's core data actually is.

---

<p align="center">
  <sub>Built by <a href="https://github.com/devCidras">Gonçalo Cidras</a> · Python · FastAPI · SQLAlchemy · SQLite · Pydantic · pytest</sub>
</p>
