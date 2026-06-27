# AM Pro Chart Analyser

AI-style multi-market chart analysis dashboard for Indian markets, crypto and forex with:

- Screenshot upload / Vision Mode UI
- TradingView live chart embeds
- AI-style chart analysis API
- Saved analysis logs in PostgreSQL via Drizzle ORM
- Signal scanner and backtester UI
- Public market chat

## Local Development

```bash
npm install
npx drizzle-kit push
npm run dev
```

## Environment Variables

Create `.env` locally or add environment variable in Vercel:

```bash
DATABASE_URL=postgresql://...
```

## Permanent Deployment

Use Vercel for the Next.js app and Neon/Supabase for PostgreSQL.

This project includes `vercel.json` so Vercel runs:

```bash
npx drizzle-kit push && npm run build
```

That applies the Drizzle schema before building.

See `DEPLOY-MARATHI-GUIDE.md` for Marathi step-by-step instructions.

## Risk Note

This application is for educational and simulation purposes. Trading involves risk and no strategy can guarantee profit.
