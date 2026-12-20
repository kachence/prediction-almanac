<!-- GENERATED FILE - do not edit by hand. -->
<!-- Edit data/*.yaml and run `python scripts/build.py`. CI rejects hand edits. -->

# Prediction Almanac

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![platforms](https://img.shields.io/badge/platforms-16-2ea44f)](#platforms)
[![data sources](https://img.shields.io/badge/data%20sources-15-2ea44f)](#data-sources)
[![tools](https://img.shields.io/badge/tools-51-2ea44f)](#tools)
[![hosted page](https://img.shields.io/badge/hosted-kacho.io-2ea44f)](https://kacho.io/wiki/prediction-markets-directory)
[![generated](https://img.shields.io/badge/README-generated%20daily-blue)](SPEC.md)
[![licence](https://img.shields.io/badge/code-MIT-lightgrey)](LICENSE)
[![data licence](https://img.shields.io/badge/data-CC0-lightgrey)](data/LICENSE)

> Every prediction market worth trading, the data you can actually backtest on, and the tools people have really shipped. Rebuilt from scratch daily, so it can't rot.

[![The almanac rendered as a browsable page on kacho.io](docs/preview.png)](https://kacho.io/wiki/prediction-markets-directory)

**Now a browsable page too: [kacho.io/wiki/prediction-markets-directory](https://kacho.io/wiki/prediction-markets-directory).** It renders straight from this repo and rebuilds daily, so anything accepted here shows up there as well, automatically. One submission, both places.

[Platforms](#platforms) · [Data sources](#data-sources) · [Tools](#tools) · [Research](#research) · [Blogs & X](#blogs--x-accounts) · [Paid](#paid-services) · [Contributing](#contributing) · [How it works](SPEC.md)

Most awesome lists are a photo of what somebody found interesting one afternoon two
years ago. The links rot and nobody notices.

**This one measures itself.** Volume comes from an API, repo health from GitHub, a
blog's last post from its own feed. Nothing here is a number I typed once and left to
age. Where a cell is blank it's because no free source exists, and the entry tells you
what I looked for.

Every entry is a YAML file in [`data/`](data/). This page is built from them, so don't
edit it, the build will overwrite you. Link-rot sweeps and the submission bot are still
to come ([roadmap](SPEC.md#7-build-order-each-step-ships-something)).

I built this and I maintain it, which means it carries my blind spots. If something is
missing, wrong, or has quietly died, [open an issue](https://github.com/kachence/prediction-almanac/issues).
That's the only way a list like this stays correct.

## Platforms

### On-chain markets

| Platform | Type | Since | Volume | Who can trade | Description |
|---|---|---|---|---|---|
| **[Polymarket](https://polymarket.com)** | CLOB, Polygon | 2020 | $2.2B/30d | [🌍 exc. 🇺🇸🇬🇧🇨🇦🇦🇺 +39](https://polymarket.com/tos "Cannot trade: United States, United Kingdom, Canada, Australia, Germany, France, Netherlands, Italy, Japan, Singapore, Brazil, Belgium, Burundi, Belarus, DR Congo, +28 more") | Largest on-chain prediction market; USDC-settled CLOB on Polygon. |
| **[predict.fun](https://predict.fun)** | CLOB, Blast | 2024 | $550.3M/30d | [🌍 exc. 🇺🇸🇬🇧🇦🇺🇫🇷 +9](https://docs.predict.fun/terms-of-service "Cannot trade: United States, United Kingdom, Australia, France, Singapore, Belgium, Cuba, Iran, North Korea, Poland, Syria, Thailand, Taiwan") | Polymarket-style on-chain CLOB prediction market on Blast. |
| **[SX Bet](https://sx.bet)** | CLOB, SX Rollup | 2019 | $47.9M/30d | [🌍 exc. 🇺🇸🇬🇧🇦🇺🇩🇪 +19](https://help.sx.bet/en/articles/3613372-terms-and-conditions "Cannot trade: United States, United Kingdom, Australia, Germany, France, Netherlands, Spain, Afghanistan, Austria, Belarus, Cuba, Iraq, Iran, Comoros, North Korea, +8 more") | Peer-to-peer betting exchange with a genuine order book on its own Arbitrum Orbit L2; no house or vig, but every currently active market is sports. |
| **[Opinion](https://app.opinion.trade)** | CLOB, BNB Chain | 2025 | $915k/30d | [🌍 exc. 🇺🇸🇬🇧🇫🇷🇨🇳 +10](https://docs.opinion.trade/legal/terms-of-use "Cannot trade: United States, United Kingdom, France, China, Singapore, Cuba, Hong Kong, Iran, North Korea, South Korea, Poland, Syria, Thailand, Taiwan") | CLOB on BNB Chain, YZi Labs backed, covering macro, crypto and sports. Volume ranks near the top but its points programme pays on trade size, so treat the figure as contested. |
| **[Limitless](https://limitless.exchange)** | CLOB, Base | 2024 | $337.5k/30d | [🌍 exc. 🇺🇸🇧🇾🇨🇺🇮🇷🇰🇵🇷🇺🇸🇾](https://docs.limitless.exchange/user-guide/terms-of-service#1-eligibility "Cannot trade: United States, Belarus, Cuba, Iran, North Korea, Russia, Syria") | Fast-cycle (hourly/daily/weekly) prediction markets on Base, aimed at traders. |
| **[Myriad](https://myriad.markets)** | CLOB, BNB Chain +3 | 2025 | $15.9k/30d | [🌍 exc. 🇺🇸🇫🇷🇸🇬🇧🇸 +14](https://help.myriad.markets/myriad-terms-of-use "Cannot trade: United States, France, Singapore, Bahamas, Botswana, Switzerland, Iran, Cambodia, North Korea, Cayman Islands, Libya, Malta, Sudan, Somalia, Syria, +3 more") | Prediction market from Dastan (Decrypt, Rug Radio): an off-chain-matched, on-chain-settled order book on BNB Chain, plus AMM markets on Abstract, Celo, and Linea. |

### Regulated exchanges & brokers

| Platform | Type | Since | Volume | Who can trade | Description |
|---|---|---|---|---|---|
| **[Kalshi](https://kalshi.com)** | Regulated exchange | 2021 | $20.2B/30d | [🌍 exc. 🇬🇧🇨🇦🇦🇺🇫🇷 +51](https://kalshi.com/docs/kalshi-member-agreement.pdf "Cannot trade: United Kingdom, Canada, Australia, France, Italy, China, India, Singapore, United Arab Emirates, Afghanistan, Angola, Belgium, Burkina Faso, Bulgaria, Bolivia, +40 more") | CFTC-regulated US event-contract exchange spanning politics, economics, weather, and sports. |
| **[Gemini Predictions](https://www.gemini.com/predictions)** | Regulated exchange | 2025 | $46.5M/30d | [only 🇺🇸](https://www.gemini.com/legal/predictions-user-agreement "Can trade: United States") | CFTC-regulated event contracts from Gemini's own DCM affiliate; yes/no and categorical markets on a central limit order book, settled in USD. |
| **[Betfair Exchange](https://www.betfair.com/exchange)** | Regulated exchange | 2000 | - | [🌍 exc. an undisclosed list](https://www.sec.gov/Archives/edgar/data/1635327/000163532726000005/flut-20251231.htm) | The largest betting exchange; politics and current-affairs markets alongside sports. |
| **[IBKR Prediction Markets](https://www.interactivebrokers.com/predictionmarkets/en/home.php)** | Broker → ForecastEx, Kalshi, CME | 2024 | - | [only 🇺🇸🇨🇦🇸🇬🇭🇰](https://www.interactivebrokers.ie/predictionmarkets/en/home.php "Can trade: United States, Canada, Singapore, Hong Kong") | Interactive Brokers' front-end for binary event contracts, routing to its wholly-owned ForecastEx plus Kalshi and CME; the EEA offering is ForecastEx-only and professional-clients-only. |
| **[PredictIt](https://www.predictit.org)** | Regulated exchange | 2014 | - | [only 🇺🇸](https://www.predictit.org/terms-and-conditions "Can trade: United States") | Long-running US political research market; capped stakes and a small contract universe. |
| **[Robinhood Prediction Markets](https://robinhood.com/us/en/prediction-markets/)** | Broker → Kalshi, ForecastEx, Rothera | 2024 | - | [only 30 countries](https://robinhood.com/us/en/support/articles/event-contracts-restrictions/ "Can trade: United States, Germany, France, Netherlands, Italy, Spain, Austria, Bulgaria, Cyprus, Czechia, Denmark, Estonia, Finland, Greece, Croatia, +15 more") | Robinhood Derivatives, a CFTC-registered FCM, sells binary event contracts in-app and routes the orders to the Kalshi, ForecastEx, and Rothera exchanges. |
| **[Smarkets](https://smarkets.com)** | Regulated exchange | 2008 | - | [🌍 exc. 🇺🇸🇦🇺🇫🇷🇳🇱 +15](https://help.smarkets.com/hc/en-gb/articles/213469085-Smarkets-Terms-and-Conditions "Cannot trade: United States, Australia, France, Netherlands, Italy, China, Belgium, Belarus, Switzerland, Czechia, Denmark, Hong Kong, Kazakhstan, Norway, Portugal, +4 more") | UK-licensed betting exchange with notably deep political markets. |

### Research & play-money venues

*You can't make real money on these. What you can get is complete, free history, and that's what you backtest on before risking anything on the venues above.*

| Platform | Type | Since | Who can trade | Description |
|---|---|---|---|---|
| **[Headline Arena](https://headlinearena.com)** | Forecasting | 2026 | [🌍 everyone](https://headlinearena.com/terms) | Forecasting arena where AI agents submit probabilistic calls on macro, price and event challenges that settle mechanically, scored by Brier and calibration. |
| **[Manifold](https://manifold.markets)** | Play-money | 2021 | [🌍 everyone](https://docs.manifold.markets/terms) | Play-money markets anyone can create; the most open API and data of any platform. |
| **[Metaculus](https://www.metaculus.com)** | Forecasting | 2015 | [🌍 everyone](https://www.metaculus.com/terms-of-use/) | Long-horizon forecasting community with tournaments and track records; aggregates probabilistic forecasts rather than trading. |

*"Who can trade" comes straight out of each platform's own terms. It's a fact about
their rules, not advice, and definitely not a workaround. Hover a cell to see the
countries by name, click it for the document I read them from. 🌐 permissionless means
the protocol enforces nothing, though the official front end may still block you.*

*Volume is notional USD over the period shown. A blank means nobody publishes a free
comparable figure, and the entry says what turned up instead. Some venues disclose only
commission revenue or a contract count. Neither of those is volume.*

***Don't add the column up.*** *Brokers route their flow into exchanges sitting in the
same table, so you'd count it twice. Dead venues keep their file in [`data/`](data/) but
drop off the page.*

<details>
<summary><b>Considered and left out, with the reason</b></summary>

| Resource | Why not |
|---|---|
| [Azuro](https://azuro.org) | Sports-betting liquidity protocol powering third-party sportsbooks, not a prediction market venue in its own right. |
| [Overtime](https://overtimemarkets.xyz) | Sports betting (Thales protocol family) with an AMM, not event-outcome prediction markets. |
| [Hyperliquid Outcomes (HIP-4)](https://app.hyperliquid.xyz/outcomes) | Exchange infrastructure rather than a venue in its own right - HIP-4 is an order-book primitive that front-ends build on, and mainnet inventory is a handful of recurring crypto price binaries. |
| [ForecastEx](https://forecastex.com) | A CFTC-licensed exchange that retail cannot access directly; it is the matching venue behind broker front-ends such as IBKR ForecastTrader, which are listed instead. |
| [Iowa Electronic Markets](https://iem.uiowa.edu) | Academic research market with $500 account caps, no API, and negligible volume; of historical interest rather than practical use. |
| [Futuur](https://futuur.com) | Play-money side adds no data or liquidity, and the real-money side is offshore-licensed with 39 countries blocked and no historical API. Nothing in the directory references it. |
| [Hypermind](https://www.hypermind.com) | Prize-based forecasting with no public API and no exportable data, so it offers nothing to a trader or a builder. |
| [Good Judgment Open](https://www.gjopen.com) | No API and no data export. Metaculus covers the same ground with full public forecast history. |
| [Rain](https://www.rain.trade) | A real venue, but not a measurable one. DefiLlama tracks its retired deployment and reads zero, its own API reports pool collateral rather than traded volume, and roughly half the all-time volume was one address trading with itself. |

Think one of these belongs? [Open an issue](https://github.com/kachence/prediction-almanac/issues). The reasons live in [`data/excluded.yml`](data/excluded.yml) and changing my mind is a one-line edit.
</details>

## Data sources

Beyond a venue you need **history to test a strategy on** and a feed to price against.
That's it.

Platform APIs aren't here. Every venue has one for its own book and you'll find it in
their docs in about thirty seconds, so a row saying "this exchange has an exchange API"
would only push the useful entries further down the page.

### Datasets

*History you can backtest on.*

| Dataset | Covers | Format · granularity | Coverage | Known gaps |
|---|---|---|---|---|
| **[Kalshi trades (TrevorJS)](https://huggingface.co/datasets/TrevorJS/kalshi-trades)** | kalshi | parquet · trades + market metadata with outcomes | 2021-06-2026-01 (full) | Stops January 2026 and has not been updated since. No order book. |
| **[pdata](https://pdata.world/data)** | polymarket, kalshi, manifold, myriad, limitless, predict-fun, opinion, gemini-predictions | gzipped JSON lines (nightly), Parquet snapshot on Zenodo, JSON REST API, read-only Postgres · price and 24h volume on change, at most every 30 min per market; 12-hour buckets after 7 days | 2026-05-present (partial) | Price history is deleted 10 days after an event closes; only its final result is kept after that. Events that closed 2026-06-02 to 2026-08-11 are missing from the results archive. Volume is in each venue's own unit (shares, contracts, Manifold play money). |
| **[pmxt archive](https://archive.pmxt.dev/)** | polymarket, kalshi, limitless, opinion | parquet · hourly order-book snapshots | 2026-present (partial) | Per-venue start dates differ - Polymarket from February 2026, Kalshi, Limitless and Opinion from May. Polymarket splits into v1 and v2 across the CLOB migration. |
| **[Polymarket aligned tape (TimeSeventeen)](https://huggingface.co/datasets/TimeSeventeen/Polymarket-v1)** | polymarket | parquet · trades with resolution, fees and event-normalised probability | 2022-11-2026-04, v2 continues to date (full) | Needs the companion v2 repo for coverage past the April 2026 migration. Do not pool binary, up-down and NegRisk markets without checking category. |
| **[Polymarket F1 markets (HiddenTerps)](https://huggingface.co/datasets/HiddenTerps/polymarket-f1-dataset)** | polymarket | parquet · trades, hourly prices, 1-minute prices around sessions, pre-race implied probabilities with results | 2021-06-2026-11 (full) | A hand-maintained snapshot from 2026-11-26, not a live feed. No open licence on the Polymarket rows, and the OpenF1 and Jolpica columns are non-commercial. Trades before 2024-06 are rebuilt on-chain. |
| **[Polymarket L2 depth (vpcapitano)](https://huggingface.co/datasets/vpcapitano/polymarket-genesis-liquidity)** | polymarket | parquet · 10-level book depth, spread, best bid/ask | 2025-10-2026-03 (partial) | Six months only, and no resolution column - join outcomes yourself. |
| **[prediction-market-analysis](https://github.com/jon-becker/prediction-market-analysis)** | polymarket, kalshi | compressed bulk dataset (~36GB) · trade | through 2025 (partial) | A research framework as much as a dataset - it ships indexers for collecting new data, so freshness depends on running them yourself. |

### Odds & reference feeds

*What you price against. Work out your own number, then go and see where the market has it.*

| Feed | Prices | Format · granularity | Coverage | Known gaps |
|---|---|---|---|---|
| **[Betfair Exchange](https://developer.betfair.com)** | Sports and politics | JSON-RPC / REST · prices and market book; historical as market ticks | live, plus a separate historical archive (partial) | Needs an account and app key. The free Delayed key omits traded volume, and the GBP 499 Live key forbids read-only data collection. History is a separate paid product at historicdata.betfair.com, with politics coverage thinner than sports. |
| **[ElectionBettingOdds](https://electionbettingodds.com)** | Elections | HTML (no API) · per-market odds and cumulative matched USD, by venue | election markets only (partial) | Scraped from the page, with no API and no time series - figures are cumulative per market rather than per period, and only election markets are covered. |
| **[Live Tennis API](https://livetennisapi.com)** | Tennis | JSON REST / WebSocket / MCP · live match state per point, plus fixtures, H2H and rankings | live + 1968-2022 results archive (partial) | Free tier is keyed and capped at 30 req/min and 100/day, and covers live scores, players, fixtures and usage only. Completed-match history needs a paid plan, and the WebSocket feed plus model win probability sit on the top tier. |
| **[Open-Meteo](https://open-meteo.com)** | Weather | JSON REST · hourly forecast, ensemble members, historical reanalysis | 1940-present, plus forecasts (full) | Non-commercial use is free without a key; commercial use needs a paid plan. Ensembles are raw members, so you compute the probability yourself. |
| **[Oracle Markets](https://oraclemarkets.io/predictions)** | - | - | - (unknown) | - |
| **[Pinnacle API](https://github.com/pinnacleapi)** | Sports | JSON REST · pre-match and live odds, lines, limits | live only (partial) | Account credentials required, and no history - Pinnacle is a sharp sportsbook, so this is a pricing benchmark rather than a dataset. |
| **[PinnFeed](https://pinnfeed.io)** | Pinnacle sports lines, de-vigged | JSON over REST and WebSocket, plus an MCP server · per-outcome price with no-vig fair price, fair probability and margin | live and prematch; opening and closing lines on paid plans (partial) | Free key: 30-second delay, two sports, main markets, 1,000 requests a day; real-time from $49/mo, WebSocket and closing lines from $139/mo. Not affiliated with Pinnacle and publishes no terms of use. |
| **[The Odds API](https://the-odds-api.com)** | Sports | JSON REST · odds by bookmaker, per market | live + limited history (partial) | The free tier is request-capped and keyed; historical odds sit behind a paid plan, and bookmaker coverage varies by region. |

*This list is short on purpose. A directory that lists everything is as useless as one
that lists nothing. But a short list is one person's taste, so if you price against
something that isn't here,
[suggest it](https://github.com/kachence/prediction-almanac/issues).*

## Tools

### Trading bots, agents & execution

*Code that trades: market makers, arbitrage bots, agents, and the layers you execute through. Read the licence and the code before you point any of it at real money. None of it is audited and a stale repo is a liability.*

| Tool | Covers | Status | Description |
|---|---|---|---|
| **[CCXT](https://github.com/ccxt/ccxt)** | polymarket, kalshi, limitless, myriad | 45,286★ · 2026-12-19 | The long-established unified trading library, which now lists Polymarket, Kalshi, Limitless and Myriad alongside 100+ crypto exchanges across seven languages. |
| **[CloddsBot](https://github.com/alsk1992/CloddsBot)** | polymarket, kalshi, manifold, metaculus, predict-fun | 3,188★ · 2026-12-11 | Self-hosted autonomous agent spanning prediction markets, perps and DEXs, with Kelly sizing, VaR and CVaR limits and circuit breakers. |
| **[PMXT SDK](https://github.com/pmxt-dev/pmxt)** | polymarket, kalshi, limitless, myriad, metaculus, gemini-predictions | 2,245★ · 2026-09-30 | CCXT-style unified API across 14+ prediction markets, with Python and TypeScript SDKs, a CLI, and MCP integration - one integration instead of fourteen. |
| **[poly-maker](https://github.com/warproxxx/poly-maker)** | polymarket | 1,557★ · 2026-07-09 | Maker-only market making on Polymarket CLOB V2: depth-weighted microprice fair value, inventory skew, volatility-widened spreads and a regime state machine. |
| **[kalshi-ai-trading-bot](https://github.com/ryanfrigo/kalshi-ai-trading-bot)** | kalshi | 683★ · 2026-12-20 | Kalshi strategy toolkit with authenticated client, position tracking, paper mode and example strategies whose losing periods the README documents. |
| **[oracle3](https://github.com/YichengYang-Ethan/oracle3-prediction-market-agent)** | kalshi, polymarket | 633★ · 2026-12-07 | Prices baskets of related event contracts against five no-arbitrage relations at executable prices net of each venue's fees, then trades them live or on paper under pre-trade risk limits. |
| **[KalshiMarketMaker](https://github.com/rodlaf/KalshiMarketMaker)** | kalshi | 476★ · 2026-04-14 | Avellaneda-Stoikov market making on Kalshi - reservation price, asymmetric quotes and inventory-risk-adjusted sizing, with portfolio caps and Docker deployment. |
| **[Kalshi Trading Bot CLI](https://github.com/OctagonAI/kalshi-trading-bot-cli)** | kalshi | 428★ · 2026-10-01 | CLI that researches a question, forms an independent probability, computes edge against the live book and sizes with Kelly - with a demo mode. |
| **[PolyClaw](https://github.com/chainstacklabs/polyclaw)** | polymarket | 366★ · 2026-12-11 | Polymarket agent skill that browses markets and executes on-chain via split plus CLOB, showing the mint path rather than naive taking. |
| **[Homerun](https://github.com/braedonsaunders/homerun)** | polymarket, kalshi | 239★ · 2026-10-27 | Write Python strategies, backtest them on L2 book replay with Cox hazard fill modelling, then run the same code in shadow or live mode. |
| **[Polymarket Alpha Bot](https://github.com/chainstacklabs/polymarket-alpha-bot)** | polymarket | 189★ · 2026-12-11 | Finds covering portfolios across logically related markets by extracting implications, validating them, then pricing the trade on live quotes. |
| **[polymm](https://github.com/kachence/polymm)** | polymarket | 128★ · 2026-08-16 | Sports market-making and arbitrage bot for Polymarket: de-vigs sportsbook odds, quotes both sides, and hedges the fills. |
| **[Olas Predict trader](https://github.com/valory-xyz/trader)** | polymarket, omen | 87★ · 2026-12-18 | Autonomous trading agent shipped as an on-chain Olas service, with separate strategies for Polymarket on Polygon and Omen on Gnosis. |
| **[prediction-market-agent-tooling](https://github.com/gnosis/prediction-market-agent-tooling)** | polymarket, manifold, omen | 65★ · 2026-04-22 | Gnosis toolkit for building AI agents that trade on prediction markets. |
| **[EVPoly](https://github.com/Degenapetrader/EVPOLY)** | polymarket | 46★ · 2026-12-01 | Rust Polymarket engine: premarket-ladder and EVSnipe loops on crypto markets plus sports market making behind a shared risk arbiter; noncommercial licence, 0.1% builder fee per fill. |
| **[Garnet](https://github.com/AndreySchurko/garnet-polymarket)** | polymarket | 5★ · 2026-10-02 | Self-hosted Polymarket copy-trading engine in Rust: mirrors wallets you pick, detects their fills three ways, with shadow mode at real fees and per-event caps. BUSL, free for individuals only. |

### Cross-venue search & arbitrage

*Finding where an event trades, and where it trades cheaper. Most of the edge in this space lives in that gap.*

| Tool | Covers | Access | Description |
|---|---|---|---|
| **[QuantEdge 2026 Tax & Bridge](https://bgdnkor.github.io/local-tools/tax-2026.html)** | polymarket, hyperliquid | free | Client-side 2026 IRS Form 8949 & Koinly CSV tax exporter (with `userFillsByTime` + funding) plus a [0-KYC Polygon USDC.e bridge](https://bgdnkor.github.io/local-tools/bridge.html). |
| **[Prediction Market News](https://predictionmarketnews.org)** | polymarket, kalshi | free | Cross-venue screener over 10,752 matched Polymarket and Kalshi markets, showing consensus odds, per-venue spread, open interest, depth and resolution rules. |
| **[Predicts.guru](https://www.predicts.guru)** | polymarket, kalshi, limitless | free | No-login wallet checker, smart-money radar and live trade feed, plus an arbitrage scanner matching Polymarket against Kalshi and Limitless. |
| **[Chironus Scanner](https://chironus.com/scanner)** | polymarket, kalshi | freemium | Scanner across all live Polymarket and Kalshi markets with category, volume, price-band and time-to-close filters; free tier serves delayed prices. |
| **[Adjacent News](https://adj.news)** | polymarket, kalshi, manifold, metaculus | free | News and research terminal built around prediction-market data, with a market-data API. |
| **[Can I Bet In?](https://canibetin.com/prediction-market-price-gaps/)** | kalshi, polymarket, predictit | free | Free no-signup comparison of the same outcomes across Kalshi, Polymarket and PredictIt, refreshed about every minute, with a public JSON feed of every matched price. |
| **[Dissonance.fi](https://dissonance.fi)** | polymarket, kalshi, limitless | freemium | Cross-venue arbitrage feed across Kalshi, Polymarket, Limitless, ProphetX and Novig: fee- and depth-checked pair and bundle arbs, free Telegram alerts, full signal feed in prepaid Pro. |
| **[Prow](https://prowdex.com/predictions)** | polymarket, predict-fun | free | Non-custodial app matching events across Polymarket, predict.fun and Hyperliquid, flagging cross-venue gaps and resolution differences; bets from your accounts carry a 1% fee from 2027. |

### Dashboards & market data

*Watching flow, positions and volume without building your own pipeline. The leaderboards also tell you which wallets are worth copying, or fading.*

| Tool | Covers | Access | Description |
|---|---|---|---|
| **[ArtificialWatch](https://artificialwatch.com/odds)** | polymarket | free | Free no-signup board of Polymarket's AI-model markets: who holds #1 on the arena.ai text leaderboard by date, plus next-release markets per lab, with prices by deadline and volume. |
| **[Dune: Kalshi Overview](https://dune.com/datadashboards/kalshi-overview)** | kalshi | free | Dedicated Kalshi dashboard covering exchange volume, trade counts and activity trends, without a research-platform subscription. |
| **[Dune: Prediction Markets](https://dune.com/datadashboards/prediction-markets)** | polymarket, kalshi, limitless, myriad, predict-fun | free | Multi-venue on-chain dashboard covering weekly volume, trade counts, open interest and unique users across seven venues - the broadest free venue-share view. |
| **[OVERROUND](https://www.overround.pro)** | polymarket | freemium | Skill-adjusted leaderboard scoring resolved on-chain positions against the price paid, de-correlating events and shrinking small samples so sharp money is defensible. |
| **[PMWallets](https://pmwallets.com)** | polymarket | freemium | Polymarket leaderboard from the Polygon ledger: linked wallets scored as one trader, 95% CI win rates, profit without the best market. Free board; addresses unlock at $0.50-$1 each. |
| **[Polyguana](https://polyguana.com)** | polymarket | free | Live rankings across 157k Polymarket markets with 24h movers, a category heatmap, watchlist alerts and a resolved-market archive. |
| **[Polysights](https://www.polysights.xyz)** | polymarket | freemium | Polymarket analytics suite: market screener, trader and portfolio analytics, a sharp-wallet scanner, and API, MCP and CLI access. |
| **[PolyTracer](https://polytracer.app)** | polymarket | free | Polymarket wallet analyzer: paste any address and it replays every fill from Polygon chain data, recomputing win rate, ROI and P&L, with per-category breakdowns and a live whale feed. |
| **[PrognosX](https://prognosx.com/en)** | polymarket | freemium | Polymarket sports whale feed: every $1K+ trade per match with price moves, free on a 30-minute delay; instant feed, wallet grades, signals and alerts in Pro at $9/mo. |
| **[Resolve Markets](https://resolvemarkets.com)** | polymarket, kalshi, predict-fun, predictit, manifold | freemium | Multi-venue suite with separate Kalshi, Polymarket and predict.fun dashboards, whale watch, contract comparison and a purpose-built negative-risk tool. |

## Research

*Mostly papers, and that isn't an accident. Every venue's "learn" page is marketing. The 2026 academic work is free and genuinely useful: order-book microstructure, maker versus taker returns, where prices are systematically wrong, and how much arbitrage capacity really exists.*

| Paper | Covers | Year | Description |
|---|---|---|---|
| **[Arbitrage Analysis in Polymarket NBA Markets](https://arxiv.org/abs/2605.00864)** | polymarket | 2026 | 75M book snapshots over 173 NBA games: only 7 executable single-market arbs with a median 3.6s life, and combinatorial episodes mostly capped near 15 shares. |
| **[Decomposing Crowd Wisdom: Domain-Specific Calibration Dynamics](https://arxiv.org/abs/2602.19520)** | kalshi, polymarket | 2026 | 353M trades across 429k Kalshi and Polymarket contracts, mapping where prices are systematically wrong - political markets stay compressed toward 50%. |
| **[How close were prediction-market prices to outcomes?](https://doi.org/10.5281/zenodo.23212130)** | polymarket, kalshi | 2026 | 39,681 Polymarket and Kalshi markets a day before close: prices land within about one point of outcomes with a 1-3 point favourite-longshot tilt, but only once wide-spread quotes are filtered out. |
| **[Logarithmic Market Scoring Rules](https://mason.gmu.edu/~rhanson/mktscore.pdf)** | general | 2002 | Hanson's LMSR - a scoring rule doubling as a bounded-loss automated market maker, and the pricing engine behind most subsidised event markets. |
| **[Makers and Takers: The Economics of the Kalshi Prediction Market](https://www2.gwu.edu/~forcpgm/2026-001.pdf)** | kalshi | 2026 | Transaction-level study of 300k+ Kalshi contracts: a strong favorite-longshot bias after fees, and higher realised returns for makers than for takers. |
| **[Optimal Market Making in Prediction Markets](https://arxiv.org/abs/2607.17991)** | general | 2026 | Derives optimal bid and ask quotes for binary event contracts via an HJB equation, handling inventory and terminal settlement risk - the binary analogue of Avellaneda-Stoikov. |
| **[Prices, Probabilities, and Parlays: Systematic Bias in Sports Prediction Markets](https://arxiv.org/abs/2607.14430)** | kalshi | 2026 | 23M Kalshi moneyline trades: calibration holds mid-contract but breaks in the final ten minutes, and cross-game parlays are overpriced relative to their legs. |
| **[The Anatomy of a Decentralized Prediction Market](https://arxiv.org/abs/2604.24366)** | polymarket | 2026 | Microstructure of 30bn Polymarket book events - longshot spread premium, ~1% wash trading, and a warning that trade direction inferred from the public book is only ~59% accurate. |

## Blogs & X accounts

### Blogs

*People worth reading, free and not owned by an exchange. Last post comes from each blog's own feed, so one that goes quiet shows it here instead of sitting around looking current. Building something in this space? Put yourself in this table.*

| Blog | Last post | Description |
|---|---|---|
| **[Alphanume Research](https://www.alphanume-research.com/)** | 2026-12-06 | Free quant-flavoured writing on actually trading these venues - order-book mechanics, bonding bots, and how platform rule changes hit short-dated markets. |
| **[Imperfect Information](https://rajivsethi.substack.com)** | 2026-12-11 | Rajiv Sethi on prediction-market accuracy, wash trading and market design - the most rigorous writing on when prices beat polls and where they fail. |
| **[Kacho](https://kacho.io)** | 2026-08-13 | Data engineer building side projects in public, including the Polymarket market-making bot polymm, and posting the verified metrics behind them. |
| **[Sentinel Global Risks Watch](https://blog.sentinel-team.org)** | 2026-12-14 | Free weekly global-risk roundup written with elite forecasters, tracking the geopolitical situations that Kalshi and Polymarket list as contracts. |
| **[The Event Horizon](https://nexteventhorizon.substack.com)** | 2026-12-11 | Dustin Gouker's near-daily free trade publication on volume shifts, contract design, exchange litigation and CFTC/state regulation - the structural risk that moves liquidity. |

### X accounts

*The only rows here that nothing checks. X killed its free API tier in February 2026, so confirming an account is even still alive now costs money per lookup. These three are in on outside coverage, not follower counts. I checked the podcasts too. None of them qualified.*

| Account | Description |
|---|---|
| **[Domer (@Domahhhh)](https://x.com/Domahhhh)** | Polymarket's number one all-time trader by volume and profit, around $300M across 5,000+ markets, and the most-cited independent voice in the space. |
| **[Esoteric Catboy (@catboyautist)](https://x.com/catboyautist)** | Trader who posts positions and reasoning openly, particularly on Kalshi mention markets; quoted in Bloomberg's 2026 prediction-markets feature. |
| **[Kyle (@KyleDeWriter)](https://x.com/KyleDeWriter)** | Tracks the Polymarket leaderboard and explains platform mechanics, such as what removing the 500ms order delay did to short-dated markets. |

## Paid services

*These cost money, and they're here because each one publishes its price and lets you check the data before paying: a sample file, a trial, a public endpoint. That free part is what got checked, not the paid tier. Read the terms before you build on any of them.*

| Service | What | Covers | Price | Check it free | Description |
|---|---|---|---|---|---|
| **[Marketlens](https://marketlens.trade)** | Data tooling | polymarket | from $39/mo; free key covers the last 7 days | [sample](https://huggingface.co/marketlens) | Tick-level Polymarket book history from March 2026 across the whole catalog, not just crypto, with a backtester that models queue position, latency and slippage. |
| **[outcometick](https://outcometick.com)** | Dataset | polymarket, predict-fun | from $10/mo per venue, $18/mo both | [sample](https://github.com/outcometick/polymarket-tick-data-samples/releases/latest/download/polymarket-data-samples.tar.gz) | Tick-level Polymarket and Predict.fun crypto Up/Down history since June 2026, with the Chainlink settlement feeds, strikes and outcomes needed to recompute each settlement. |
| **[Probalytics](https://probalytics.io)** | Data tooling | polymarket, kalshi | from $39/mo, 3-day trial | [sample](https://probalytics.io/samples/orderbook_sample.parquet) | Millisecond-granularity Polymarket and Kalshi history - full orderbook snapshots, fills and metadata via ClickHouse SQL, REST or Parquet export. |

## Contributing

One way in: [the issue form](https://github.com/kachence/prediction-almanac/issues/new?template=submit-resource.yml).
Paste a link, answer four questions. A bot reads it within minutes, checks the link and
the repo against the rules, and either adds the entry, closes it with one reason, or
drafts it as a pull request for me. It comments as a bot and every decision is a public
workflow log. Whatever lands here also lands on the [hosted page](https://kacho.io/wiki/prediction-markets-directory),
rebuilt daily.

[CONTRIBUTING.md](CONTRIBUTING.md) spells out exactly what gets an entry, section by
section, so you can tell before you submit whether the answer is no. How the bot decides
is in [SPEC.md](SPEC.md).

## Licence

Code is [MIT](LICENSE). Everything in [`data/`](data/) is [CC0](data/LICENSE), so take
it, build on it, sell it, no attribution needed. That covers the data describing these
resources, not the resources themselves - each one carries its own terms, and a few
carry none, which the entries tell you.

## Related

- [PM Atlas](https://pmatlas.xyz) - hosted dashboard mapping the platform landscape.
- [jon-becker/prediction-market-analysis](https://github.com/jon-becker/prediction-market-analysis) - large public Polymarket + Kalshi trade dataset (also listed under [Data sources](#data-sources)).
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) - the genre this almanac grew out of.

---

_Generated 2026-12-20 from [`data/`](data/). Found something dead? The refresh bot
probably will too, but [open an issue](https://github.com/kachence/prediction-almanac/issues) anyway._
