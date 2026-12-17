# PulsR web portal

A web store for AI tools, with products, a cart, user accounts and checkout from a Solana wallet (Phantom).
React and Tailwind on the front end, Express and PostgreSQL on the back end.

## Run it

Needs Node.js 20 and a PostgreSQL database.

```bash
npm install
export DATABASE_URL=postgres://user:password@localhost:5432/pulsr
npm run db:push   # creates the tables
npm run dev       # then open http://localhost:5000
```

Checkout uses Solana mainnet, so any payment you approve is real.

## Status

A prototype from winter 2024–25 that is no longer developed. `server/services/openai.ts` has a helper for an AI coding
assistant, but no server route uses it.
