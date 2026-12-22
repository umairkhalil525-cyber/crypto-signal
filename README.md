# Nexa Signals — Crypto Market Intelligence UI

A responsive Next.js dashboard starter based on the supplied platform specification.

## Run locally
1. Install Node.js 20.9+.
2. Run `npm install`.
3. Run `npm run dev`.
4. Open http://localhost:3000.

## Important implementation status
This package is a frontend starter, not the complete production platform. The market figures, sentiment values, chart series and signal rows are explicitly illustrative preview data. No live exchange feeds, authentication, database, payments, subscriptions, notifications, admin APIs, APK storage, or signal execution engine are connected yet. Do not use the displayed values to trade.

## Next production steps
- Add FastAPI/NestJS services, PostgreSQL migrations and Redis.
- Connect exchange adapters and validate freshness before displaying live prices.
- Implement and independently test the strategy, lifecycle and backtesting engines.
- Add server-side auth/RBAC, payment webhooks and notification queues.
- Add object storage and APK verification/scanning.
- Configure secrets, HTTPS, backups, monitoring and deployment.
