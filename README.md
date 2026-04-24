# Indie Invest

A modern investment research & portfolio tracking PWA powered by **Gemini 2.5 Flash** with **Google Search grounding** — no backend required.

## Features

- 📊 **Research any stock** — balance sheet, income statement, cash flow, key ratios, grounded in live web search
- 💼 **Portfolio tracker** — live quotes, P&L, weighted average cost
- ⭐ **Watchlist** — keep an eye on stocks you're following
- 📰 **News feed** — AI-summarized with sentiment tagging
- 💬 **Ask the analyst** — conversational Q&A on markets, sectors, companies
- 🖼️ **Real company logos** — fetched by domain via Logo.dev / Clearbit CDN
- 🔑 **5-key pool** — each function uses a dedicated Gemini key so no single account gets rate-limited
- 📱 **Installable PWA** — works offline (shell), add to home screen on iOS/Android
- 🔐 **Privacy-first** — all keys & data stored only in your browser's localStorage

## Key pool architecture

The app uses 5 independent Gemini API keys, one per function:

| Slot | Function | Used by |
|---|---|---|
| 1 | **Overview** | Research → Overview tab, Home dashboard |
| 2 | **Financials** | Research → Financials tab (balance sheet, cash flow) |
| 3 | **News** | Research → News tab |
| 4 | **Quotes** | Portfolio & Watchlist live price refresh |
| 5 | **Analyst** | Ask the Analyst chat |

If any slot hits a rate-limit (429), quota (403), or availability (503) error, the client automatically fails over to the next configured key. The app still works with just one key configured — it's just not load-balanced.

## Setup

```bash
npm install
npm run dev
```

Open http://localhost:5173, go to **Settings**, and either:
- Paste all 5 keys at once (one per line), or
- Fill the 5 slots individually

Get free keys at https://aistudio.google.com/apikey (sign in with each of your 5 Google accounts).

## Deploy to Netlify

1. Push this folder to a GitHub repo
2. Netlify → "Import from Git" → select the repo
3. `netlify.toml` handles build settings, SPA redirects, and PWA headers automatically
4. Deploy — add your keys on first load from Settings

Or drag-and-drop the `dist` folder (after `npm run build`).

## Architecture

- **Frontend**: Vite + React 18 + React Router
- **Styling**: Tailwind CSS, custom dark editorial design tokens
- **Motion**: Framer Motion
- **Charts**: Recharts
- **AI**: Gemini 2.5 Flash with `google_search` grounding
- **Logos**: Logo.dev (primary) → Clearbit (fallback) → deterministic ticker tile
- **Storage**: localStorage only
- **PWA**: vite-plugin-pwa (Workbox)

## Notes

- Gemini doesn't support `responseSchema` + `google_search` in one call, so we instruct the model to return JSON and parse with a balanced-brace extractor.
- Caching: quotes 5 min, overview 10 min, financials 24 h, news 15 min — reduces API burn.
- The app is for personal research only. Not investment advice.
