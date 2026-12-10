# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System Demo with GitHub integration - Full-stack application with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database).

> ⚠️ **This repository and any fork you create are PUBLIC.** Do not commit credentials, internal hostnames, or private registry URLs. `client/.npmrc` pins the public npm registry and `client/package-lock.json` is gitignored to prevent locally-configured registries from leaking into commits — leave both in place.

## Critical Tool Usage Rules

### Subagents
Use the Task tool with these specialized subagents for appropriate tasks:

- **vue-expert**: Use for Vue 3 frontend features, UI components, styling, and client-side functionality
  - Examples: Creating components, fixing reactivity issues, performance optimization, complex state management
  - **MANDATORY RULE: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code to review quality and best practices
- **Explore**: Use for understanding codebase structure, searching for patterns, or answering questions about how components work
- **general-purpose**: Use for complex multi-step tasks or when other agents don't fit

### Skills
- **backend-api-test** skill: Use when writing or modifying tests in `tests/backend` directory with pytest and FastAPI TestClient

### MCP Tools
- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for ALL GitHub operations
  - Exception: Local branches only - use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Test against: `http://localhost:3000` (frontend), `http://localhost:8001` (API)

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI (port 8001)
- **Data**: JSON files in `server/data/` loaded via `server/mock_data.py`

## Commands

```bash
# Backend (first run creates server/.venv and installs deps)
cd server && uv run python main.py          # http://localhost:8001, docs at /docs

# Frontend (requires Node ^20.19 or >=22.12)
cd client && npm install && npm run dev     # http://localhost:3000
cd client && npm run build                  # production build -> client/dist/

# Backend tests: tests/ has no pyproject of its own, so borrow the server's venv
cd tests && uv run --project ../server pytest
cd tests && uv run --project ../server pytest backend/test_inventory.py::TestInventoryEndpoints::test_get_all_inventory
```

`scripts/start.sh` / `scripts/stop.sh` (and the `/start`, `/stop` skills) start and stop both servers. There are no frontend tests and no linter configured.

## Architecture

**Backend**: everything lives in `server/main.py` — Pydantic models, two shared filter helpers, and all routes. `server/mock_data.py` loads every `server/data/*.json` file into module-level lists once at import time; endpoints filter these in memory, so JSON edits need a server restart. `server/generate_data.py` regenerates the JSON data.
- `apply_filters()` handles warehouse (exact match), category and status (case-insensitive); the value `'all'` or missing means no filter.
- `filter_by_month()` matches by substring on `order_date`, accepting either `YYYY-MM` or `Q1-2025`..`Q4-2025` via the hardcoded `QUARTER_MAP` (2025 only).
- `/api/backlog` computes `has_purchase_order` by joining against `purchase_orders.json`.
- `/api/reports/quarterly` and `/api/reports/monthly-trends` aggregate orders for the Reports view.

**Frontend**: `client/src/main.js` defines the routes (Dashboard, Inventory, Orders, Demand, Spending, Reports); `App.vue` holds the nav, `FilterBar`, and global styles. Cross-view state lives in module-level refs inside composables (singleton pattern), so every component calling the composable shares the same state:
- `useFilters.js` — the 4 global filters (Time Period, Warehouse, Category, Order Status). `getCurrentFilters()` maps `selectedLocation` → `warehouse` and `selectedPeriod` → `month` for the API. Views `watch` these refs and re-fetch.
- `useI18n.js` + `locales/en.js`, `locales/ja.js` — all UI strings go through `t('key')`; add new keys to both locale files.
- `useAuth.js` — mock profile state for `ProfileMenu`.

**Data Flow**: Vue filters → `client/src/api.js` (drops `'all'` values from query params, hardcoded base URL `http://localhost:8001/api`) → FastAPI in-memory filtering → Pydantic `response_model` validation → refs in views → computed properties for derived/chart data.
**Reactivity**: Raw data in refs (`allOrders`, `inventoryItems`), derived data in computed properties

## API Endpoints
- `GET /api/inventory`, `/api/inventory/{id}` - Filters: warehouse, category
- `GET /api/orders`, `/api/orders/{id}` - Filters: warehouse, category, status, month
- `GET /api/dashboard/summary` - All filters
- `GET /api/demand`, `/api/backlog` - No filters
- `GET /api/spending/*` - Summary, monthly, categories, transactions
- `GET /api/reports/quarterly`, `/api/reports/monthly-trends` - No filters

## Common Issues
1. Use unique keys in v-for (not `index`) - use `sku`, `month`, etc.
2. Validate dates before `.getMonth()` calls
3. Update Pydantic models when changing JSON data structure
4. Inventory filters don't support month (no time dimension)
5. Revenue goals (`Dashboard.vue`): $800K/month single, $9.6M YTD all months
6. `views/Backlog.vue` exists but is not registered in the router; `CreatePurchaseOrderRequest` in `main.py` has no endpoint using it yet
7. `tests/README.md` mentions `test_orders.py` and 51 tests — that file doesn't exist; the suite currently has 40 tests

## File Locations
- Views: `client/src/views/*.vue`
- API Client: `client/src/api.js`
- Backend: `server/main.py`, `server/mock_data.py`
- Data: `server/data/*.json`
- Styles: `client/src/App.vue`
- Sub-guides: `client/CLAUDE.md` (Vue conventions), `server/CLAUDE.md` (FastAPI conventions)

## Code Conventions
- Always document non-obvious logic changes with comments

## Design System
- Colors: Slate/gray (#0f172a, #64748b, #e2e8f0)
- Status: green/blue/yellow/red
- Charts: Custom SVG, CSS Grid for layouts
- No emojis in UI
