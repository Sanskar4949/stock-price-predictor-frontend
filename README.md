# Stock Price Predictor — Frontend

A lightweight, single-page vanilla JavaScript UI for the [Stock Price Predictor API](https://github.com/Sanskar4949/stock-price-predictor-backend).

**Live demo:** https://stock-price-predictor-vercel.app
**Backend repo:** https://github.com/Sanskar4949/stock-price-predictor-backend

---

## What it does

A single HTML page where a user can either:
1. Type a stock symbol (e.g. `AAPL`, `TSLA`, `INFY.NS`) — the page fetches the last 60 closing prices from the backend automatically, or
2. Paste in 60+ comma-separated historical closing prices manually

Either way, it calls the backend's `/predict` endpoint and displays the predicted next closing price.

## Tech stack

Plain **HTML, CSS, and vanilla JavaScript** — no framework. Chosen deliberately: this is a single form + single result card, so a framework like React would add build tooling overhead without any real benefit here. (Framework experience is demonstrated in other projects — this one is intentionally minimal.)

Deployed as a static site on **Vercel**.

## How it talks to the backend

```js
const BACKEND_URL = "https://stock-price-predictor-api.onrender.com";
```

- If a symbol is entered → `GET {BACKEND_URL}/prices/{symbol}` to fetch recent prices
- Always → `POST {BACKEND_URL}/predict` with the price array, to get the prediction

## Running locally

No build step needed — it's a static file.

```bash
git clone https://github.com/Sanskar4949/stock-price-predictor-frontend
cd stock-price-predictor-frontend
# just open index.html in a browser, or serve it:
python -m http.server 5500
```

Then visit `http://localhost:5500`.

> Note: the page currently points at the live Render backend URL. To test against a local backend instead, change `BACKEND_URL` in the `<script>` tag to `http://127.0.0.1:8000`.

## Known limitations

- No loading/error UI states beyond simple text swaps — a production version would use proper loading spinners and error banners.
- No input validation feedback beyond a basic length check on manual price entry.
- Backend URL is hardcoded rather than environment-configured.

## Possible improvements

- Add a price chart (e.g. using Chart.js) to visualize the input sequence alongside the prediction
- Environment-based config for backend URL (dev vs. prod)
- Basic accessibility pass (labels, ARIA attributes, focus states)
