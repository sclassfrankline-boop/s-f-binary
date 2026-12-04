# SF BINARY

A mobile-friendly, static EUR/USD market research and **virtual trading demo**. This project is not a broker. It has no deposits, withdrawals, real-money trading, or guaranteed returns.

## Features

- Responsive dark green and black dashboard designed for Android-sized screens.
- Embedded TradingView EUR/USD 1-minute chart. TradingView and its data providers supply chart data; availability and delays vary.
- Optional Twelve Data connection for EUR/USD one-minute candles and quotes. The trend panel calculates a transparent EMA(9)/EMA(21) and RSI(14) heuristic. It is not a generative AI system or a validated prediction model.
- BUY/SELL/WAIT readout with a heuristic strength score. The score is **not** a probability of winning; signals are not guaranteed or financial advice.
- Local demo profile sign-in/registration, starting virtual balance of **KSh 10,000**, one-minute paper positions, reset control, and browser-local trade history.
- Paper positions can only be opened when a fresh provider quote is available. Their observed entry/exit prices determine their result. A correct demo position receives an 80% **virtual practice reward**; that mechanic is not a real product, payout, or offer.
- No fabricated fallback market prices or automatically generated wins.

## Run locally

You need a modern browser and Python 3 (or another static HTTP server).

1. Download or clone this repository.
2. Open a terminal in the project directory (the directory containing `index.html`).
3. Start a local server:

   ```bash
   python3 -m http.server 8000
   ```

   On Windows, `py -m http.server 8000` may be used instead.
4. On your computer, open <http://localhost:8000>. To test on an Android phone on the same Wi-Fi network, open `http://YOUR-COMPUTER-LAN-IP:8000` in the phone browser. Allow local network access in your firewall if prompted.
5. The TradingView chart loads from the internet. To enable the dashboard's market analysis and paper trades, select **Connect market analysis**, obtain a Twelve Data API key from <https://twelvedata.com/>, and add it in the data dialog. Check the provider's current API limits, plan, market-data availability/delay, and terms first. Internet access is required.
6. The optional profile can be registered from **Sign in**. It is stored only in that browser. A fresh quote is required before paper trading; completed practice trades and the virtual wallet are saved in local browser storage.

You can also host `index.html` on any static host that serves HTTPS. Opening the file directly with `file://` is not recommended: browser security features and API requests work most consistently over localhost or HTTPS.

## Data, account, and security notes

- TradingView's embedded chart is independent of the Twelve Data API connection; chart and analysis prices can differ because their feeds, timestamps, and delays may differ. The app identifies the source and does not invent market prices when the analysis feed is missing.
- The browser contacts Twelve Data directly. The API key is stored in local storage on your device and sent to Twelve Data for requests. Local storage is not a secure secrets vault; do not enter a production or paid key into a public/shared device. A production app should make provider requests through a secure server-side proxy, apply access controls, and review data licensing.
- Demo profiles and hashed demo passwords are local to one browser and are not server authentication. There is no password recovery or cross-device account sync. Do not reuse a real password.
- Virtual balance, history, and local profiles can be cleared by browser storage cleanup. **Reset demo wallet** restores KSh 10,000 and clears this device's trade history.
- Financial markets involve risk. This learning demo is not investment advice, does not recommend real transactions, and does not promise outcomes. Never treat a signal, confidence score, chart, or demo result as a guarantee.
