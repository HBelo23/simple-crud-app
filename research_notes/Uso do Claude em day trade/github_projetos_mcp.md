# Open-source GitHub projects using Claude for (day) trading, and MCP servers connecting Claude to brokers, exchanges and market data

Method note (applies to every finding below): repository metadata (stars, forks, last push, language, license, archived flag) was pulled from the GitHub Search API on 2026-12-06/07 (`gh api search/repositories`, including `repo:owner/name` lookups); the direct `repos/` REST endpoint was blocked in this session, so "last activity" = `pushed_at`, which is the last push to any branch, not necessarily a release. README content was read from raw.githubusercontent.com (main/master README.md). No code was installed or run. "Stale" = no push in the last ~6 months (before ~June 2026). Star counts are as reported by GitHub and were not audited for inflation.

## Which MCP servers connect Claude to brokers/exchanges/data, and which are official vs community-made?

### Takeaway
By late 2026 most major brokers and data vendors ship an official MCP server or hosted connector that Claude can use: Alpaca, Interactive Brokers (hosted connector), Robinhood (hosted), Webull, tastytrade, Zerodha, OKX, Bybit, Kraken, Bitget, NinjaTrader (beta), QuantConnect, Massive (formerly Polygon.io), Alpha Vantage and Twelve Data. MetaTrader 4/5, TradingView, Binance, Schwab and Tradier connections are still community-made. Defaults differ a lot. Alpaca and Webull start in paper/sandbox. tastytrade's official server starts in PRODUCTION. The IBKR connector only drafts orders for the user to approve.

### Cited Findings

**Official servers or connectors (published by the broker or data provider)**

| Repo / connector | Owner | What it does / orders? | Venue | Lang | Stars | Last push | License | Notes / caveats | Source |
|---|---|---|---|---|---|---|---|---|---|
| alpacahq/alpaca-mcp-server | Alpaca (official) | Trade stocks, ETFs, crypto, options, plus market data. Real or paper orders | Alpaca | Python | ~1,163 | 2026-11-24 | MIT | `ALPACA_PAPER_TRADE` defaults to `true` (set `false` for live). `ALPACA_TOOLSETS` limits which tools are exposed. README warns not to put the server on the public internet with keys (Claude Mobile needs a remote server, and this package has no remote auth). Setup: `claude mcp add alpaca ... uvx alpaca-mcp-server` | [GitHub](https://github.com/alpacahq/alpaca-mcp-server) |
| Interactive Brokers connector (hosted, no public repo found) | Interactive Brokers ("Made by Interactive Brokers", "Anthropic verified") | Positions, balances, P&L, open orders, quotes, history. Claude drafts trade instructions that go to the IBKR account for review; "Claude never submits orders directly to the market" | IBKR | n/a | n/a | n/a | n/a | A third-party directory gives the endpoint `https://api.ibkr.com/v1/api/mcp` (OAuth); IBKR docs not verified | [Claude connector page](https://claude.com/connectors/interactive-brokers); [mcpservers.org](https://mcpservers.org/remote-mcp-servers/ibkr) |
| Robinhood Agentic Trading MCP (hosted, `https://agent.robinhood.com/mcp/trading`) | Robinhood (official) | Real orders from a separate "agentic" account that the user funds for the agent. Equities, options, crypto. Claude Code: `claude mcp add robinhood-trading --transport http https://agent.robinhood.com/mcp/trading` | Robinhood | n/a | n/a | launched 2026-05-27 (per search results) | n/a | Could not fetch robinhood.com (domain blocked in this session). Details come from search snippets of Robinhood support pages. A Medium post says crypto was not supported (probably older) | [Robinhood support (search result)](https://robinhood.com/us/en/support/articles/agentic-trading-overview/); [Onboarding an external agent](https://robinhood.com/us/en/support/articles/onboarding-an-external-agent/); [Medium](https://medium.com/@0xnakamura/claude-can-now-trade-directly-in-your-brokerage-heres-how-it-works-75bed095a60e) |
| webull-inc/webull-openapi-mcp | Webull (official) | Trading and market data. Real orders possible | Webull (US/HK/CN/JP) | Python | ~34 | 2026-11-23 | Apache-2.0 | **Defaults to the UAT sandbox**; live needs `WEBULL_ENVIRONMENT=prod`. Notional caps per order: USD 10,000, HKD 80,000, CNH 70,000, JPY 1,500,000 (env-configurable). Max quantity 1,000. Symbol whitelist. Use `preview_stock_order` / `preview_option_order` before placing. Older `webull-inc/webull-mcp-server` is archived | [GitHub](https://github.com/webull-inc/webull-openapi-mcp) |
| tastytrade/tastytrade-mcp | tastytrade (official) | Quotes, positions, balances, "dry-run-gated order flow" | tastytrade | TypeScript | ~43 | 2026-11-30 | NOASSERTION | **Default endpoint is PRODUCTION (real money).** Their reason: the sandbox serves no market data. Set `TASTYTRADE_ENV=sandbox` for no real money. Prints a startup banner and tags every order or dry-run result with `environment` | [GitHub](https://github.com/tastytrade/tastytrade-mcp) |
| zerodha/kite-mcp-server | Zerodha (official) | Hosted at `https://mcp.kite.trade/mcp`. Place, modify and cancel orders, GTT orders, holdings | Zerodha Kite (India NSE/BSE) | Go | ~340 | 2026-11-23 | MIT | Hosted mode needs no install or API key on the user side | [GitHub](https://github.com/zerodha/kite-mcp-server) |
| okx/agent-trade-kit (+ okx/agent-skills ~207★) | OKX (official) | MCP for spot, swap, futures, options, grid bots | OKX | TypeScript | ~529 | 2026-11-25 | MIT | README not retrieved (raw fetch failed) | [GitHub](https://github.com/okx/agent-trade-kit); [skills](https://github.com/okx/agent-skills) |
| bybit-exchange/trading-mcp | Bybit (official) | 382 tools: market data, trading, positions, assets, earn, WebSocket (`npx bybit-official-trading-server`) | Bybit | TypeScript | ~46 | 2026-12-04 | MIT | "Each write operation still requires a separate approval form" even when Claude Desktop is set to "Always allow" | [GitHub](https://github.com/bybit-exchange/trading-mcp) |
| krakenfx/kraken-cli | Kraken (official) | CLI with built-in MCP: crypto, tokenized stocks, forex, futures. Real or paper | Kraken | Rust | ~861 | 2026-10-29 | MIT | Paper trading at live prices with no account. Records live data and replays it into paper sessions. 59 agent skills (DCA, grid, rebalancing, futures risk). Example prompts for Claude Code include 10x leveraged paper longs | [GitHub](https://github.com/krakenfx/kraken-cli) |
| Bitget-AI/agent_hub | Bitget (official) | 89 Bitget UTA v3 operations for Claude, Cursor, Codex, ChatGPT. CLI + MCP + skills | Bitget (crypto, tokenized US stocks) | JavaScript | ~239 | 2026-06-30 | MIT | Installer has `--dry-run` | [GitHub](https://github.com/Bitget-AI/agent_hub) |
| NT-NinjaTrader/mcp-skills | NinjaTrader (official) | Skills for the NinjaTrader MCP servers (futures). Demo and Live servers | NinjaTrader / Tradovate | Python | ~11 | 2026-12-05 | Apache-2.0 | Beta. "The skills propose orders and never submit them, and you approve every payload." Includes pretrade-risk (OCO bracket), position-watchdog, VWAP/market-profile and risk-coach skills | [GitHub](https://github.com/NT-NinjaTrader/mcp-skills) |
| QuantConnect/mcp-server | QuantConnect (official) | Remote MCP (`https://www.quantconnect.com/api/v2/mcp`). Create projects, edit code, backtest, optimize, deploy to paper | QuantConnect / LEAN | n/a | ~88 | 2026-10-26 | Apache-2.0 | Tells Claude Code users to put conventions such as position-sizing rules in CLAUDE.md | [GitHub](https://github.com/QuantConnect/mcp-server) |
| massive-com/mcp_massive | Massive.com (formerly Polygon.io, official) | Market data plus built-in functions (returns, Sharpe, Sortino). Data only | Massive/Polygon | Python | ~405 | 2026-11-20 | MIT | `claude mcp add massive -e MASSIVE_API_KEY=... -- mcp_massive` | [GitHub](https://github.com/massive-com/mcp_massive); [community wrapper noting the rename](https://github.com/NimbleBrainInc/mcp-massive) |
| alphavantage/alpha_vantage_mcp | Alpha Vantage (official) | Real-time and historical data. Data only | Alpha Vantage | Python | ~231 | 2026-12-02 | MIT | Listed as an "Anthropic-Verified Connector" in Claude's connector directory (remote OAuth) | [GitHub](https://github.com/alphavantage/alpha_vantage_mcp) |
| twelvedata/mcp | Twelve Data (official) | Prices, 60+ indicators, fundamentals. Data only | Twelve Data | Python | ~92 | 2026-11-16 | none listed | Hosted OAuth connector. README warns that self-hosted `make run`/Docker serves `/mcp` **with no authentication on 0.0.0.0** (DNS-rebinding risk) | [GitHub](https://github.com/twelvedata/mcp) |
| financial-datasets/mcp-server | Financial Datasets (official) | Financial statements, prices, news, crypto tickers. Data only | financialdatasets.ai | Python | ~2,333 | **2025-06-05 (stale)** | MIT | Popular but not updated in 18 months | [GitHub](https://github.com/financial-datasets/mcp-server) |
| coinbase/agentkit | Coinbase (official) | Agent wallets and on-chain actions (not exchange order entry) | Coinbase/Base | TypeScript | ~1,365 | 2026-12-04 | NOASSERTION | `base/base-mcp-legacy` (~352★) is archived | [GitHub](https://github.com/coinbase/agentkit); [legacy](https://github.com/base/base-mcp-legacy) |
| anthropics/financial-services | Anthropic (official) | "Claude for Financial Services": reference agents, skills and data connectors for IB, equity research, PE, wealth. Not order execution | various data connectors | n/a | ~41,714 | 2026-11-30 | n/a | "Nothing in this repository constitutes investment ... advice." Ships as Cowork plugins and Managed Agents templates | [GitHub](https://github.com/anthropics/financial-services) |

**Community servers by venue (unofficial unless noted)**

- **Interactive Brokers.** code-rabi/interactive-brokers-mcp: ~228★, JS, MIT, last push 2026-07-21. Explicitly "unofficial". `IB_PAPER_TRADING=true` switch, Flex Queries, headless TOTP 2FA — [GitHub](https://github.com/code-rabi/interactive-brokers-mcp). rcontesti/IB_MCP: ~141★, Python, MIT, last push 2025-10-23, going stale — [GitHub](https://github.com/rcontesti/IB_MCP). seriallazer/ibkr-mcp-server: ~65★, last push 2026-03-19 — [GitHub](https://github.com/seriallazer/ibkr-mcp-server). ArjunDivecha/ibkr-mcp-server: ~36★, **archived** — [GitHub](https://github.com/ArjunDivecha/ibkr-mcp-server). Hellek1/ib-mcp: ~20★, BSD-3, ib_async + FastMCP, active 2026-12-06 — [GitHub](https://github.com/Hellek1/ib-mcp). axiom-iq-labs-mark-franco/ibkr-mcp-server: ~7★, "0DTE SPX options focus", last push 2025-10-22 — [GitHub](https://github.com/axiom-iq-labs-mark-franco/ibkr-mcp-server).
- **MetaTrader 4/5 (no official server found).** ariadng/metatrader-mcp-server: ~867★, Python, MIT, last push 2026-03-28. Place, modify and close orders. Bundles a Claude Code/Desktop "Trading Terminal Assistant" skill covering 32 tools. Can run as an SSE server on a Windows VPS. Strong no-liability disclaimer — [GitHub](https://github.com/ariadng/metatrader-mcp-server). Qoyyuum/mcp-metatrader5-server: ~251★, Python, **no license**, last push 2026-11-30. Install via `fastmcp install claude-code` — [GitHub](https://github.com/Qoyyuum/mcp-metatrader5-server). masdevid/mt5-quant: ~57★, Rust, MIT. MT5 backtesting, optimization, analytics — [GitHub](https://github.com/masdevid/mt5-quant). psyb0t/mt5-httpapi: ~31★, WTFPL. MT5 inside a Windows VM over REST + MCP — [GitHub](https://github.com/psyb0t/mt5-httpapi). emerzon/mtdata-mcp: ~24★, 90+ research tools — [GitHub](https://github.com/emerzon/mtdata-mcp). 8nite/metatrader-4-mcp: ~22★, MQL4, last push 2025-06, stale — [GitHub](https://github.com/8nite/metatrader-4-mcp). PHUICMT/mcp-mt5: ~20★. Compile, deploy and backtest EAs, parse reports — [GitHub](https://github.com/PHUICMT/mcp-mt5).
- **TradingView (no official server; `org:tradingview mcp` returned nothing).** daviddme/tradingview-indicator-search-mcp-server: ~148★, MIT. Search indicators and fetch Pine source — [GitHub](https://github.com/daviddme/tradingview-indicator-search-mcp-server). cklose2000/pinescript-mcp-server: ~106★ — [GitHub](https://github.com/cklose2000/pinescript-mcp-server). ertugrul59/tradingview-chart-mcp: ~104★. Chart screenshots via Selenium — [GitHub](https://github.com/ertugrul59/tradingview-chart-mcp). daviddme/TradingView-Unified-MCP: ~88★, 185 browser-based tools — [GitHub](https://github.com/daviddme/TradingView-Unified-MCP). Spoofkapoof/TradingViewMCPServer: ~64★ — [GitHub](https://github.com/Spoofkapoof/TradingViewMCPServer). fiale-plus/tradingview-mcp-server: ~54★, "Unofficial" — [GitHub](https://github.com/fiale-plus/tradingview-mcp-server).
- **Binance and multi-exchange crypto (no official Binance MCP found under `org:binance`).** AnalyticAce/binance-mcp-server: ~52★, active 2026-12-04, "Unofficial" — [GitHub](https://github.com/AnalyticAce/binance-mcp-server). nirholas/Binance-MCP: ~40★ — [GitHub](https://github.com/nirholas/Binance-MCP). TermiX-official/binance-mcp: ~97★, last push 2025-04, stale — [GitHub](https://github.com/TermiX-official/binance-mcp). guangxiangdebizi/FinanceMCP: ~877★. Tushare + Binance data for Claude — [GitHub](https://github.com/guangxiangdebizi/FinanceMCP). CCXT: doggybee/mcp-server-ccxt ~145★ (last push 2025-06, stale) — [GitHub](https://github.com/doggybee/mcp-server-ccxt); lazy-dinosaur/ccxt-mcp ~95★ (2026-04) — [GitHub](https://github.com/lazy-dinosaur/ccxt-mcp). byttrade/bytx-skills: ~86★. MCP + CLI + Claude skills. "Paper by default, never without your yes". One-time confirm token and a server-side risk gate — [GitHub](https://github.com/byttrade/bytx-skills).
- **Hyperliquid (DEX perps).** Julian-dev28/pathiel: ~36★, MIT, active 2026-12-05 — [GitHub](https://github.com/Julian-dev28/pathiel). caiovicentino/hyperliquid-mcp-server: ~38★, README in Portuguese ("Trade com Claude usando linguagem natural"), last push 2025-11-10 — [GitHub](https://github.com/caiovicentino/hyperliquid-mcp-server). kukapay/hyperliquid-info-mcp: ~30★, read-only data — [GitHub](https://github.com/kukapay/hyperliquid-info-mcp). Senpi-ai/senpi-skills: ~146★, 140+ strategy templates — [GitHub](https://github.com/Senpi-ai/senpi-skills). galleonlabs/hypergrok-trading-desk: ~674★ — [GitHub](https://github.com/galleonlabs/hypergrok-trading-desk).
- **Schwab (no official server found).** jkoelker/schwab-mcp: ~73★, MIT, active 2026-12-05 — [GitHub](https://github.com/jkoelker/schwab-mcp). sudowealth/schwab-mcp: ~88★, last push 2025-06, stale — [GitHub](https://github.com/sudowealth/schwab-mcp). Epistates/rustyschwab: ~10★, "orders sent at most once" — [GitHub](https://github.com/Epistates/rustyschwab). itsmostafa/schwab-mcp: ~5★, places live trades — [GitHub](https://github.com/itsmostafa/schwab-mcp).
- **Robinhood (third-party).** trayders/trayd-mcp: ~42★, hosted at `mcp.trayd.ai`. Works on claude.ai web. Limit orders default to 24-hour extended trading. "Not affiliated with Robinhood" — [GitHub](https://github.com/trayders/trayd-mcp). verygoodplugins/robinhood-mcp: ~42★, read-only — [GitHub](https://github.com/verygoodplugins/robinhood-mcp). trade-it-inc/trade-it-mcp: ~62★, a hosted multi-broker MCP guide — [GitHub](https://github.com/trade-it-inc/trade-it-mcp).
- **tastytrade (community).** ferdousbhai/tasty-agent: ~90★, MIT. Every order is sent to the broker as a dry run first, and any dry-run warning refuses it — [GitHub](https://github.com/ferdousbhai/tasty-agent).
- **Tradier.** Only very small repos: lyzetam/mcp-tradier ~1★ — [GitHub](https://github.com/lyzetam/mcp-tradier); euriska/opentrader ~9★, multi-broker Tradier/Alpaca/Webull, LLM via OpenRouter — [GitHub](https://github.com/euriska/opentrader).
- **Futures and prop firms.** ozmnf4/ninjatrader-mcp ~37★ — [GitHub](https://github.com/ozmnf4/ninjatrader-mcp). tbraman-dev/nt8-mcp ~37★ — [GitHub](https://github.com/tbraman-dev/nt8-mcp). 0xjmp/mcp-tradovate ~22★, last push 2025-03, stale — [GitHub](https://github.com/0xjmp/mcp-tradovate). tradernetwork/projectx-desk ~12★, TopstepX with a guarded order path — [GitHub](https://github.com/tradernetwork/projectx-desk).
- **Yahoo Finance and other data.** gadicc/yahoo-finance2: ~821★. Unofficial Yahoo API with CLI, MCP and an Agent Skill — [GitHub](https://github.com/gadicc/yahoo-finance2). wshobson/maverick-mcp: ~738★, MIT. Yahoo data, technical analysis, portfolio, backtesting. HTTP binds to 127.0.0.1 with **no auth** — [GitHub](https://github.com/wshobson/maverick-mcp). Alex2Yang97/yahoo-finance-mcp: ~375★ — [GitHub](https://github.com/Alex2Yang97/yahoo-finance-mcp). Finnhub MCPs are all small, e.g. cfdude/mcp-finnhub ~11★ — [GitHub](https://github.com/cfdude/mcp-finnhub).
- **Prediction markets.** caiovicentino/polymarket-mcp-server: ~767★. "Enable Claude to trade prediction markets with 45 tools" — [GitHub](https://github.com/caiovicentino/polymarket-mcp-server). ryanfrigo/kalshi-ai-trading-bot: ~672★. CLI, MCP server and Claude skill — [GitHub](https://github.com/ryanfrigo/kalshi-ai-trading-bot).
- **Multi-broker SDKs.** LuxAlgo/broker-sdk: ~38★, MIT. One normalized broker API for agents — [GitHub](https://github.com/LuxAlgo/broker-sdk).
- **Awesome lists used for discovery.** punkpeye/awesome-mcp-servers ~98,887★ — [GitHub](https://github.com/punkpeye/awesome-mcp-servers). hesreallyhim/awesome-claude-code ~59,518★ — [GitHub](https://github.com/hesreallyhim/awesome-claude-code).

### Inferences
- The "official" list has grown a lot since mid-2025, when Alpaca and the data vendors were the main ones. Brokers have converged on hosted remote MCP with OAuth (IBKR, Robinhood, Zerodha, QuantConnect, Alpha Vantage, Twelve Data). A user can therefore connect Claude Desktop or claude.ai to a broker without running code.
- Official servers do not share one safety philosophy. IBKR only drafts orders. Webull and Alpaca default to sandbox or paper. Bybit forces a per-write approval form. tastytrade defaults to production.
- MetaTrader 5 and TradingView, the two platforms retail day traders use most, have no vendor-supported MCP. The leading community MT5 server (ariadng, ~867★) has had no push since 2026-03-28.

### Gaps
- No official IBKR GitHub repo was found. The hosted endpoint URL comes from a third-party directory, not IBKR docs.
- Robinhood details could not be fetched directly (robinhood.com is outside this session's allowed network). Asset coverage (crypto) conflicts between sources.
- The OKX agent-trade-kit README could not be retrieved, so its safety defaults were not checked.
- mcp.so, glama.ai, smithery.ai and PulseMCP were not crawled directly; discovery came from GitHub search plus web search.
- No official Schwab, TradingView, Binance or MetaQuotes MCP was found. Absence in GitHub search does not prove none exists.

## Which multi-agent trading frameworks support or default to Claude, and how is Claude configured?

### Takeaway
The big frameworks support Claude as one of several providers and do not default to it. TradingAgents takes `--model anthropic/claude-...` with `ANTHROPIC_API_KEY`. ai-hedge-fund lists Anthropic among its providers. None of them executes real trades out of the box. A newer group of Claude-native frameworks runs as Claude Code plugins, subagents or the Agent SDK. Some of these use a Claude subscription instead of API keys and assign Opus and Sonnet to different roles.

### Cited Findings
- **TauricResearch/TradingAgents.** ~125,621★, ~24,032 forks, Apache-2.0, last push 2026-12-04, now TypeScript (rewritten; current title "TradingAgents: Towards Agentic Finance Research") — [GitHub](https://github.com/TauricResearch/TradingAgents).
  - Supported providers: OpenAI, Anthropic, Google, DeepSeek, OpenRouter, each with its own API key — [README](https://github.com/TauricResearch/TradingAgents).
  - Models are named `provider/id`, e.g. `tradingagents --model anthropic/claude-opus-5-5 --reasoning high`, with `ANTHROPIC_API_KEY`. With exactly one provider connected, its default model is used — [docs/models.md](https://github.com/TauricResearch/TradingAgents/blob/main/docs/models.md).
  - The README describes research (quant research, risk analysis, skills as Markdown). No broker execution was seen — [README](https://github.com/TauricResearch/TradingAgents).
- **TradingAgents forks:**
  - hsliuping/TradingAgents-CN: ~33,221★, hybrid license (Apache core + proprietary app layer), A-shares, includes simulated trading (模拟交易) — [GitHub](https://github.com/hsliuping/TradingAgents-CN).
  - simonlin1212/TradingAgents-astock: ~4,175★ — [GitHub](https://github.com/simonlin1212/TradingAgents-astock).
  - KylinMountain/TradingAgents-AShare: ~920★ — [GitHub](https://github.com/KylinMountain/TradingAgents-AShare).
  - lucemia/trading-agents-plugin: ~15★, MIT. Reimplements the TradingAgents analyst pipeline (Bull, then Bear rebuttal, then Risk Analyst) as a **Claude Code slash command with 7 subagents via Claude Code's native Agent tool**, using the Claude subscription with "no external LLM API cost" and yfinance data — [GitHub](https://github.com/lucemia/trading-agents-plugin).
- **virattt/ai-hedge-fund.** ~65,020★, MIT, last push 2026-11-09 — [GitHub](https://github.com/virattt/ai-hedge-fund).
  - Providers: Anthropic, OpenAI, DeepSeek, Google, xAI, Kimi.
  - "Educational purposes only and is not intended for real trading"; "the system does not actually make any trades".
  - Now has paper-trading funds (fake money, with an approval step that shows the exact decision) and backtesting.
- **virattt/dexter.** ~28,058★, last push 2026-09-23. Autonomous financial research agent, "Think Claude Code, but built specifically for financial research". `ANTHROPIC_API_KEY` is optional. Has a disclaimer — [GitHub](https://github.com/virattt/dexter).
- **AI4Finance-Foundation family:**
  - FinRobot: ~8,532★, Apache-2.0, active 2026-12-02. README documents OpenAI Agents SDK (V1) and AutoGen `OAI_CONFIG_LIST` (V0). No Claude/Anthropic mention found in the README. Disclaimer: not for live trading — [GitHub](https://github.com/AI4Finance-Foundation/FinRobot).
  - FinGPT (~21,772★) and FinRL (~17,259★) are their own models / RL, not Claude-based — [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT); [FinRL](https://github.com/AI4Finance-Foundation/FinRL).
- **HKUDS/AI-Trader.** ~23,499★, no license listed, last push 2026-06-11. "Agent-native trading platform" (ai4trade.ai) that "supports all major AI agents, including ... Claude Code". $100K paper trading. Polymarket paper trading since 2026-03-03 — [GitHub](https://github.com/HKUDS/AI-Trader).
- **Open-Finance-Lab/AgenticTrading.** ~925★, active 2026-11-24. README not checked — [GitHub](https://github.com/Open-Finance-Lab/AgenticTrading).
- **ginlix-ai/LangAlpha.** ~2,368★, Apache-2.0, active 2026-12-06. "Claude Code for Financial Market".
  - Sign-in with a Claude subscription runs Claude threads "through Claude Code".
  - Broker connections can be set to read-only, paper or live orders.
  - Some brokers use "staged orders, confirmed in the broker's app" (e.g. Robinhood, moomoo) — [GitHub](https://github.com/ginlix-ai/LangAlpha).
- **El-Bach/claude-trader.** ~32★, MIT, last push 2026-04-06. 14 Claude agents trade EURUSD, XAUUSD, GBPUSD and USDJPY autonomously via MetaTrader 5.
  - Claude Opus is MANAGER (9 hard risk checks, final approval) and STRATEGIST (D1/H4/H1 plans 4×/day). Claude Sonnet runs 5 entry/macro agents and 4 real-time position watchers.
  - 1% risk per trade, 2% total open-risk ceiling. Rule-based backtester with no Claude cost — [GitHub](https://github.com/El-Bach/claude-trader).
- **brainbytes-dev/everything-claude-trading.** ~405★, MIT, created and last pushed 2026-03-14 (no updates since). 18 agents with Opus/Sonnet assignments (e.g. Risk Manager on Opus, Compliance Monitor on Sonnet), 82 skills, 20 commands — [GitHub](https://github.com/brainbytes-dev/everything-claude-trading).
- **hugoguerrap/crypto-claude-desk.** ~124★, MIT. "Multi-agent cryptocurrency intelligence system built with Claude Code", 6 agents, 66 MCP tools, Agent Teams — [GitHub](https://github.com/hugoguerrap/crypto-claude-desk).
- **alex-jb/orallexa-ai-trading-agent.** ~73★, MIT. Bull/Bear/Judge debate on Claude — [GitHub](https://github.com/alex-jb/orallexa-ai-trading-agent).
- **cubexch/ai-fund.** ~40★. "42 hedge fund agents for Claude Code" — [GitHub](https://github.com/cubexch/ai-fund).
- **jackson-cmd/risk-aware-trading-agents.** ~540★, MIT, created 2026-11-12.
  - Benchmark and public LLM leaderboard with minute-stamped news (no look-ahead bias) and paper-trading agents ranked against SPY.
  - Users "use Claude, Codex or Gemini ... to test a strategy ... on your own plan, with no API key" — [GitHub](https://github.com/jackson-cmd/risk-aware-trading-agents).
- **wquguru/nof0.** ~2,759★, last push 2025-12-07 (stale). Open-source reproduction of the nof1 Alpha Arena (LLMs trading Hyperliquid perps) — [GitHub](https://github.com/wquguru/nof0). The original Alpha Arena Season 1 (Oct 18 – Nov 3, 2025) included Claude Sonnet 4.5. Qwen 3 Max won with ~22% — [gncrypto.news](https://www.gncrypto.news/news/qwen-wins-alpha-arena-season-1-with-22-percent-returns/). Claude's final result is reported inconsistently: third place with $12,506 in a probably mid-season snapshot ([Banklesstimes](https://www.banklesstimes.com/?p=71149)) versus a negative return ([HowAIWorks](https://howaiworks.ai/blog/nof1-ai-arena-leaderboard-qwen3-max-leads); [iweaver](https://iweaver.ai/blog/alpha-arena-ai-trader-showdown)).

### Inferences
- Claude is a first-class but non-default option in the generic frameworks. In practice, "configuring Claude" means setting the provider prefix and `ANTHROPIC_API_KEY`.
- The newer Claude-native projects (lucemia, LangAlpha, jackson-cmd, El-Bach) avoid per-token API cost by running on a Claude subscription through Claude Code, and they split roles across model tiers (Opus decides, Sonnet monitors).
- The most-starred frameworks (TradingAgents, ai-hedge-fund, FinRobot) remain research or paper tools. Live execution lives in small repos.

### Gaps
- Could not confirm whether the rewritten TradingAgents (TypeScript) still has the older Python config keys (`llm_provider`, `deep_think_llm`, `quick_think_llm`), or whether it has any execution or backtest component.
- Whether FinRobot supports Claude through its multi-provider layer is not stated in the README.
- No authoritative final Alpha Arena Season 1 figure for Claude was retrieved (nof1.ai was not fetched).
- TradingAgents' ~125k stars are far above its 2025 level. This was not independently checked.

## Which projects are explicitly about day trading / intraday / scalping / 0DTE / crypto bots driven by Claude, and do any trade live autonomously?

### Takeaway
There is a dense cluster of Claude day-trading projects, mostly Claude Code skills or plugins plus small autonomous bots. Several do trade real money autonomously, usually through Robinhood's agentic MCP, Hyperliquid or MetaTrader 5. The best-designed ones confine Claude to picking or classifying and leave sizing, stops and order rules to deterministic code. Reported results are small-sample, self-reported and often paper-only.

### Cited Findings

**Equities day trading (US)**
- **Jakeschincariol/day-trader-skill.** ~11,193★, ~2,707 forks, MIT, Python. Created **and** last pushed 2026-10-20, a very fast star velocity worth treating with caution — [GitHub](https://github.com/Jakeschincariol/day-trader-skill).
  - 11 Claude skills: scanner, news, entry, exit, "Time Machine" (replays 10,000 simulated sessions plus past occurrences), budget, risk, broker, alerts.
  - Orders go through Alpaca's MCP, paper by default, only after `/trader-risk` passes and the user types yes. Positions are flattened at 3:55 PM.
  - Data comes from Yahoo's unofficial 1-min/5-min chart endpoint.
  - Its own TSLA worked example concludes the setup is "close to a coin flip". It states "Most people who day trade lose money."
  - The README claims FINRA removed the $25k PDT minimum on June 4, 2026 (Regulatory Notice 26-10), with phase-in until Oct 20, 2027. Not independently verified. AskElira/newswave still says the PDT rule applies to margin accounts under $25k — [newswave](https://github.com/AskElira/newswave).
  - Sibling: Jakeschincariol/trader-skill, ~2,372★ — [GitHub](https://github.com/Jakeschincariol/trader-skill).
  - Clones and ports: niftytrader36/india-day-trader-skill ~20★ — [GitHub](https://github.com/niftytrader36/india-day-trader-skill); syedishaq7262-svg/crypto-trader-skill ~18★ (Binance/Bybit/Hyperliquid) — [GitHub](https://github.com/syedishaq7262-svg/crypto-trader-skill); Ultra-Smashed/daytrader-skill ~7★ (XETRA) — [GitHub](https://github.com/Ultra-Smashed/daytrader-skill).
- **smetaninatv/the-bull-claude-trading-routine.** ~15★, active 2026-12-03. Claude Code routines and agent (`claude --agent trading-desk`) for day/swing trading US equities through IBKR.
  - Human-in-the-loop: Claude prepares orders, placed "only on your OK". The only automatic actions are ones that reduce risk (raising a stop).
  - Day-trade filter: above VWAP, high relative volume, catalyst, tape score ≥5/10, plus five scalp setups. Exit scan every 5–15 min.
  - `account.allow_live` gate with a "LIVE — REAL MONEY" banner — [GitHub](https://github.com/smetaninatv/the-bull-claude-trading-routine).
- **Alzarak/trading-bot.** ~6★, last push 2026-03-24. Claude Code plugin for "autonomous stock day trading" via Alpaca.
  - Strategies: Momentum, Mean Reversion, Breakout, VWAP intraday.
  - "Claude acts as a strategy-level analyst only". A deterministic RiskManager (PDT guard, position limits, mandatory stop-loss, circuit breaker) sits before execution.
  - Paper ($100K) by default. `/build` exports a standalone bot — [GitHub](https://github.com/Alzarak/trading-bot).
- **slathrop06/scott-bot-trader.** ~3★, active 2026-12-05.
  - At 9:35 ET Claude picks 1–3 long trades from about 35 liquid stocks. Bracket orders with −1% stop and +2% target. Flat by 3:55 PM. Runs on GitHub Actions cron.
  - "Paper trading only", with live gated in code. Target +1.5%/week — [GitHub](https://github.com/slathrop06/scott-bot-trader).
- **AskElira/newswave.** ~4★, MIT. News-momentum bot where Claude (`claude -p`, subscription, no API key) only classifies headlines and Python makes every decision.
  - OBSERVE mode by default, paper-only lock, "arm" gate tied to tests, non-resettable kill switch.
  - "Not proven on live money." Built in one day by Claude Sonnet 5.5 agents — [GitHub](https://github.com/AskElira/newswave).
- **merjua14/ai-momentum-trader.** ~25★, MIT. One AI-picked momentum trade per day on Robinhood (stocks and/or options). Claude is the default picker, with OpenAI, Grok or Gemini optional.
  - Execution always goes through the Robinhood agentic MCP via Claude Code.
  - **Trades real money with no approval prompts (`--dangerously-skip-permissions`)**. The README warns options can go to zero — [GitHub](https://github.com/merjua14/ai-momentum-trader).
- **YizhiSong/FriesTrader.** ~328★, MIT. "Fully automated AI trading bot placing real orders through Robinhood's Agentic Trading". Two scheduled Claude Code sessions per day on a Claude Pro subscription.
  - Mechanical limits in `risk_rules.json`.
  - New deployments stay in `dry_run` for a minimum number of cycles before live is allowed — [GitHub](https://github.com/YizhiSong/FriesTrader).
- **Oft3r/agentic-trading-desk.** ~347★, MIT. Short-term technical trading via the Robinhood MCP. Claude "executes autonomously in the Agentic account under the Autonomous Execution Mandate".
  - Market orders only during regular hours, never limit or stop orders, hard caps on size.
  - Mandatory `review_*_order` simulation before `place_*_order`.
  - A Claude Code `PreToolUse` hook (`mandate-order-guard.sh`) enforces the rules outside the model — [GitHub](https://github.com/Oft3r/agentic-trading-desk).
- Other Robinhood plus Claude autonomous agents: alidaftar1/robinhood-agent ~6★ ("rebalances a real portfolio" daily on Vercel) — [GitHub](https://github.com/alidaftar1/robinhood-agent); bakernyc/autonomous-trading-agent ~4★ — [GitHub](https://github.com/bakernyc/autonomous-trading-agent); jkspeaks/deterministic-trader ~4★ ("never allowed to make a trading decision") — [GitHub](https://github.com/jkspeaks/deterministic-trader).

**Options / 0DTE**
- **joncovington/MEICAgent.** ~7★, MIT, last push 2026-07-11. Autonomous Multiple-Entry Iron Condor on **0DTE** index options via tastytrade. **Claude Code runs the decision loop every few minutes.**
  - Paper shadow-trades 4 risk profiles against live quotes, with tastytrade's exact fee schedule.
  - Live loop defaults to dry-run until `enable_live_trading: true` — [GitHub](https://github.com/joncovington/MEICAgent).
- zer0dte/zer0dte: ~9★, 20 MCP tools for 0DTE SPX analysis — [GitHub](https://github.com/zer0dte/zer0dte).
- cobriensr/Options-Strike-Calculator: ~23★, AGPL. 0DTE SPX analytics — [GitHub](https://github.com/cobriensr/Options-Strike-Calculator).
- staskh/trading_skills: ~429★, MIT. "Claude powered advisor system for option traders" with IBKR portfolio, 23-tool MCP for Claude Desktop — [GitHub](https://github.com/staskh/trading_skills).
- jackson-cmd/zeus-options-terminal: ~526★. Options terminal with paper trading — [GitHub](https://github.com/jackson-cmd/zeus-options-terminal).

**Forex / gold / futures intraday and scalping**
- El-Bach/claude-trader: autonomous MT5 forex/gold (see the frameworks section above) — [GitHub](https://github.com/El-Bach/claude-trader).
- WilliamYi951208/trading-assistant: ~47★, MIT. Intraday gold-futures assistant (Al Brooks price action + SMC + order flow) — [GitHub](https://github.com/WilliamYi951208/trading-assistant).
- aQie20/claude-skill-scalping: ~1★. XAUUSD M1/M5/M15 scalping on an MT5 **demo** account via MetaTrader MCP — [GitHub](https://github.com/aQie20/claude-skill-scalping).
- zeroone-dots-ai/mt5-ai-trader: ~5★. MT5 momentum scalping with a Claude/GPT/Gemini loop — [GitHub](https://github.com/zeroone-dots-ai/mt5-ai-trader).
- mahmoud20138/Claude-Agent-Trader: ~3★. Claude Agent SDK, ICT/SMC, auto-executes via MT5 MCP — [GitHub](https://github.com/mahmoud20138/Claude-Agent-Trader).
- johnamcruz/futures-trading-harness: ~1★. Futures harness for Claude Code with a risk gate — [GitHub](https://github.com/johnamcruz/futures-trading-harness).

**Crypto / perps / prediction markets**
- **Julian-dev28/pathiel.** ~36★, MIT. Hyperliquid MCP server and Claude Code plugin with 30 tools. "**Real money.** A public install runs on Hyperliquid mainnet."
  - Every trade is a bracket order, sized by default at 3x leverage and 1% of equity per trade, with a risk gate (stop, size, 2R, liquidation).
  - Can be driven by the Claude Agent SDK — [GitHub](https://github.com/Julian-dev28/pathiel).
- **alsk1992/CloddsBot.** ~3,156★, MIT. "Claude + Odds". Claude is the primary of 8 LLM providers.
  - Covers 10 prediction markets plus 7 perp exchanges (up to 200x leverage), with 15-minute BTC Polymarket rounds.
  - "Defaults to dry-run mode". Risk engine with kill switch and daily loss limits. Exposes 121 skills as MCP tools — [GitHub](https://github.com/alsk1992/CloddsBot).
- **LainNet-42/polymarket-auto-trading-agent.** ~37★, MIT, last push 2026-02-24. Built on the **Claude Agent SDK** (`claude_agent_sdk.query()` launches Claude Code sessions).
  - Self-scheduling "hibernate" loop.
  - Self-reported result: "19 trades, 18 wins (94.7% win rate)" over 2 weeks — [GitHub](https://github.com/LainNet-42/polymarket-auto-trading-agent).
- **qrak/LLM_trader ("Semantic Signal").** ~143★, MIT, active 2026-12-06. Paper BTC/USDC on 4h candles with an Anthropic-compatible model and deterministic risk validation.
  - Reported 2026-09-20 → 2026-11-25 (67 days): **+0.71% gross** (fees not deducted) vs BTC −25.67%. 52.2% win rate (12W/11L). Per-trade Sharpe 0.31.
  - "Paper results do not establish profitability" — [GitHub](https://github.com/qrak/LLM_trader).
- Others:
  - Nanantass/Rothschild-Terminal: ~1★, five Claude agents for Bybit perp scalping — [GitHub](https://github.com/Nanantass/Rothschild-Terminal).
  - claudefi/claudefi: ~21★, last push 2026-01-11, going stale. Claude agents on Meteora, Solana, Hyperliquid and Polymarket — [GitHub](https://github.com/claudefi/claudefi).
  - Isk4R1oT/claude-quant: ~1★, Agent SDK orchestrator — [GitHub](https://github.com/Isk4R1oT/claude-quant).
  - dineshstack/crypto_bot: ~5★, multi-agent Claude pipeline — [GitHub](https://github.com/dineshstack/crypto_bot).
  - s0nderlabs/pragma: ~4★, Claude Code plugin to "scalp memecoins" — [GitHub](https://github.com/s0nderlabs/pragma).

### Inferences
- "Autonomous live trading with Claude" exists, but mostly in repos with under ~400 stars. The main live paths are Robinhood's official agentic MCP (FriesTrader, Oft3r, merjua14, alidaftar1), Hyperliquid mainnet (pathiel), MT5 (El-Bach) and tastytrade 0DTE (MEICAgent).
- The convergent design is "LLM proposes, code disposes": Claude picks or classifies, and deterministic code sizes, stops and enforces hours. The outliers deliberately remove guardrails (merjua14) or allow high leverage (CloddsBot up to 200x).
- None of the reported performance numbers is audited, and the samples are tiny (19 to 23 trades). The writer should not present any of them as evidence that Claude day trading is profitable.

### Gaps
- No independently verified live P&L for any Claude-driven day-trading repo was found.
- The 11k-star count of day-trader-skill (repo about 7 weeks old) could not be checked for organic versus inflated growth.
- The FINRA PDT rule change cited in day-trader-skill was not verified against FINRA.

## Which projects use Claude Code to build/backtest strategies, and which Claude Code skills/plugins/subagents exist for trading?

### Takeaway
QuantConnect/LEAN has the most mature Claude Code integration: an official remote MCP for coding, backtesting, optimizing and deploying to paper, plus a strong community MCP. MT5, NinjaTrader and Pine Script have community "build loop" MCPs. Freqtrade has a few small or stale MCPs. NautilusTrader, vectorbt and backtrader have essentially no notable Claude projects. There are dozens of trading skill packs, led by tradermonty/claude-trading-skills, which explicitly excludes automated trading and scalping.

### Cited Findings
- **QuantConnect/LEAN:**
  - Official QuantConnect/mcp-server (`claude mcp add --transport http quantconnect https://www.quantconnect.com/api/v2/mcp`): create projects, write and edit strategy files, run backtests, optimize, "deploy to paper trading" — [GitHub](https://github.com/QuantConnect/mcp-server).
  - taylorwilsdon/quantconnect-mcp: ~127★, MIT, active 2026-11-11. Compile, backtest, grid optimization and **live trading** tools (`create_live_algorithm`, `liquidate_live_algorithm`). Tools are annotated read-only, mutating or destructive so clients can require confirmation. HTTP binds to 127.0.0.1 and needs `MCP_AUTH_TOKEN` elsewhere — [GitHub](https://github.com/taylorwilsdon/quantconnect-mcp).
- **Freqtrade:**
  - kukapay/freqtrade-mcp: ~152★, MIT, last push 2025-12-06, going stale. Wraps the Freqtrade REST API, including `start_bot`/`stop_bot` — [GitHub](https://github.com/kukapay/freqtrade-mcp).
  - dasein108/freqtrade_dev_mcp: ~11★. Backtesting, hyperopt and market data for Claude — [GitHub](https://github.com/dasein108/freqtrade_dev_mcp).
  - yalcin/freqtrade-mcp: ~18★, GPL-3.0. Read-only codebase introspection to help LLMs write strategies — [GitHub](https://github.com/yalcin/freqtrade-mcp).
- **NautilusTrader:** only GwangPyo/NautilusTraderMCP (~2★) — [GitHub](https://github.com/GwangPyo/NautilusTraderMCP).
- **vectorbt / backtrader / backtesting.py:** only tiny repos:
  - Viprasol-Tech/claude-backtesting-skills: ~0★, MIT. Claude Code skills for backtesting.py, vectorbt and backtrader — [GitHub](https://github.com/Viprasol-Tech/claude-backtesting-skills).
  - singhvedant/vectorbt-ai-tool: ~0★ — [GitHub](https://github.com/singhvedant/vectorbt-ai-tool).
  - 410417122/ashare-ai: ~21★. A-share Claude Code skill with Tushare + Backtrader — [GitHub](https://github.com/410417122/ashare-ai).
- **Trade-With-Claude/cbt-framework.** ~78★, MIT, last push 2026-02-20, going stale. "Backtesting framework for Claude Code – from idea to live trading": 21 commands, Monte Carlo, IS/OOS Sharpe, 3 free MCP data servers. Live trading defaults to paper, with a drawdown kill switch and max position size — [GitHub](https://github.com/Trade-With-Claude/cbt-framework).
- **MT5 / NinjaTrader / Pine build loops:**
  - masdevid/mt5-quant ~57★ — [GitHub](https://github.com/masdevid/mt5-quant).
  - PHUICMT/mcp-mt5 ~20★ (compile, deploy, backtest EAs) — [GitHub](https://github.com/PHUICMT/mcp-mt5).
  - CtpN3m01/mcp-metaeditor ~6★ — [GitHub](https://github.com/CtpN3m01/mcp-metaeditor).
  - tbraman-dev/nt8-mcp ~37★ ("eyes and a build loop for NinjaScript") — [GitHub](https://github.com/tbraman-dev/nt8-mcp).
  - cklose2000/pinescript-mcp-server ~106★ — [GitHub](https://github.com/cklose2000/pinescript-mcp-server).
- **Other backtest-capable MCPs and skills:**
  - wshobson/maverick-mcp: ~738★. Rule-based strategy templates and Monte Carlo — [GitHub](https://github.com/wshobson/maverick-mcp).
  - koreal6803/finlab-ai: ~428★. "Official FinLab skill: backtest Taiwan and U.S. stocks with Claude Code" — [GitHub](https://github.com/koreal6803/finlab-ai).
  - Miasyster/QuantGPT: ~530★, MIT. LLM alpha factory submitting to WorldQuant — [GitHub](https://github.com/Miasyster/QuantGPT).
  - Superior-Trade/superior-skills: ~235★. Build, backtest and deploy on Hyperliquid — [GitHub](https://github.com/Superior-Trade/superior-skills).
  - Krexa-xyz/skills: ~119★. Backtest and paper-trade — [GitHub](https://github.com/Krexa-xyz/skills).
  - 0xbet-ai/QuantDesk: ~25★, AGPL — [GitHub](https://github.com/0xbet-ai/QuantDesk).
- **Skill and plugin packs:**
  - **tradermonty/claude-trading-skills**: ~10,067★, MIT, active 2026-12-06. Market regime, VCP screener, drawdown circuit breaker, journaling. "The goal is not to outsource buy/sell decisions to AI ... not designed for fully automated trading, signal outsourcing, or short-term scalping" — [GitHub](https://github.com/tradermonty/claude-trading-skills).
  - himself65/finance-skills: ~3,652★ — [GitHub](https://github.com/himself65/finance-skills).
  - agiprolabs/claude-trading-skills: ~621★, 68 skills — [GitHub](https://github.com/agiprolabs/claude-trading-skills).
  - MobiusQuant/OpenMobius-skill: ~745★, ICT/SMC — [GitHub](https://github.com/MobiusQuant/OpenMobius-skill).
  - zubair-trabzada/ai-trading-claude: ~350★, 16 skills and 5 parallel agents. "Does NOT execute trades" — [GitHub](https://github.com/zubair-trabzada/ai-trading-claude).
  - roman-rr/trading-skills: ~133★ — [GitHub](https://github.com/roman-rr/trading-skills).
  - DaviddTech/ai-trading-agent: ~106★ — [GitHub](https://github.com/DaviddTech/ai-trading-agent).
  - jmanhype/claude-code-plugin-marketplace: ~29★ — [GitHub](https://github.com/jmanhype/claude-code-plugin-marketplace).
  - Exchange-official skill packs: okx/agent-skills — [GitHub](https://github.com/okx/agent-skills); 59 skills inside kraken-cli — [GitHub](https://github.com/krakenfx/kraken-cli); Bitget agent-skill — [GitHub](https://github.com/Bitget-AI/agent_hub).
- **Claude Code mechanisms used in these repos:**
  - Plugin marketplaces (`/plugin marketplace add ...`): day-trader-skill, pathiel, NinjaTrader, hypergrok, bytx — [day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill); [hypergrok](https://github.com/galleonlabs/hypergrok-trading-desk).
  - Subagents: hypergrok ships 7 — [GitHub](https://github.com/galleonlabs/hypergrok-trading-desk).
  - Hooks: Oft3r PreToolUse order guard — [GitHub](https://github.com/Oft3r/agentic-trading-desk).
  - `claude -p` headless runs: newswave, merjua14 — [newswave](https://github.com/AskElira/newswave).
  - `/loop` for always-on agents: trayd — [GitHub](https://github.com/trayders/trayd-mcp).
  - Claude Routines: smetaninatv — [GitHub](https://github.com/smetaninatv/the-bull-claude-trading-routine).

### Inferences
- For a day trader who wants Claude Code to build and backtest strategies with a path to paper or live, QuantConnect (official MCP) is the most production-ready choice. Elsewhere it is mostly DIY: MT5 MCPs, NinjaTrader `nt8-mcp`, Freqtrade MCPs.
- The skill-pack ecosystem is large but mostly analysis or "process" tooling. The most popular pack disclaims automation and scalping outright.

### Gaps
- Backtest quality in these packs (look-ahead bias, fees, slippage) was not assessed beyond what READMEs state. jackson-cmd's minute-stamped news replay is the only one that explicitly addresses look-ahead bias.
- No Claude projects of note were found for NautilusTrader, vectorbt PRO or Zipline.

## What safety features do these projects include?

### Takeaway
Common safeguards: paper or sandbox by default, dry-run-first order flow, human confirmation per order (sometimes enforced server-side or by a Claude Code hook), notional/position/daily-loss caps, deterministic risk gates outside the LLM, kill switches, and "arm" gates. Notable exceptions: tastytrade's official server defaults to production, merjua14 deliberately skips permissions with real money, and several self-hosted servers bind without authentication.

### Cited Findings
- **Paper or sandbox by default:**
  - Alpaca official: `ALPACA_PAPER_TRADE=true` — [GitHub](https://github.com/alpacahq/alpaca-mcp-server).
  - Webull official: UAT sandbox — [GitHub](https://github.com/webull-inc/webull-openapi-mcp).
  - code-rabi IBKR: `IB_PAPER_TRADING` switch, README advises paper first — [GitHub](https://github.com/code-rabi/interactive-brokers-mcp).
  - pedrobraiti/agentic-trading-mcp: `IBKR_TRADING_MODE=paper` (a label only; real money depends on which account the gateway is logged into) and `TRADING_DRY_RUN=true` — [GitHub](https://github.com/pedrobraiti/agentic-trading-mcp).
  - kraken-cli paper — [GitHub](https://github.com/krakenfx/kraken-cli).
  - bytx paper by default — [GitHub](https://github.com/byttrade/bytx-skills).
  - day-trader-skill `"paper": true` — [GitHub](https://github.com/Jakeschincariol/day-trader-skill).
  - Alzarak paper $100K — [GitHub](https://github.com/Alzarak/trading-bot).
  - cbt-framework paper — [GitHub](https://github.com/Trade-With-Claude/cbt-framework).
  - CloddsBot dry-run — [GitHub](https://github.com/alsk1992/CloddsBot).
  - MEICAgent dry-run until `enable_live_trading: true` — [GitHub](https://github.com/joncovington/MEICAgent).
- **Counter-example:** tastytrade official defaults to PRODUCTION. Its reason: "a default that cannot do the job is not a safe default", because the sandbox lacks market data. It mitigates with a startup banner and an `environment` field on every order result — [GitHub](https://github.com/tastytrade/tastytrade-mcp).
- **Human confirmation and staged orders:**
  - IBKR's official connector drafts orders for approval in IBKR; "Claude never submits orders directly" — [Claude connector](https://claude.com/connectors/interactive-brokers).
  - Bybit official requires a separate approval form per write — [GitHub](https://github.com/bybit-exchange/trading-mcp).
  - NinjaTrader skills "propose orders and never submit them" — [GitHub](https://github.com/NT-NinjaTrader/mcp-skills).
  - day-trader-skill: type yes in chat, plus set the broker tool to "Needs approval" in Claude so Claude's own "Allow once / Deny" card is a second check — [GitHub](https://github.com/Jakeschincariol/day-trader-skill).
  - bytx: one-time confirm token enforced in the server — [GitHub](https://github.com/byttrade/bytx-skills).
  - LangAlpha: staged orders confirmed in the broker's app — [GitHub](https://github.com/ginlix-ai/LangAlpha).
  - smetaninatv: only risk-reducing actions are automatic — [GitHub](https://github.com/smetaninatv/the-bull-claude-trading-routine).
- **Dry-run-first order flow:**
  - ferdousbhai/tasty-agent: every order goes to the broker as a dry run first, and any warning refuses it — [GitHub](https://github.com/ferdousbhai/tasty-agent).
  - Oft3r: mandatory `review_*_order` before `place_*_order` — [GitHub](https://github.com/Oft3r/agentic-trading-desk).
  - Webull: preview tools — [GitHub](https://github.com/webull-inc/webull-openapi-mcp).
- **Hard caps and limits:**
  - Webull: per-order notional (USD 10,000 default) and quantity (1,000) caps, plus a symbol whitelist — [GitHub](https://github.com/webull-inc/webull-openapi-mcp).
  - pedrobraiti: `MAX_ORDER_VALUE` and `MAX_DAILY_VALUE`, with a loud warning if live trading is armed and no daily cap is set — [GitHub](https://github.com/pedrobraiti/agentic-trading-mcp).
  - El-Bach: 1% per trade and a 2% total open-risk ceiling — [GitHub](https://github.com/El-Bach/claude-trader).
  - pathiel: 3x leverage and 1% of equity per trade by default, mandatory stop and target — [GitHub](https://github.com/Julian-dev28/pathiel).
  - scott-bot: −1%/+2% brackets, flat by 3:55 PM — [GitHub](https://github.com/slathrop06/scott-bot-trader).
  - LainNet: max price and position limits in `place_order` — [GitHub](https://github.com/LainNet-42/polymarket-auto-trading-agent).
- **Deterministic risk layer outside the LLM:**
  - Alzarak: "all recommendations pass through deterministic Python risk checks" — [GitHub](https://github.com/Alzarak/trading-bot).
  - newswave: Claude only classifies — [GitHub](https://github.com/AskElira/newswave).
  - FriesTrader: `risk_rules.json` + scripts — [GitHub](https://github.com/YizhiSong/FriesTrader).
  - qrak: deterministic validation — [GitHub](https://github.com/qrak/LLM_trader).
  - jkspeaks/deterministic-trader: "never allowed to make a trading decision" — [GitHub](https://github.com/jkspeaks/deterministic-trader).
- **Enforcement outside the prompt:**
  - Oft3r: Claude Code `PreToolUse` hook, because "prose addressed to the model" enforces nothing — [GitHub](https://github.com/Oft3r/agentic-trading-desk).
  - hypergrok: a "backstop hook that asks before likely exchange writes", while warning that skills alone don't enforce exchange permissions — [GitHub](https://github.com/galleonlabs/hypergrok-trading-desk).
  - CharmingSteve/agent-provost: ~6★, AGPL. "Compliance firewall for Alpaca MCP", with logging and a kill-switch — [GitHub](https://github.com/CharmingSteve/agent-provost).
- **Kill switches, arm gates, staged go-live:**
  - newswave: non-resettable kill switch, plus an arm gate tied to the test suite — [GitHub](https://github.com/AskElira/newswave).
  - CloddsBot: circuit breaker and daily loss limits — [GitHub](https://github.com/alsk1992/CloddsBot).
  - cbt-framework: drawdown kill switch — [GitHub](https://github.com/Trade-With-Claude/cbt-framework).
  - FriesTrader: minimum dry-run cycles before live — [GitHub](https://github.com/YizhiSong/FriesTrader).
  - scott-bot: says watch paper for 2–4 weeks first — [GitHub](https://github.com/slathrop06/scott-bot-trader).
- **Anti-patterns and security warnings:**
  - merjua14 runs real money with `--dangerously-skip-permissions` and no approval prompts — [GitHub](https://github.com/merjua14/ai-momentum-trader).
  - Twelve Data self-host serves `/mcp` unauthenticated on 0.0.0.0 by default — [GitHub](https://github.com/twelvedata/mcp).
  - maverick-mcp HTTP has no auth (binds localhost) — [GitHub](https://github.com/wshobson/maverick-mcp).
  - Alpaca warns against exposing the server publicly with API keys — [GitHub](https://github.com/alpacahq/alpaca-mcp-server).
  - Oft3r sources news from a "validated source to avoid prompt injection risks" — [GitHub](https://github.com/Oft3r/agentic-trading-desk).
  - newswave passes news to `claude -p` on stdin, never on the command line — [GitHub](https://github.com/AskElira/newswave).
- **Disclaimers are near-universal.** Examples: "Not financial advice", "Most people who day trade lose money" ([day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill)); no-liability notice ([ariadng MT5](https://github.com/ariadng/metatrader-mcp-server)); "Not intended for real trading" ([ai-hedge-fund](https://github.com/virattt/ai-hedge-fund)); and Anthropic's own "Nothing in this repository constitutes investment ... advice" ([anthropics/financial-services](https://github.com/anthropics/financial-services)).

### Inferences
- The most robust designs combine three layers: (1) broker-side or server-side limits and approvals (IBKR staging, Bybit approval form, Webull caps), (2) deterministic risk code between Claude and the order tool, and (3) a Claude Code permission setting ("Needs approval") or a PreToolUse hook. Prompt-only rules are explicitly called insufficient by several authors.
- Prompt injection through news and web content is a recognized but rarely mitigated risk for autonomous day-trading agents. Only a few repos address it explicitly.

### Gaps
- No third-party security audit of any of these MCP servers was found.
- Server-side limits for Robinhood's agentic account were not confirmed (page blocked) beyond "a separate account funded with an amount reserved for the agent".
- How the official IBKR connector's approval flow behaves for rapid intraday orders (latency, batch approval) is undocumented in the sources retrieved.
- Brazil/B3-specific Claude trading projects (MT5/Nelogica/Profit NTSL skills and similar) were seen only incidentally and were not evaluated here. They are probably covered by another researcher's notes.
