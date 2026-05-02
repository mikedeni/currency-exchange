# currency-exchange

A lightweight, dependency-free currency converter with live exchange rates for 200+ currencies, crypto, and precious metals.

![Preview](screenshot.png)

## Features

- Convert between 200+ currencies including cryptocurrencies and precious metals
- Live exchange rates with automatic fallback API
- Swap from/to currencies with a single click
- Displays the exchange rate and the date of the rate data
- Defaults to USD → THB
- No build step, no dependencies, no API key required

## Live Demo

[https://currency-exchange-lyart.vercel.app](https://currency-exchange-lyart.vercel.app)

## Usage

No installation required. Open `index.html` directly in your browser:

```bash
open index.html
```

Or visit the [live deployment](https://currency-exchange-lyart.vercel.app).

## API Reference

Exchange rates are sourced from [fawazahmed0/exchange-api](https://github.com/fawazahmed0/exchange-api) — a free, public API with no authentication required.

| | URL |
|---|---|
| Primary | `https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/{code}.json` |
| Fallback | `https://latest.currency-api.pages.dev/v1/currencies/{code}.json` |

The app tries the primary endpoint first and falls back to the secondary if the request fails.

## Tech Stack

- HTML, CSS, JavaScript — single `index.html` file
- [Tailwind CSS](https://tailwindcss.com) via CDN
- [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts
- [fawazahmed0/exchange-api](https://github.com/fawazahmed0/exchange-api) for exchange rate data
- Deployed on [Vercel](https://vercel.com)

## License

MIT © [mikedeni](https://github.com/mikedeni)
