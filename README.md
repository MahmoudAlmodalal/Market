# Souqi · سوقي

Souqi is a bilingual marketplace prototype for goods made by local artisans, home kitchens, and small businesses. The Arabic and English storefronts let visitors explore categories, browse products, and try a sample shopping flow.

## Preview the storefront

The Next.js frontend uses sample data for the preview. It does not require a running API, accept real payments, or place real orders.

```sh
npm ci
npm run dev
```

Open [the Arabic storefront](http://localhost:3000/ar) or [the English storefront](http://localhost:3000/en). Run `npm run build` to verify the production build.

## Backend and documentation

The separate Django 5 and Django REST Framework API lives in [`api/`](api/). To start it for local development, copy `.env.example` to `.env`, set a development-only `SECRET_KEY`, then run `docker compose up --build`. The API container applies migrations and collects static files before starting.

See the [product requirements](SRS.md), [API specification](API.md), [database design](DB_DESIGN.md), and [implementation plan](PLAN.md).
