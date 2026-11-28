# Mandi-Sync

A Next.js/PostGIS market-comparison prototype for ranking nearby agricultural markets by estimated sale revenue minus transport cost. A separate Python pipeline reads Agmarknet data, cleans records, creates Prophet forecasts, and writes to Supabase.

## Implementation

- `lib/analytics/arbitrage.ts`: nearby-market lookup, forecast preference with latest-observation fallback, transport-cost subtraction, and ranking.
- `lib/geo/routing.ts`: OpenRouteService road-distance calls.
- `app/actions/arbitrage.ts`: validated server-action entry point; current commodity choices are Onion, Tomato, and Potato.
- `data_pipeline/sync_mandi_data.py`: ingestion, cleaning, forecasting, coordinate lookup, and database upserts.
- `supabase/migrations`: PostgreSQL/PostGIS schema and separate demo seed data.

The variable named `netProfit` is calculated as gross revenue minus transport cost. It does not account for every farming/transaction cost and should be described as a comparison estimate, not guaranteed take-home profit. Forecast accuracy and live data freshness have not been established by a checked-in evaluation.

## Local setup

Use Node.js 20.9+ and npm. Run `npm ci`, copy `.env.example` to `.env.local`, configure a development Supabase database, apply the schema migration, and run `npm run dev`. Apply demo seed data only to a disposable database. The repository does not include a complete local Supabase CLI configuration.

Web configuration names: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `OPENROUTESERVICE_API_KEY`, and optional `DEFAULT_RADIUS_KM`. Python ingestion separately requires `DATA_GOV_API_KEY`, `SUPABASE_URL`, and `SUPABASE_SERVICE_ROLE_KEY`; install its dependencies from `data_pipeline/requirements.txt`. Elevated ingestion credentials must stay out of the browser.

## Status and checks

Implemented prototype; no verified deployment URL or automated test suite was found. `npm run lint` and `npm run build` are available, but were not run in this documentation review. No provider calls or database writes were performed. Validate input units, missing prices, routing failures, forecast quality, and stale records before relying on the rankings.
