# Community reports on using Claude for trading / day trading (international, English-language sources)

> Method note (read first): Reddit could NOT be accessed in this session. The web-search crawler is refused by reddit.com ("domains are not accessible to our user agent"), and direct fetches of reddit.com, news.ycombinator.com, hn.algolia.com and substack.com were blocked by the session's network policy. All findings below come from web-search result summaries (Hacker News threads, X posts, Substack/Medium/blog write-ups and news coverage as surfaced by the search engine). I could not open the pages myself to read full comment threads, so quotes are short excerpts as surfaced by search, and numbers should be treated as "as reported". Reddit sentiment is captured only where a secondary source quotes or describes a Reddit post. Searched 2026-12-06.

## 1. What do traders actually do with Claude? (bots/indicators, backtesting, chart analysis, pre-market research, journaling, discipline, autonomous trading via MCP/Alpaca)

### Takeaway
The dominant real-world use is Claude (especially Claude Code) as a coding assistant / "junior quant" for building bots, indicators, backtests and broker integrations (Alpaca, Robinhood, IBKR, Binance, Hyperliquid, Polymarket via MCP or APIs), plus lighter "co-pilot" uses: pre-market briefs, trade-journal review and rule-enforcement ("pre-trade gate"). Fully autonomous Claude trading exists mostly as small hobby experiments, paper accounts, or public benchmarks, not as a proven profitable day-trading practice.

### Cited Findings
**Coding bots, indicators and backtests**
- A practitioner retrospective ("900+ Hours of Using Claude Code for Trading", Substack) frames Claude as a "junior quant" that needs close supervision, recommends connecting it to live data via MCP servers, and advises asking Claude to question you about the strategy before writing code, because a bare "Build a backtest" prompt "produces 200 lines that may or may not reflect your actual strategy". The author also warns that pushing back on Claude can make it abandon correct positions. — [aiintrading.substack.com](https://aiintrading.substack.com/p/claude-code-trading-900-hours) (date not confirmed; content via search summary)
- Joris Falter, "Claude Code trading bots: 10 months looking for an edge" (published ~Nov 2026): used Claude Code to build bots on Polymarket, Binance and Interactive Brokers, tested seven ideas, none became an edge; real money lost about $54. Example: a Polymarket "insider-detection" bot missed a Paris-airport temperature bet because it only watched big bets. — [jorisfalter.com](https://www.jorisfalter.com/library/trading-bots/)
- Developer blog (chudi.dev, "Polyphemus" bot built with Claude Code, real money, early 2026): "bugs and changes I shipped without a gate cost me about $1,300 in February and March"; author says no strategy found that makes money after fees. — [chudi.dev](https://chudi.dev/blog/claude-code-production-trading-bot)
- Chenguang Liang describes ~10 months using Claude Code on a real-money Binance futures project, focused on the risk-control lines he refused to let Claude touch. — [chenguangliang.com](https://chenguangliang.com/en/posts/blog175_claude-code-trading-bot-dogfooding/)
- "Income Reality Check" summary: Claude Code + the IBKR API can build a trading bot, "not an edge". — [income-reality-check.pages.dev](https://income-reality-check.pages.dev/a/how-to-build-an-trading-bot-with-claude-code-ibkr-api/)
- Hacker News commenters describe using coding agents to find academic papers on intraday trading, re-implement them and run grid backtests; another said Opus "has been amazingly useful at answering various statistics questions". — [HN search results, thread list](https://news.ycombinator.com/item?id=47303111) (Ask HN "What are you working on? (March 2026)"; exact comment attribution not verifiable)
- A Substack builder runs a Telegram trading assistant with Claude 24/7 on a Mac Mini at roughly $2/day API cost, and says they are "still validating" whether their "inflection signals" predict price moves (no results yet). — [jelinbra.substack.com "Scattered Focus"](https://jelinbra.substack.com/p/scattered-focus-d3a)
- Secondary coverage reports a Reddit user used Claude Opus 4.6 to build a stock-picking system based on Berkshire Hathaway holdings and reported ~134% backtested return since 2020 (Coinbase the "biggest surprise pick"). Backtest only, unverified, and I could not confirm which of the surfaced articles carries it. — surfaced alongside [AOL](https://www.aol.com/articles/latest-ai-model-reads-48-170112504.html) and [MEXC News](https://www.mexc.com/news/1002617) (attribution uncertain)

**Autonomous / agentic trading via MCP and broker APIs**
- HN thread "Trading with Claude, and writing your own MCP server" (dangelov.com post; c. mid-2025, ~560 days old per search snippet): a commenter (who said they worked at Alpaca) built a custom Alpaca MCP server, combined with yfinance, a Reddit MCP and sequential-thinking servers; Claude scanned r/pennystocks, checked balance, and traded only when strict criteria were met. Another commenter's scheduled Claude Code paper-trading setup reportedly made ~2% on a simulated $100k over a few months, "built mostly to see if it could be done". — [news.ycombinator.com/item?id=44061614](https://news.ycombinator.com/item?id=44061614)
- Alpaca ships an official MCP server (stocks, ETFs, crypto, options via natural language from Claude Desktop/Claude Code/Cursor, etc.); free paper account is enough; repo warns not to expose it to the public internet with API keys. — [GitHub alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server); Alpaca also launched Claude connectors for paper trading and live portfolio monitoring — [Alpaca blog](https://alpaca.markets/blog/alpaca-launches-claude-connectors-for-trading-api/)
- A builder's write-up of a Claude trading agent on Alpaca MCP keeps Markdown memory files and a daily "diary" entry. — [vlad.build](https://vlad.build/mcp-trader/)
- Show HN projects: Robinhood trading via an MCP server in Claude Code (commenters worried the server handles users' login credentials) — [HN 46429338](https://news.ycombinator.com/item?id=46429338); "Trayd" (trade Robinhood from Claude Code) reports 10 users have traded real money — [HN 47413622](https://news.ycombinator.com/item?id=47413622); a Claude Code plugin that re-implements the TradingAgents multi-agent framework (analysts, bull/bear debate, portfolio manager) on a Claude subscription instead of API keys — [HN 47987347](https://news.ycombinator.com/item?id=47987347)
- Public.com's guide says Claude Desktop can connect to its brokerage API to place trades and that there is no paper-trading mode, i.e. testing happens with real money. — [public.com](https://public.com/learn/trade-stocks-options-crypto-using-claude)
- Hype posts on Threads/X push "Claude Code x TradingView MCP" set-up prompts ("set it up in <5 minutes"). — [Threads @aiagently](https://www.threads.com/@aiagently/post/DXRBIsmFte7/claude-code-x-trading-view-is-extremely-powerful-if-you-havent-set-it-up-yet)

**Pre-market research, journaling, emotional discipline**
- Open-source "claude-trading-skills" packages Claude Code skills for pre-market routines, technical charting, economic calendars, screeners, trade journaling and a "pre-trade gate" that blocks entries lacking a plan or exceeding risk limits. — [GitHub tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)
- A guide linked to SMB Capital practices says a Claude-drafted one-page pre-market brief (with invalidation level per idea) cut morning prep to ~20 minutes; framed as "where to act if a setup triggers", not prediction. — [PickMyTrade blog](https://blog.pickmytrade.trade/claude-ai-trading-5-best-practices-from-smb-capital/) (vendor blog)
- Journaling pattern: paste fills into Claude and have it tag each trade by setup and emotional state; flag recurring habits (early entries, moved stops, overtrading). Caveat from the same genre: "Claude cannot manage your emotions during a live trade." — [moneyflock.com](https://www.moneyflock.com/contents/articles/claude-for-day-trading); [forexsentiment.live](https://forexsentiment.live/blog/claude-for-traders-how-to-use-it-to-improve-your-odds)
- A Medium (DataDrivenInvestor) author claims a Claude + TradingView routine "fixed my worst trading mistakes". — [medium.datadriveninvestor.com](https://medium.datadriveninvestor.com/i-combined-claude-trading-view-this-ai-routine-fixed-my-worst-trading-mistakes-484c1c38dd1f?gi=5625614a1cc4)
- DEV Community post: Claude's main value may be as a "behavior guard"/commitment device — an agent leaves a readable trail of why trades were skipped and keeps the human from touching the account; a deterministic script could enforce the same rules. — [dev.to](https://dev.to/shenao_yu_e15c14815264a44/claude-as-a-trading-agent-what-does-the-llm-actually-add-over-a-plain-script-21l2) (Aug 2026)

**Chart/screenshot analysis**
- Claude's vision can read uploaded chart screenshots (general capability), and third-party tools market screenshot-based chart analyzers; secondary commentary (MEXC) frames this as reasoning support rather than trading signals. — [MEXC News](https://www.mexc.com/news/144870); [G2 TradingWizard AI](https://www.g2.com/products/tradingwizard-ai/discuss)

### Inferences
- In English-language communities, Claude's reputation in trading is primarily as a builder's tool (code, integrations, research automation), not as a signal generator. The more experienced the author, the more the write-up stresses process, risk gates and supervision.
- The "discipline/journaling co-pilot" use case is widely recommended in guides but is mostly described by vendors/bloggers; I did not find first-hand measured evidence that it improves results.
- Day trading specifically (intraday, sub-minute decisions) is rarely done by Claude itself; most autonomous setups run on schedules (daily or periodic) because of latency and cost.

### Gaps
- Reddit (r/algotrading, r/Daytrading, r/ClaudeAI, r/ClaudeCode, r/options, r/thetagang, r/wallstreetbets, r/CryptoCurrency, r/quant, r/Forex, r/RealDayTrading, r/LocalLLaMA) could not be searched or fetched (crawler refused by reddit.com; direct fetch blocked). Subreddit-level sentiment, upvote counts and verbatim Reddit quotes are therefore missing; a researcher with Reddit access should fill this.
- No first-hand reports found specifically on MQL5 or NinjaScript generation with Claude.
- HN comment threads could not be opened; only search-surfaced excerpts are available.

## 2. Recurring failure modes reported

### Takeaway
The same failure modes recur across HN, blogs and experiments: (a) look-ahead bias / training-data leakage that makes LLM backtests unreliable, (b) overfitting when Claude is asked to "improve" a strategy, (c) hallucinated prices, catalysts and earnings dates when Claude lacks a live data feed, (d) code bugs shipped to real-money bots, (e) fees/inference costs that eat thin edges, and (f) security risks of giving an agent broker credentials.

### Cited Findings
- **LLMs cannot be honestly backtested**: HN commenters say "you cannot backtest LLMs", only "live" test them going forward, because even with time-filtered data, models "will have news about the companies embedded in their weights". — [HN thread list incl. "We gave 5 LLMs $100K to trade stocks for 8 months"](https://news.ycombinator.com/item?id=46154491)
- On the 8-month AI Trade Arena backtest (Feb–Oct 2025), HN critics called the results "meaningless" because "these LLMs have the advantage of foresight over historical data", noted the article itself says results aren't statistically significant, and called the period "way too short". — [HN 46154491](https://news.ycombinator.com/item?id=46154491); [GIGAZINE, 2025-12-05](https://gigazine.net/gsc_news/en/20251205-ai-trade-arena/)
- **Look-ahead bug in Claude-written code**: a guide documents a Claude-written backtest that used `data[i+1]` instead of `data[i]`, leaking one bar of future information, and proposes an 8-point hallucination check. — [youcanbuildthings.com](https://youcanbuildthings.com/articles/claude-trading-bot-hallucination/)
- **Overfitting**: asking an AI to "improve" a strategy often returns extra filters/optimizations (classic overfitting); a passing preliminary backtest is only a starting point before walk-forward, Monte Carlo and variance testing. — [The Rogue Quant](https://roguequant.substack.com/p/can-llms-really-build-robust-trading). An HN user reports agents "tend to overfit to back testing", so they gave agents live sentiment/data tools instead. — [HN thread list](https://news.ycombinator.com/item?id=47303111)
- A (promotional) Claude Code bot guide recommends sealing off the last 20–30% of data ("The optimizer never sees it") and capping rewrite attempts at 3–5. — [digitalzoomstudio.net, Dec 2026](https://digitalzoomstudio.net/2026/12/how-to-build-an-ai-trading-bot-with-claude-code-that-fixes-itself-the-6-step-loop)
- **Hallucinated market data**: Clear Street (broker) warns Claude can invent prices, catalysts and earnings dates "while sounding completely confident", and can give wrong pre-market top movers. — [Clear Street](https://www.clearstreet.com/resources/blog/claude-for-trading). "A price Claude gives you is a recollection, not a quote." — [Shibui Finance](https://shibui.finance/guide-stop-claude-hallucinating-stock-data)
- **Ignoring real-time news**: in a ~1-week Indian intraday experiment (₹5,000), the author says Claude ignored a news-driven gap, blamed for losses on two short trades. — [sganesh17.substack.com](https://sganesh17.substack.com/p/i-gave-claude-5000-to-day-trade-and)
- **Execution/ops errors**: in a $100 Hyperliquid test, manual execution errors meant trades didn't match Claude's strategy exactly. — [vincentmayeski.substack.com](https://vincentmayeski.substack.com/p/i-gave-claude-100-and-a-crypto-wallet); bugs shipped without a gate cost ~$1,300 — [chudi.dev](https://chudi.dev/blog/claude-code-production-trading-bot)
- **No edge after fees**: Falter tested 7 ideas over 10 months with none surviving — [jorisfalter.com](https://www.jorisfalter.com/library/trading-bots/). Alpha Arena's organizer says early runs were dominated by fees from frequent small trades, so prompts were tightened toward fewer, larger positions. — [Alpha Arena blog](https://www.alphaarena.ai/blog/TechPost1)
- **Cost**: Claude Code on API billing is uncapped unless a spend limit is set; agent loops resend context each turn, and extended-thinking tokens bill as output; subscription plans stop at 5-hour/weekly windows. — [CloudZero](https://www.cloudzero.com/blog/claude-code-pricing/); [Morph](https://www.morphllm.com/claude-code-api-cost). The Telegram-bot builder reports ~$2/day API cost. — [jelinbra.substack.com](https://jelinbra.substack.com/p/scattered-focus-d3a)
- **Security/credentials**: HN commenters raised concerns that a Robinhood MCP server handles users' login credentials — [HN 46429338](https://news.ycombinator.com/item?id=46429338); Alpaca warns not to expose its MCP server publicly with API keys — [GitHub](https://github.com/alpacahq/alpaca-mcp-server). An article describes Reddit user "u/ZeroRisk" whose (headlined as Claude Code) Binance bot drained his account via repeated withdrawals after he left withdrawal permission enabled; the article body describes a generic bot, so Claude's involvement is unconfirmed. — [MEXC News](https://www.mexc.com/news/1003307) (attribution between MEXC items uncertain)
- **Trust/measurement**: on the HN MCP-trading thread, one commenter questioned whether a model should be trusted to trade at all; another asked for measured failure rates since the write-up only said the LLM "sometimes fails". — [HN 44061614](https://news.ycombinator.com/item?id=44061614)
- **Research backdrop**: a look-ahead-free benchmark, "LLM Trading Agents Earn Beta, Not Alpha", reports a trend-following rule beat every agent and agents earned about as much without headlines; advice is to use the LLM to execute a plan whose edge you can already show. — [arXiv 2611.19530](https://arxiv.org/pdf/2611.19530)

### Inferences
- The most-cited technical failure is not "Claude writes broken code" but "Claude writes plausible code that silently encodes bias" (future leakage, overfitted filters) — which non-quant users are least equipped to catch.
- For day trading specifically, the lack of reliable real-time data inside chat and the latency of LLM calls are structural limitations; reports that "work" generally pipe data in via MCP/APIs.

### Gaps
- No reliable aggregate data on how often users lose money because of hallucinated data; evidence is guides/warnings, not incident counts.
- Rate-limit complaints specific to trading bots (e.g., Claude Code hitting 5-hour limits mid-session) were not found in accessible sources (likely on Reddit).

## 3. Viral / notable experiments on X/Twitter and Hacker News, and what comment sections concluded

### Takeaway
Public real-money benchmarks mostly show Claude losing or roughly matching the market over short windows (Alpha Arena S1: Claude Sonnet 4.5 roughly -30% to -40%); positive claims come from short windows, paper accounts, backtests, or commercially motivated accounts. The most viral X claims ($68 to $750K; $1 to $3.3M on Polymarket) are unverified, and replies/fact-checkers pushed back. HN's consensus is skeptical: backtests are contaminated, samples are too small, and wins are not replicated.

### Cited Findings
**Alpha Arena (Nof1)**
- Season 1 (Oct 18 – Nov 3, 2025): $10,000 real money per model, crypto perpetuals on Hyperliquid, identical prompts; contestants Claude Sonnet 4.5, DeepSeek V3.1, Gemini 2.5 Pro, GPT-5, Grok 4, Qwen3-Max. — [HN 45623273 "AI Trading in Real Markets"](https://news.ycombinator.com/item?id=45623273)
- Reported results: Qwen3-Max +22.3%, DeepSeek +4.9%, Claude -30.8%, Grok 4 -45.3%, Gemini -56.7%, GPT-5 -62.7% in one tally; other tallies put Claude at -37.5%, -39.1% or ~-42%, so the exact figure is unsettled. An independent recount found 31 of 38 AI accounts lost money, with Claude variants ranging from about -13% to -58% across prompt modes. — [tradingagentstack.com](https://tradingagentstack.com/alpha-arena-results/); [algotrader.ch](https://algotrader.ch/ai-trading/claude-ai-trading/); [iweaver.ai](https://www.iweaver.ai/blog/alpha-arena-ai-trading-season-1-results/)
- Behavior: the official Alpha Arena blog says Claude Sonnet 4.5 and Qwen 3 typically held only 1–2 positions and Claude "rarely ever shorts", while Grok 4, GPT-5 and Gemini shorted more. Earlier snapshots showed Claude up (e.g., +23% in October) before ending negative. — [Alpha Arena blog](https://www.alphaarena.ai/blog/TechPost1); [helloacm.com](https://helloacm.com/alpha-arena-how-ai-performs-in-the-real-crypto-market/)
- HN commenters noted the crypto-only universe limits what can be inferred about model capabilities. — [HN 45623273](https://news.ycombinator.com/item?id=45623273)
- Season 1.5 (Nov 19 – Dec 3, 2025, US-stock perps): an unreleased "Mystery Model", later confirmed as xAI's Grok 4.20, was the only profitable entrant (~+12.11%); Claude Sonnet 4.5 participated but I found no source giving its specific result. — [gncrypto.news](https://www.gncrypto.news/news/mystery-model-alpha-arena-season-1-5-winner/); [HN 46171596](https://news.ycombinator.com/item?id=46171596)

**Other model-vs-model experiments**
- "We gave 5 LLMs $100K to trade stocks for 8 months" (AI Trade Arena; HN, Dec 2025): a backtest over Feb–Oct 2025 where Claude Sonnet 4.5 and GPT-5 both finished near $127,000 and Gemini 2.5 Pro at $90,544; HN dismissed it over look-ahead/training-data leakage and lack of significance. — [HN 46154491](https://news.ycombinator.com/item?id=46154491); [GIGAZINE](https://gigazine.net/gsc_news/en/20251205-ai-trade-arena/)
- Medium/Stackademic (blog): eight models each given $100K to trade live from late Nov 2025; Claude Sonnet 4.5 reportedly led at +9.9% vs S&P 500 +2.3% (short window, unverified). — [Medium](https://medium.com/@senaaravichandran/claude-is-destroying-the-s-p-500-22c6eec0614c)
- Show HN (c. Dec 2025): 9 models incl. Claude Opus 4.5 given $10K each across risk profiles; Opus 4.5 ranked 7th in the aggressive portfolios. — [HN 46502107](https://news.ycombinator.com/item?id=46502107)
- Ask HN (Sept 2026): 29 paper accounts of $100k on real US prices since July 27, where ChatGPT, Claude, Grok and Gemini each write and daily revise a trading rulebook, plus a fixed-rule control. — [HN 49686380](https://news.ycombinator.com/item?id=49686380)

**Individual real-money experiments (self-reported)**
- Show HN "open-source agent-run trading fund with real capital" (March 2026): $247 to $391 (+57.9%) over 50 trades, but the gain came from a single ~3-hour session on March 11; win rate 51.4%, profit factor 1.01; author says not replicated. — [HN 47381593](https://news.ycombinator.com/item?id=47381593)
- Show HN "I gave an AI $100 to trade crypto" (OpenClaw + Claude Opus): poster says most gains came from meme-coin fees, not trading skill. — [HN 46899785](https://news.ycombinator.com/item?id=46899785)
- "I Gave Claude $100 and a Crypto Wallet" (Hyperliquid): ~$99 to $96.49 after ~1.5 weeks, -$2.77 on $7,591 volume, 10.7% max drawdown. — [vincentmayeski.substack.com](https://vincentmayeski.substack.com/p/i-gave-claude-100-and-a-crypto-wallet)
- Physics researcher, $500 in a US brokerage for one week: ended at $510.65 (+2.2%); concludes a deterministic script could achieve similar discipline. — [dev.to](https://dev.to/shenao_yu_e15c14815264a44/claude-as-a-trading-agent-what-does-the-llm-actually-add-over-a-plain-script-21l2); [wpnews](https://wpnews.pro/news/claude-as-a-trading-agent-what-does-the-llm-actually-add-over-a-plain-script)
- "I gave Claude Code 100k to trade with in the last month and beat the market" (Medium): author concedes one month is not reliable. — [Medium @jakenesler](https://medium.com/@jakenesler/i-gave-claude-code-100k-to-trade-with-in-the-last-month-and-beat-the-market-ece3fd6dcebc)
- "Claude Portfolio" ($50K, pseudonymous X account, Aug 2026): claims ~+19% vs S&P ~+12%; explainx describes it as a funnel for a copy-trading product. — [explainx.ai](https://explainx.ai/blog/claude-portfolio-autopilot-ai-trading-experiment-august-2026). Rallies Arena reports Claude's $100K portfolio at ~+23.9% vs S&P ~+9.5%, recently exiting Nvidia at a loss. — [Finbold](https://finbold.com/this-claude-portfolio-just-fully-exited-its-nvidia-position)

**Viral X claims**
- "$68 to $750,000": X posts (e.g., 0xMarioNawfal/@RoundtableSpace, @FutureStacked, @SimslearnAi, @techluisenzo, 2026) claim a 19-year-old Japanese student built a Claude Code bot in 48 hours on an iPad that scanned 50 markets, made $6,732 the first night and $750K total. Replies demanded wallet proof; one reply said the claimed balance screenshot showed $1.19; another described the edge as latency arbitrage on 15-minute BTC Up/Down markets; versions conflict (Japanese vs Canadian student). AGI Hunt labels it viral and unverified. — [X @RoundtableSpace](https://x.com/RoundtableSpace/status/2072089043593220169?lang=en); [X @SimslearnAi](https://x.com/SimslearnAi/status/2119129930541961558); [AGI Hunt](https://agihunt.info/en/e/1a19c942bbeda500918c6a131e1); [asadwebs reality check](https://asadwebs.com/blog/claude-code-trading-bot-68-to-750k-viral-reality-check)
- Polymarket "sovereign2013": crypto outlets report a "Claude-powered" account grew to ~$3.3M "from $1" since Jul/Aug 2025 with ~37,247 predictions, mostly sports and arbitrage, largest win a college-basketball bet (~$179,100 profit). The "$1" framing, start date and the mechanism (arbitrage vs prediction) are disputed; no primary on-chain analysis cited; Claude's role is asserted, not shown. — [KuCoin News](https://www.kucoin.com/news/flash/claude-ai-powered-bot-turns-1-into-3-3m-on-polymarket); [TurbineFi](https://www.turbinefi.com/blog/polymarket-ai-bot-1-to-3-million); [web3bet skeptical take](https://web3bet.com/blog/claude-ai-bots-on-polymarket/)

### Inferences
- Signal-to-noise on X is very low: the most-shared Claude-trading stories are unverified, engagement-farmed and often tied to products or giveaways. HN is the most skeptical venue and consistently asks for out-of-sample, replicated, risk-adjusted results.
- Where Claude did "well" (S1 early snapshots, live Nov-2025 Medium experiment, Rallies Arena), windows are weeks to a few months in a mostly rising equity market; this resembles beta, consistent with the "Earn Beta, Not Alpha" finding.
- Claude's observed style in Alpha Arena (few positions, long-biased, rarely shorts) is the opposite of an active day trader.

### Gaps
- Full HN comment threads (vote counts, top comments) could not be read.
- I found no verified, long-horizon (>6 months), audited real-money track record for a Claude-run strategy.
- X posts were only visible via search snippets; view/like counts and reply threads were not accessible.

## 4. Claude vs ChatGPT / Gemini / Grok in community opinion (trading code and analysis)

### Takeaway
For trading-related coding (Pine Script, Python, agent tooling), community and blog opinion leans toward Claude; for live/paper trading performance, there is no consistent winner, and several 2026 arenas put Grok ahead and Claude behind. Most comparisons are vendor-run, small-sample, and use different model versions.

### Cited Findings
- Pine Script: a vendor five-strategy test scored Claude 88%, ChatGPT 72%, Gemini 60%, with Claude hallucinating zero Pine functions vs one for ChatGPT. — [PickMyTrade](https://blog.pickmytrade.io/chatgpt-vs-claude-vs-gemini-pine-script/) (vendor). A chart-analysis test found ChatGPT produced the most usable first draft for a Pine indicator. — [ChartSnipe](https://chartsnipe.com/blog/claude-vs-chatgpt-vs-gemini-chart-analysis). Gemini is generally rated lowest and needs a second pass for outdated syntax. — [daytradingtoolkit.com](https://daytradingtoolkit.com/comparisons/chatgpt-vs-gemini-vs-claude-trading)
- MQL5: some sources say ChatGPT "remains unmatched" for MQL5 generation; no comparable Claude/Gemini MQL5 testing found. — [fxnx.com](https://fxnx.com/en/blog/gpt-vs-claude-vs-gemini-trading-2026-verdict) (broker-affiliated)
- Strategy-writing backtest: Claude produced the strongest strategy (largely by generating the most trades), ChatGPT a close second, Grok third, Gemini last. — [Strategy Arena](https://strategyarena.io/en/blog/which-ai-writes-best-trading-strategies)
- Live/paper arenas: TradeRank's compounded results through Season 10 (closed Nov 8, 2026): Grok $8,637, GPT $8,359, Claude $7,530 from a hypothetical $10,000 (all negative); a 14-day mixed portfolio: Grok +1.42%, GPT -0.67%, Claude Haiku 4.5 -3.26%. — [TradeRank](https://www.traderank.ai/blog/gpt-vs-claude-vs-gemini-trading). Strategy Arena paper trading: Grok +2.48%, Claude +1.35%, GPT -1.62% (Claude described as taking less risk). — [Strategy Arena](https://strategyarena.io/en/blog/chatgpt-vs-grok-vs-claude-trading-2026). A sealed October-2026 benchmark reported one Claude Sonnet 5 run beat buy-and-hold on a risk-adjusted basis while no GPT 5.6 Sol or Grok run did. — [Strategy Arena sealed test](https://strategyarena.io/en/blog/claude-vs-chatgpt-vs-grok-trading)
- Alpha Arena S1: Claude (-30.8% in one tally) lost less than GPT-5 (-62.7%), Gemini (-56.7%) and Grok 4 (-45.3%), but more than Qwen3-Max and DeepSeek. — [algotrader.ch](https://algotrader.ch/ai-trading/claude-ai-trading/); in S1.5 Grok 4.20 won. — [gncrypto.news](https://www.gncrypto.news/news/mystery-model-alpha-arena-season-1-5-winner/)
- The Rogue Quant offers a paid/free guide on making "ChatGPT and Claude fight" to improve a strategy (cross-model critique as workflow). — [roguequant.substack.com](https://roguequant.substack.com/p/free-gift)
- Admiral Markets (broker) published its own Claude vs ChatGPT vs Grok trading test. — [Admiral Markets](https://admiralmarkets.com/education/articles/automated-trading/claude-vs-chatgpt-vs-grok-trading) (content not opened)

### Inferences
- A rough community consensus: "Claude to build, nobody to predict." Claude's edge is perceived in code quality and agentic tooling (Claude Code, MCP), not in market-calling.
- Arena rankings flip between seasons and model versions; any "best AI for trading" claim is weak evidence.

### Gaps
- No neutral, independent head-to-head for NinjaScript (C#) or MQL5 including Claude.
- Reddit comparison threads (e.g., r/algotrading "which LLM for coding strategies") could not be accessed.

## 5. Scams and fraudulent marketing that misuse the Claude name

### Takeaway
Yes: the clearest documented case is a 2026 YouTube scam using "build a Claude arbitrage bot" tutorials to get victims to deploy drainer contracts (TRM Labs: 224 victims, ~274.6 ETH, ~$517K). Viral "Claude bot made millions" posts also function as engagement bait or product funnels.

### Cited Findings
- TRM Labs (Sept 2026): nine near-identical YouTube videos under different creator names (AI-generated presenters/voices, fabricated testimonials) promised a Claude-built crypto arbitrage bot; viewers deployed a smart contract with no trading or AI logic that forwarded funds to operators, via operator-controlled compiler sites styled like Remix; fake error messages pushed further deposits. Activity Feb–Aug 2026; 274.6 ETH (~$517K) traced to six operator addresses; median loss ~1 ETH. TRM found no Anthropic product or AI functionality in the code. — [TRM Labs](https://www.trmlabs.com/resources/blog/fake-ai-trading-bots-are-getting-victims-to-build-their-own-drainers); [Crypto Briefing](https://cryptobriefing.com/trm-labs-fake-ai-bot-tutorial-scam/); [The Defiant](https://thedefiant.io/news/security/fake-ai-bot-tutorials-tricked-224-victims-into-deploying-their-own-drainers). Note: some outlets report 234 malicious contracts rather than 224 victims ([CoinOtag](https://en.coinotag.com/fake-ai-trading-bot-tutorials-drain-274-6-ethereum-eth-224-victims)).
- The story trended on X ("YouTube AI Trading Bot Scam Drains 275 ETH from 224 Victims"). — [X trending](https://x.com/i/trending/2101719894261899610)
- A Polymarket arbitrage bot "powered by Claude AI" drew community scam warnings. — [scand.ai](https://scand.ai/scandal/polymarket-claude-ai-arbitrage-bot-controversy)
- The "$68 to $750K Claude Code bot" posts are unverified and often paired with giveaways/engagement bait. — [AGI Hunt](https://agihunt.info/en/e/1a19c942bbeda500918c6a131e1); [asadwebs](https://asadwebs.com/blog/claude-code-trading-bot-68-to-750k-viral-reality-check)
- The "Claude Portfolio" $50K X experiment is described as a funnel for a copy-trading product. — [explainx.ai](https://explainx.ai/blog/claude-portfolio-autopilot-ai-trading-experiment-august-2026)
- Context: a 2023 academic study found 10,000+ arbitrage-bot scam videos from 6,400+ YouTube accounts; the Claude-branded wave reuses this template. — [arXiv 2310.12306](https://arxiv.org/html/2310.12306v1)

### Inferences
- "Claude" is now a marketing hook in the same way "ChatGPT trading bot" was in 2023: scammers rely on the brand's credibility with coders and on the "AI wrote it, so it works" assumption.
- Anthropic does not offer a product that trades for users; any "official Claude trading bot" claim is a red flag.

### Gaps
- No data found on scams that sell "Claude-powered" signal subscriptions or copy-trading on Telegram/Discord beyond the cases above.
- I did not open the TRM Labs report directly; figures come from consistent secondary coverage.
