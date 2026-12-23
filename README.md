# Bankier Street Bets

[![Status: complete](https://img.shields.io/badge/status-complete%2C%20not%20maintained-lightgrey)](#project-status)
[![Tests](https://github.com/110kc3/bankier-street-bets/actions/workflows/test.yml/badge.svg)](https://github.com/110kc3/bankier-street-bets/actions/workflows/test.yml)
[![Last data refresh](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2F110kc3.github.io%2Fbankier-street-bets%2Fdata%2Findex.json&query=%24.generatedAt&label=last%20data%20refresh&color=lightgrey)](#data-status)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Satirical **Buy / Hold / Sell** signal generator for Warsaw Stock Exchange (GPW) equities, driven by sentiment analysis of retail investor comments on the Bankier.pl forums.

> ⚠️ **Not investment advice.** This is a tongue-in-cheek experiment in measuring forum "hopium".

![Bankier Street Bets Screenshot](docs/screenshot.png)

## Data status

**Archive: when this was checked on 23 December 2026, the data ended on 1 December 2026.** Bankier.pl answers the
scraper with HTTP 403, and this project does not go around that block. The scheduled refresh is off, so the signals do
not describe today's forum. A manual refresh is still possible if access is permitted again.

The badge above reads the last refresh time from the published data. The site calculates its archive notice from the
newest stock date. The notice is hidden while that date is less than 14 hours old and returns when the data gets older.

## Highlights

- **Sentiment Engine:** Stem-based Polish lexicon scoring with inflection tolerance, slang detection, and community upvote weighting
- **Dynamic Window Escalation:** Automatically widens sampling windows for low-liquidity forum threads
- **Static Architecture:** Manually started GitHub Actions scraping pipeline publishing static JSON to a vintage tabloid-styled GitHub Pages frontend
- **Native Tests:** `node:test` suite (jsdom for the frontend) covering collector pagination, scoring heuristics, the data contract, and frontend rendering

## Project status

The project is feature-complete and **no longer actively developed**. The scraper depends on Bankier.pl's unofficial mobile endpoints and markup; if those change, the collector needs updating, and `tests/data-contract.test.js` stops a broken scrape from being committed. A stock keeps its old data when half or more of its threads cannot be read, and the data gate fails when more than half of the stocks have no comments. Sentiment is a heuristic lexicon, not an ML model.

## Quick Start

```bash
npm install
npm test
npm run lint
npm run serve
```

Visit `http://localhost:4173` (`serve` uses Python's `http.server`).

## Refreshing Data

```bash
# Refresh a single ticker:
node scripts/refresh-stock.js EUVIC 7 30 200

# Refresh all configured equities:
npm run refresh
```

## Documentation

- [Portfolio Audit (2026-11-07)](docs/REPO-AUDIT-2026-11-07.md)

## License

MIT — see [`LICENSE`](LICENSE).
