# 🐹 SqueekVision — Real-Time SqueekChain Dashboard

A sleek, real-time dashboard for monitoring the SqueekChain network — powered by Squeektoshi the hamster.

![SqueekVision](https://img.shields.io/badge/SqueekChain-Genesis%20Code-orange?style=flat-square)
![Status](https://img.shields.io/badge/status-live-brightgreen?style=flat-square)

## 🌟 Features

- **Live Squeektoshi Status** — See if the hamster is running on the WHEELY9000 right now, with real-time RPM, speed, and distance tracking
- **Block Progress Visualization** — Animated progress bar showing how close the next Squeek block is to completion
- **Token Economics** — Live $SQK minted, circulating supply, and max cap metrics
- **Settlement History** — Browsable settlement records with time-range filtering (Now / 24h / 7d)
- **Activity Chart** — Visual bar chart of hourly settlement activity over 24 hours
- **Contract Explorer** — Direct links to all deployed SqueekChain contracts on Sepolia Etherscan
- **Auto-Refresh** — Polls the API every 15 seconds for the freshest data
- **Responsive Design** — Looks great on desktop, tablet, and mobile

## 🔌 API Endpoints Used

| Endpoint | Purpose |
|----------|---------|
| `GET /v1/status` | Live wheel telemetry, block builder state, oracle & signer status |
| `GET /v1/economy/state` | Token supply, mining round, contract identities |
| `GET /v1/settlements?range={now\|24h\|7d}` | Settlement history, activity buckets |

All data is fetched from the public SqueekChain API at `https://api.squeekchain.com` — no API keys or authentication required.

## 🚀 Quick Start

No build tools, no dependencies, no server required. Just open the file:

```bash
# Option 1: Open directly in browser
open index.html

# Option 2: Serve locally
npx serve .
# or
python -m http.server 8000
```

## 🏗️ Technical Details

- **Zero dependencies** — Pure HTML, CSS, and vanilla JavaScript
- **Single file** — Everything in one `index.html` (< 15KB)
- **No build step** — Works directly in the browser
- **CORS-friendly** — SqueekChain API supports `Access-Control-Allow-Origin: *`
- **Error resilient** — Graceful error handling with user-friendly messages and auto-retry
- **Accessible** — Semantic HTML, proper contrast ratios, keyboard navigable

## 📂 Project Structure

```
squeekchain-dashboard/
├── index.html    # The entire dashboard (HTML + CSS + JS)
└── README.md     # This file
```

## 🎨 Design

- Dark theme optimized for extended viewing
- Accent colors inspired by the SqueekChain brand (orange → rust gradient)
- CSS-only animations (no JS animation libraries)
- Responsive grid layout adapting from 1 to 4 columns

## 📜 License

MIT — Built for the [SqueekChain Genesis Code](https://squeekchain.com/genesis/code) campaign.
