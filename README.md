# Inventory Management

Inventory management system with a customer-facing shop: products and stock, QR codes, orders and checkout (Stripe), shipping (EasyParcel), accounting reports, ML sales forecasts, an AI chatbot (Gemini) and scheduled email reports.

## Stack

- **Client:** React + TypeScript, Vite, Tailwind, shadcn/ui, TanStack Query, wouter (`client/`)
- **Server:** Express + TypeScript (`server/`), Firebase Firestore and Firebase Auth via `firebase-admin`
- **Shared types:** `shared/schema.ts`
- **Production:** Vercel. Static client from `dist/public`, API served by the serverless function `api/index.js`

## Getting started

```bash
npm install
cp .env.example .env   # fill in values
npm run dev            # API + client on http://localhost:5000
```

For local development the server can also read a `firebase-key.json` service-account file in the project root (gitignored).

## Scripts

| Script          | What it does                                      |
| --------------- | ------------------------------------------------- |
| `npm run dev`   | Start the dev server with Vite middleware         |
| `npm run build` | Build the client to `dist/public` and server to `dist/server` |
| `npm start`     | Run the built server                              |
| `npm run check` | Type-check with `tsc`                             |

## Layout

```
api/        Vercel serverless API (production)
client/     React app
server/     Express API used in development / npm start
shared/     Types and schemas shared by client and server
scripts/    One-off maintenance, data import and test scripts
docs/       Setup and feature guides (docs/archive holds old fix notes)
```

> Note: `api/index.js` (production) and `server/routes.ts` (dev) implement the same API separately, so API changes must be made in both.
