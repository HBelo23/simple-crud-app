# Claude Skills, Claude Code plugins and Anthropic's official financial-services offerings for trading and markets (as of early Dec 2026)

Method note: I read Anthropic's announcement pages, the Usage Policy (raw HTML, version effective Nov 12, 2026) and press coverage. I also cloned and read these GitHub repos directly: anthropics/financial-services, anthropics/claude-for-financial-advisors, anthropics/skills, anthropics/claude-cookbooks, anthropics/knowledge-work-plugins, anthropics/anthropic-quickstarts, anthropics/claude-plugins-official, alpacahq/alpaca-mcp-server, and the community repos Jakeschincariol/day-trader-skill, tradermonty/claude-trading-skills, agiprolabs/claude-trading-skills and brainbytes-dev/everything-claude-trading. The "last commit" dates below come from those clones. vals.ai and interactivebrokers.com were blocked from this session, so figures from those sites come from search-result snippets and are marked as such. The GitHub REST API was also blocked, so repo creation dates and star counts are not verified.

**OFFICIAL vs COMMUNITY:** Sections 1, 2 and 5 cover official Anthropic material, plus partner material published inside Anthropic repos or directories. Sections 3 and 4 cover community and third-party material. Every item carries an [OFFICIAL], [PARTNER/THIRD-PARTY] or [COMMUNITY] tag.

---

## 1. What did Anthropic launch for financial services (dates, features, partners, customers, models), and what do Anthropic's usage policies say about financial advice and automated trading?

### Takeaway
Anthropic's finance offering came in four official waves. (1) "Claude for Financial Services" launched July 15, 2025: Claude for Enterprise plus Claude Code plus MCP data connectors. (2) An expansion on Oct 27, 2025 added the Claude for Excel beta, more connectors (LSEG, Moody's, Aiera and others) and 6 finance Agent Skills. (3) "Agents for financial services" on May 5, 2026: 10 agent templates, Excel/PowerPoint/Word add-ins generally available, Opus 4.7. (4) "Claude for Financial Advisors" on Sept 14, 2026. Every official item is pitched at institutional analyst, banker, fund-admin and advisor work. None of them is a trading or order-execution product, and Anthropic's own repo says its agents "do not make investment recommendations, execute transactions". The Usage Policy (effective Nov 12, 2026) treats a "personalized recommendation to buy, sell, hold, or allocate among specific investment products, such as securities, funds, digital assets" as a High-risk use case. That use case requires a qualified human in the loop and disclosure that AI was involved. The policy never mentions automated trading or market manipulation by name.

### Cited Findings

**Wave 1: Claude for Financial Services (July 15, 2025) [OFFICIAL]**
- Published July 15, 2025 (footnote updated April 10, 2026). The product is a "Financial Analysis Solution" that connects market feeds and internal data (e.g., Databricks, Snowflake) to Claude, with source hyperlinks for verification — [Anthropic: Claude for Financial Services](https://www.anthropic.com/news/claude-for-financial-services)
- Components: Claude Code (for "modernizing trading systems", building models, automating compliance, running Monte Carlo and risk analyses), Claude for Enterprise with expanded usage limits, pre-built MCP connectors and implementation support — [Anthropic](https://www.anthropic.com/news/claude-for-financial-services)
- Data and connector partners at launch: Box, Daloopa, Databricks, FactSet, Morningstar, Palantir, PitchBook, S&P Global, Snowflake. Consulting partners: Accenture, Deloitte, KPMG, PwC, Slalom, TribeAI, Turing — [Anthropic](https://www.anthropic.com/news/claude-for-financial-services); [Finovate](https://finovate.com/anthropic-launches-claude-for-financial-services/)
- Named customers: Bridgewater's AIA Labs (Claude powered the first versions of its Investment Analyst Assistant), Commonwealth Bank of Australia (fraud prevention, customer service), and AIG. AIG's CEO Peter Zaffino said review timelines were compressed "by more than 5x in our early rollouts" and data accuracy rose "from 75% to over 90%" — [Anthropic](https://www.anthropic.com/news/claude-for-financial-services)
- Models: Claude 4. Anthropic said Claude 4 models outperform other frontier models as research agents on Vals AI's Finance Agent benchmark, without giving a score. It also said Claude Opus 4 passed 5 of 7 levels of the Financial Modeling World Cup and scored 83% accuracy on complex Excel tasks — [Anthropic](https://www.anthropic.com/news/claude-for-financial-services)
- Availability: AWS Marketplace at launch, Google Cloud Marketplace "coming soon" — [Anthropic](https://www.anthropic.com/news/claude-for-financial-services). Enterprise plans only, and client data is not used for training — [PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2025/anthropic-launches-claude-financial-services-power-data-driven-decisions/); press coverage — [CNBC](https://www.cnbc.com/2025/07/15/claude-ai-financial-anthropic-amazon.html), [TechRadar](https://www.techradar.com/pro/anthropic-launches-claude-for-financial-services-to-help-analysts-conduct-research)
- Conflicting date: an Inside AI article dated Sept 15, 2026 describes a "Claude for Financial Services" launch running on Opus 4. That contradicts the July 2025 primary source and is probably misdated or conflates two events — [Inside AI](https://insideai.news/news/ai-in-business/claude-for-financial-services/11937/)

**Wave 2: Advancing Claude for Financial Services (Oct 27, 2025) [OFFICIAL]**
- Claude for Excel launched as a beta research preview for Max, Enterprise and Teams users. Anthropic started with 1,000 users plus a waitlist. It runs in an Excel sidebar where Claude can read, analyze, modify and create workbooks, debug formulas and preserve formula dependencies, and it tracks and explains its changes — [Anthropic: Advancing Claude for Financial Services](https://www.anthropic.com/news/advancing-claude-for-financial-services)
- New connectors:
  - Aiera: real-time earnings call transcripts.
  - Third Bridge, via Aiera: expert interviews.
  - Chronograph: PE portfolio data.
  - Egnyte: data rooms.
  - LSEG: "live market data, including fixed income pricing, equities, FX rates, macroeconomic indicators, and analyst estimates".
  - Moody's: credit ratings and data on more than 600 million companies.
  - MT Newswires: multi-asset market news.
  - These joined the existing S&P Capital IQ, Daloopa, Morningstar and PitchBook connectors — [Anthropic](https://www.anthropic.com/news/advancing-claude-for-financial-services)
- Six Agent Skills, in preview for Max, Enterprise and Teams: comparable company analysis, DCF models, due diligence data packs, company teasers and profiles, earnings analyses, and initiating coverage reports — [Anthropic](https://www.anthropic.com/news/advancing-claude-for-financial-services)
- Model: Claude Sonnet 4.5, which "topped the Finance Agent benchmark from Vals AI with 55.3% accuracy" — [Anthropic](https://www.anthropic.com/news/advancing-claude-for-financial-services)
- Testimonials came from Citi, RBC Capital Markets, Brex, Block, Coinbase, BCI, Visa, Jump Trading (Lucas Baker), Francisco Partners, Chronograph, Moody's and LSEG — [Anthropic](https://www.anthropic.com/news/advancing-claude-for-financial-services)
- Secondary coverage: [VentureBeat](https://venturebeat.com/technology/anthropic-rolls-out-claude-ai-for-finance-integrates-with-excel-to-rival), [TechRepublic](https://www.techrepublic.com/article/news-anthropic-expands-claude-financial-services/), [AlternativeTo](https://alternativeto.net/news/2025/10/anthropic-adds-excel-integration-finance-connectors-and-agent-skills-to-claude)

**Wave 3: Agents for financial services (May 5, 2026) [OFFICIAL]**
- Ten agent templates were released.
  - Research and client coverage: Pitch builder, Meeting preparer, Earnings reviewer, Model builder, Market researcher.
  - Finance and operations: Valuation reviewer, General ledger reconciler, Month-end closer, Statement auditor, KYC screener.
  - They run as plugins in Claude Cowork and Claude Code, or as "cookbooks" on Claude Managed Agents (public beta) — [Anthropic: Agents for financial services](https://www.anthropic.com/news/finance-agents)
- Microsoft 365 add-ins: Excel, PowerPoint and Word became generally available, and Outlook was "coming soon" — [Anthropic](https://www.anthropic.com/news/finance-agents). The add-in is now sold as "Claude for Microsoft 365" — [Anthropic financial-services repo, claude-for-msft-365-install](https://github.com/anthropics/financial-services)
- Model: Claude Opus 4.7, which scored 64.37% on Vals AI's Finance Agent benchmark — [Anthropic](https://www.anthropic.com/news/finance-agents)
- Connectors:
  - Existing: FactSet, S&P Capital IQ, MSCI, PitchBook, Morningstar, Chronograph, LSEG, Daloopa.
  - New: Dun & Bradstreet, Fiscal AI, Financial Modeling Prep, Guidepoint, IBISWorld, SS&C Intralinks, Third Bridge, Verisk.
  - A Moody's MCP app covering more than 600 million companies — [Anthropic](https://www.anthropic.com/news/finance-agents)
- Named customers: Citadel, FIS (an AML investigation agent that "compresses AML investigations from days to minutes"), BNY, Carlyle, Mizuho, Travelers, Walleye Capital ("100% of employees" use Claude Code at its 400-person firm), and Hg — [Anthropic](https://www.anthropic.com/news/finance-agents)
- Human review: users "stay firmly in the loop", reviewing and approving work "before it goes to a client, gets filed, or is acted on" — [Anthropic](https://www.anthropic.com/news/finance-agents)
- Press: [The Register](https://www.theregister.com/software/2026/05/05/anthropic-unleashes-finance-agents-for-claude/5225868), [Quartz](https://qz.com/anthropic-ai-agents-financial-services-banks-insurers-050526), [TechRadar](https://www.techradar.com/pro/anthropic-rolls-out-a-host-of-new-ai-agents-to-target-the-most-time-consuming-work-in-financial-services). Search-result coverage also says Anthropic announced a separate enterprise AI services venture with Blackstone, Hellman & Friedman and Goldman Sachs. I could not verify that against a primary source — [WinBuzzer](https://winbuzzer.com/2026/05/06/anthropic-ships-ten-ai-agents-for-finance-as-both-xcxwbn/)

**Wave 4: Claude for Financial Advisors (Sept 14, 2026) [OFFICIAL]**
- Released Sept 14, 2026 as a Cowork plugin that bundles connectors to custodians, asset managers, CRMs and planning tools with workflow skills — [WealthManagement.com](https://www.wealthmanagement.com/artificial-intelligence/anthropic-launches-claude-for-financial-advisors); [Forbes](https://www.forbes.com/sites/jonmarkman/2026/09/16/anthropic-launches-claude-for-advisors-with-schwab-and-blackrock/); [Anthropic webinar](https://www.anthropic.com/webinars/inside-claude-for-financial-advisors)
- Partners named in coverage: Addepar, BlackRock, Schwab Advisor Services, Envestnet, iCapital, Orion, Vanguard, Wealthbox, Wealth.com and Zocks. The plugin is free but requires Cowork and an Enterprise license — [Unite.AI](https://www.unite.ai/anthropic-launches-claude-for-financial-advisors-with-partner-connectors/); [WealthManagement.com](https://www.wealthmanagement.com/artificial-intelligence/anthropic-launches-claude-for-financial-advisors)
- The repo README says: "Educational and operational support for advisors; not investment, legal, or tax advice." Every write to a client system pauses for advisor approval. It is a reference implementation, "Not actively maintained". Skills: /onboarding, /pre-meeting, /post-meeting, /compliance (SEC Marketing Rule, Reg BI), /prospect-intake, /portfolio-rebalance-review (drafts a tax-aware rebalance plan "for the advisor to evaluate"), /alts-brief, /estate-and-tax-brief. Last commit Nov 30, 2026 — [anthropics/claude-for-financial-advisors](https://github.com/anthropics/claude-for-financial-advisors)

**Usage Policy: financial advice and automated trading [OFFICIAL]**
- The current Usage Policy took effect Nov 12, 2026. It has three parts: Universal Usage Standards, High-risk Use Case Requirements and Additional Use Case Guidelines — [Anthropic Usage Policy](https://www.anthropic.com/legal/aup)
- Finance is a "High-risk Area": "Finance — a personalized recommendation to buy, sell, hold, or allocate among specific investment products, such as securities, funds, digital assets, or annuities; advising an individual on their own taxes …". Credit decisions are listed separately — [Anthropic Usage Policy](https://www.anthropic.com/legal/aup)
- Required controls:
  - "Qualified human-in-the-loop for advice and decisions — A qualified person must meaningfully review a High-risk AI Recommendation, with the authority to change or modify it, before it is delivered as advice to an individual who might rely on it or before it is used to implement a decision. A qualified person is someone with the training or experience to evaluate the output in that field, and who holds a license where applicable law requires one".
  - "Disclosure … must be clearly told that AI was used to produce it" — [Anthropic Usage Policy](https://www.anthropic.com/legal/aup)
- Exclusions from the high-risk requirements:
  - "General information or educational content, including explaining … how investing works, without applying it to the individual's circumstances".
  - "Internal drafting, research, summarization, or analysis that is not the ultimate High-risk AI Recommendation delivered".
  - "Carrying out a decision a person has already made, or applying a fixed rule, formula, or algorithm where the model exercises no judgment about the individual".
  - "Business operations that do not advise or decide about a specific individual" — [Anthropic Usage Policy](https://www.anthropic.com/legal/aup)
- Agentic use: "Users are responsible for ensuring that agents they build or deploy, including actions those agents take through tools, browsers, or connected systems, comply with this Usage Policy" — [Anthropic Usage Policy](https://www.anthropic.com/legal/aup)
- Fraud and predatory practices are prohibited. The relevant clauses cover "fraudulent activities, schemes, scams", "fraudulent or deceptive products", "pyramid schemes, predatory lending", and falsified "financial … records" — [Anthropic Usage Policy](https://www.anthropic.com/legal/aup)
- The policy does not mention "automated trading", "market manipulation" or "securities regulation" by name. I confirmed this by searching the full text of the Nov 12, 2026 version — [Anthropic Usage Policy](https://www.anthropic.com/legal/aup)
- Anthropic's own financial-services repo disclaimer: "Nothing in this repository constitutes investment, legal, tax, or accounting advice … They do not make investment recommendations, execute transactions, bind risk, post to a ledger, or approve onboarding; every output is staged for human sign-off." — [anthropics/financial-services README](https://github.com/anthropics/financial-services)

### Inferences
- Anthropic's official finance positioning is institutional and analyst-centric: research, models, decks, reconciliations and KYC. Retail day trading and order execution are absent from every official announcement and repo I reviewed.
- Under the AUP, a product that gives *other people* personalized buy/sell signals (e.g., a signal service or robo-advisor built on Claude) falls squarely in the Finance high-risk category and needs licensed human review plus AI disclosure. Several exclusions may cover a self-directed trader using Claude for their own research or analysis: "internal … analysis", "carrying out a decision a person has already made", and "applying a fixed rule, formula, or algorithm where the model exercises no judgment". The policy does not explicitly address self-use, so this reading is mine and not stated by Anthropic.
- Because the agentic-use clause puts responsibility on whoever deploys the agent, the user is accountable for any orders a Claude agent places through a broker connector (IBKR, Alpaca).

### Gaps
- I found no Anthropic statement, in the AUP, Consumer Terms or announcements, that explicitly permits or forbids fully automated trading bots. The Consumer/Commercial Terms were not reviewed in depth.
- The original July 2025 release may have named additional customers that the fetched page summary did not surface (e.g., NBIM). Not verified.
- Claude for Excel's exact GA date before May 5, 2026, and the plan tiers that have access in Dec 2026, were not confirmed.

---

## 2. Which official Anthropic skills/plugins repositories contain finance-related skills, and what do they do?

### Takeaway
The main official finance repo is **anthropics/financial-services**, a Claude Code/Cowork marketplace named `claude-for-financial-services`. It holds:
- 10 agent plugins;
- 6 vertical plugins: financial-analysis, investment-banking, equity-research, private-equity, fund-admin and operations;
- 2 partner-built plugins: **LSEG**, with fixed income, FX carry and **option-vol** skills, and **S&P Global**;
- Managed Agent cookbooks;
- 12 MCP connector endpoints.

Smaller finance material sits in claude-cookbooks (financial statements and DCF custom skills), anthropic-quickstarts (financial-data-analyst app), knowledge-work-plugins (an accounting "finance" plugin) and anthropics/skills (xlsx skill, plus a "Stock watchlist scanner" Managed Agent quickstart). None of these official items executes trades. The closest to trading are LSEG's analytics skills, which only analyze, and the watchlist-scanner template.

### Cited Findings

**anthropics/financial-services [OFFICIAL] (last commit Nov 30, 2026)** — [GitHub](https://github.com/anthropics/financial-services)
- Install in Claude Code with `claude plugin marketplace add anthropics/financial-services`, then e.g. `claude plugin install financial-analysis@claude-for-financial-services`. In Cowork: Settings → Plugins → Add plugin — [README](https://github.com/anthropics/financial-services)
- Agent plugins (each bundles its own skills):
  - pitch-agent: comps, precedents and LBO into a branded pitch deck.
  - meeting-prep-agent.
  - market-researcher: sector overview, competitive landscape, peer comps, idea shortlist.
  - earnings-reviewer: earnings call and filings into a model update and note draft. Skills: earnings-analysis, earnings-preview, model-update, morning-note.
  - model-builder: DCF, LBO, 3-statement and comps live in Excel.
  - valuation-reviewer, gl-reconciler, month-end-closer, statement-auditor, kyc-screener — [README](https://github.com/anthropics/financial-services)
- Vertical plugins:
  - financial-analysis (core): comps, DCF, LBO, 3-statement, deck QC and Excel audit, plus all connectors. Commands: /comps, /dcf, /lbo, /3-statement-model, /debug-model, /competitive-analysis.
  - equity-research: commands /earnings, /earnings-preview, /initiate, /model-update, /morning-note, /catalysts, /screen, /sector, /thesis. Skills include catalyst-calendar, idea-generation and thesis-tracker.
  - investment-banking, private-equity, fund-admin, operations — [README and repo tree](https://github.com/anthropics/financial-services)
- Partner-built **LSEG** plugin. Description: "Price bonds, analyze yield curves, evaluate FX carry trades, value options, and build macro dashboards using LSEG financial data".
  - Skills: bond-futures-basis, bond-relative-value, equity-research, fixed-income-portfolio, fx-carry-trade, macro-rates-monitor, option-vol-analysis, swap-curve-strategy.
  - Commands: /analyze-option-vol, /analyze-fx-carry, /analyze-bond-rv, /analyze-swap-curve, /macro-rates, /research-equity, /review-fi-portfolio.
  - MCP endpoint `https://api.analytics.lseg.com/lfa/mcp/server-cl` — [repo tree / marketplace.json](https://github.com/anthropics/financial-services)
- Partner-built **S&P Global** plugin (Capital IQ via Kensho): tear-sheet, earnings-preview-beta and funding-digest skills — [repo](https://github.com/anthropics/financial-services)
- The README table lists 12 MCP connectors in the financial-analysis `.mcp.json`:
  - Daloopa (`mcp.daloopa.com/server/mcp`)
  - Morningstar (`mcp.morningstar.com/mcp`)
  - S&P Global (`kfinance.kensho.com/integrations/mcp`)
  - FactSet (`mcp.factset.com/mcp`)
  - Moody's (`api.moodys.com/genai-ready-data/m1/mcp`)
  - MT Newswires (`vast-mcp.blueskyapi.com/mtnewswires`)
  - Aiera (`mcp-pub.aiera.com`)
  - LSEG (`api.analytics.lseg.com/lfa/mcp`)
  - PitchBook (`premium.mcp.pitchbook.com/mcp`)
  - Chronograph (`ai.chronograph.pe/mcp`)
  - Egnyte (`mcp-server.egnyte.com/mcp`)
  - Box (`mcp.box.com`)
  - "MCP access may require a subscription or API key from the provider". The plugin table elsewhere says "All 11 data connectors", an internal inconsistency (12 endpoints, of which Box and Egnyte are document stores) — [README](https://github.com/anthropics/financial-services)
- `managed-agent-cookbooks/` holds an agent.yaml, leaf-worker subagents and steering examples for each of the 10 agents, deployed via `/v1/agents`. Subagent delegation (`callable_agents`) is a "Research Preview" — [README](https://github.com/anthropics/financial-services)
- `claude-for-msft-365-install/` is admin tooling to provision the Claude Microsoft 365 add-in (Excel, PowerPoint, Word, Outlook) against Vertex AI, Bedrock or an internal gateway — [README](https://github.com/anthropics/financial-services)

**anthropics/claude-for-financial-advisors [OFFICIAL]** (Sept 2026; last commit Nov 30, 2026) — see Q1 — [GitHub](https://github.com/anthropics/claude-for-financial-advisors)

**anthropics/knowledge-work-plugins → `finance` plugin [OFFICIAL]** (last commit Dec 3, 2026)
- An accounting plugin "primarily designed for Cowork". Commands: /journal-entry, /reconciliation, /income-statement, /variance-analysis, /sox-testing. Skills include journal-entry-prep, reconciliation, financial-statements, close-management, audit-support and sox-testing. It "does not provide financial, tax, or audit advice". Not trading-related — [GitHub](https://github.com/anthropics/knowledge-work-plugins)

**anthropics/claude-cookbooks [OFFICIAL]** (last commit Nov 20, 2026)
- `skills/custom_skills/analyzing-financial-statements/` (calculate_ratios.py, interpret_ratios.py) and `skills/custom_skills/creating-financial-models/` (dcf_model.py, sensitivity_analysis.py), plus the notebook `skills/notebooks/02_skills_financial_applications.ipynb` and sample `portfolio_holdings.json`. The Agent SDK "chief_of_staff_agent" example includes a `financial-analyst` subagent — [GitHub](https://github.com/anthropics/claude-cookbooks)

**anthropics/anthropic-quickstarts → `financial-data-analyst` [OFFICIAL]** (last commit Nov 6, 2026)
- A Next.js app (app/api/finance/route.ts, ChartRenderer) where users upload financial data and Claude analyzes and charts it. Analysis only — [GitHub](https://github.com/anthropics/anthropic-quickstarts)

**anthropics/skills [OFFICIAL]** (last commit Dec 4, 2026)
- No trading skill. It contains the `xlsx` spreadsheet skill and, inside the `claude-api` skill, a Managed Agents quickstart titled **"Stock watchlist scanner"**: "Reports what changed for each stock since the last close". It uses model `claude-opus-5-5` with web_search, read and write tools only, so it cannot place orders — [GitHub: skills/claude-api/shared/managed-agents-quickstarts/stock-watchlist-scanner.md](https://github.com/anthropics/skills)

**anthropics/claude-plugins-official (official plugin directory) [OFFICIAL directory, PARTNER plugins]** (last commit Dec 6, 2026)
- 316 plugins listed. The finance-related partner plugins I found:
  - bigdata-com: financial research via Bigdata MCP.
  - blackrock-advisor-center-plugin.
  - vanguard-advisor-tools.
  - zocks-advisor.
  - carta-investors / carta-crm.
  - linq-alpha: fundamentals, estimates, transcripts, filings, market data.
  - intuit-quickbooks, netsuite-finance-analyst, airwallex-agentos.
- No brokerage or trade-execution plugin (Alpaca, IBKR, crypto exchange) matched my keyword scan of marketplace.json — [GitHub](https://github.com/anthropics/claude-plugins-official)

**Broker connectors relevant to trading [PARTNER/THIRD-PARTY, not Anthropic]**
- **Interactive Brokers** publishes a verified connector in Claude's directory (`claude.ai/directory/interactive-brokers`, connector URL `https://api.ibkr.com/v1/api/mcp`). Users add it via Customize → Connectors and sign in to IBKR there. This is according to the community day-trader-skill docs — [day-trader-skill trader-broker/SKILL.md](https://github.com/Jakeschincariol/day-trader-skill/blob/main/trader-broker/SKILL.md)
- IBKR press release, July 28, 2026: "Interactive Brokers Opens AI Connectivity to Any Tool Built on the MCP Standard". It extends access beyond the ChatGPT/Claude/Grok connector marketplaces to Claude Code, Cursor, Perplexity, Windsurf and others, via `https://api.ibkr.com/v1/api/mcp-public`. Per search snippets, IBKR's AI Hub says the user reviews and submits every order, and it separately describes an "Autonomous Trading" option where eligible clients let AI execute trades within a dedicated "AI Partition". I could not fetch the page directly — [IBKR press release](https://www.interactivebrokers.com/en/general/about/mediaRelations/7-28-26.php); [IBKR AI Hub](https://www.interactivebrokers.com/en/trading/ai-hub.php). A June 1, 2026 first-access date appears in secondary reporting only and is unconfirmed — [StockBrokers.com](https://www.stockbrokers.com/guides/ai-agent-brokers)
- **Alpaca MCP Server**, published by Alpaca (alpacahq). "A comprehensive Model Context Protocol (MCP) server for Alpaca's Trading API. Enable natural language trading operations through AI assistants like Claude … Supports stocks, options, crypto, portfolio management". v2 is a full rewrite on FastMCP/OpenAPI; last commit Nov 13, 2026. **Can execute trades**, with paper and live keys kept separate — [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server)

### Inferences
- An official route to *execution* from Claude exists only through third-party broker connectors: IBKR in Claude's connector directory and Alpaca's own MCP server. Anthropic's own finance repos stop at analysis and drafting.
- For a trader, the most relevant official pieces are the equity-research plugin (/morning-note, /catalysts, /screen, /thesis), the LSEG plugin (option-vol-analysis, fx-carry-trade, macro-rates-monitor), the S&P earnings-preview skill and the Aiera and MT Newswires connectors. All of them need paid institutional data subscriptions.

### Gaps
- GitHub API access was blocked, so I could not get repo creation dates or star counts. The July 2025 vs Oct 2025 vs May 2026 dates of specific files could not be traced (shallow clones).
- Not confirmed: whether the Claude connector directory lists other brokers or crypto exchanges (e.g., Robinhood, Coinbase, Kraken) as of Dec 2026.
- Not checked: the anthropics/claude-plugins-community or other Anthropic-hosted community marketplace repos, if they exist.

---

## 3. Which community skills/plugins marketplaces and repos contain trading or day-trading skills? (concrete examples)

### Takeaway
I found no single "awesome" list dedicated to trading. The community ecosystem centers on a handful of large GitHub skill packs, installable as Claude Code plugin marketplaces, that get mirrored on skill aggregator sites (skills-hub.ai, skillsllm.com, claudepluginhub.com, skillmd.com, claudeskills.info, tonsofskills.com). The most prominent are:
- **Jakeschincariol/day-trader-skill**: 11 day-trading skills. It *can* lead to real orders via Alpaca/IBKR, with three approval gates and paper trading by default.
- **tradermonty/claude-trading-skills**: about 77 skills for swing and position trading, market regime, journaling and backtesting. Explicitly no order placement.
- **agiprolabs/claude-trading-skills**: 68 skills covering crypto/DeFi, prediction markets, backtesting, options and a trade journal. Includes DEX execution skills.
- **brainbytes-dev/everything-claude-trading**: 18 agents, 82 skills and 20 commands, marketed "from strategy ideation to live execution".

### Cited Findings

| Name / URL | Publisher | Date (last commit seen) | What it does | Executes trades? |
|---|---|---|---|---|
| [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) [COMMUNITY] | Jake Schincariol (opusjake.ai), MIT, plugin v2.0.0 | Oct 20, 2026 | 11 skills: /trader-scanner (opening-range breakouts, flags, oversold bounces across thousands of charts), /trader-news, /trader-entry (bar-by-bar entry timer), /trader-exit (stop and target), /trader-timemachine (10,000 simulated sessions plus historical setup replays), /trader-risk, /trader-budget (position sizing), /trader-broker, /trader-alerts, /trader-analyst (earnings via SEC EDGAR), /trader-pelosi (Congress trade disclosures). Uses free data from Yahoo Finance, Nasdaq Trader, SEC EDGAR and the House Clerk. | **Yes, gated.** trader-broker "Sends approved orders to your broker, paper trading by default, never without your yes" via the Alpaca MCP or IBKR connector. "Nothing in this pack can place an order on its own." |
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) [COMMUNITY] | tradermonty (JP/EN docs; [docs site](https://tradermonty.github.io/claude-trading-skills/)), MIT | Dec 6, 2026 (77 skill dirs) | Equity/ETF and swing toolkit for "time-constrained individual investors": market-breadth-analyzer, macro-regime-detector, vcp-screener, canslim-screener, technical-analyst, options-strategy-advisor (Black-Scholes, Greeks), backtest-expert, drawdown-circuit-breaker, pre-trade-discipline-gate, trader-memory-core (journal), trade-performance-coach, crypto-regime-analyzer, mt5-robot-tester, futures-position-sizer, and Stockbee/IBD-style screeners. Workflow manifests: market-regime-daily (15-minute daily check), swing-opportunity-daily, trade-memory-loop, monthly-performance-review. | **No.** "not … a broker execution platform"; "It does **not** place orders". Alpaca is optional and read-only (holdings). breakout-trade-planner outputs "Alpaca-compatible order templates" for manual use. "not designed for fully automated trading, signal outsourcing, or short-term scalping." |
| [agiprolabs/claude-trading-skills](https://github.com/agiprolabs/claude-trading-skills) [COMMUNITY] | agiprolabs | Sep 2, 2026 | "68 … trading, DeFi, and quantitative finance Agent Skills", portable to Cursor, Codex, Gemini CLI and others. Skills include backtrader, vectorbt, walk-forward-validation, ta-lib, pandas-ta, options-pricing, volatility-modeling, kelly-criterion, position-sizing, risk-management, regime-detection, trade-journal, Solana (helius-api, jito-bundles, pumpfun-mechanics), polymarket-api, kalshi-api, prediction-market-live-ops, wash-sale-detection and tax-loss-harvesting. | **Partly.** The README's "Execution & Trading" category has dex-execution, copy-trading, slippage-modeling and exit-strategies, plus solana-tx-building. Disclaimer: "an analysis and research toolkit … not financial advice." |
| [brainbytes-dev/everything-claude-trading](https://github.com/brainbytes-dev/everything-claude-trading) [COMMUNITY] | brainbytes-dev | Mar 15, 2026 | "18 specialized agents, 82 domain skills, 20 commands". Commands like /backtest and /price-derivative. Skills like backtest-engine, crypto-derivatives, execution-algorithm (VWAP/TWAP/POV), best-execution-compliance, api-integration (broker API) and paper-trading-setup. Includes hooks, rules and MCP configs. | **Claims to.** Marketed "From strategy ideation to live execution … Backtest, optimize, risk-check, and deploy". The actual broker wiring was not verified. |
| [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) [THIRD-PARTY, broker-official] | Alpaca | Nov 13, 2026 | MCP server for Alpaca's Trading API: stocks, options, crypto, portfolio, market data | **Yes** (paper or live) |
| IBKR connector ([AI Hub](https://www.interactivebrokers.com/en/trading/ai-hub.php)) [THIRD-PARTY, broker-official] | Interactive Brokers | Claude directory; MCP opened to any tool July 28, 2026 | Research holdings, draft and submit orders; optional "Autonomous Trading" in an AI Partition (per search snippets) | **Yes** |

Other community items, from aggregators and search results, not inspected in depth:
- Forks and mirrors of day-trader-skill: [madusankapremaratne/day-trader-skill](https://github.com/madusankapremaratne/day-trader-skill), [lkflkf99/day-trader-skill](https://github.com/lkflkf99/day-trader-skill). Predecessor pack: [Jakeschincariol/trader-skill](https://github.com/Jakeschincariol/trader-skill), which covers copying an investor's 13F, a screener, tax lots and rebalancing (per the day-trader-skill README).
- Star counts for day-trader-skill conflict: about 8.6k per [skillsllm.com](https://skillsllm.com/skill/day-trader-skill) and about 10.1k per a third-party article ([moneyflock](https://www.moneyflock.com/contents/articles/claude-day-trader-skill)). Both are unverified.
- "trading-strategy-backtester" / "backtesting-trading-strategies" from the Claude Code Plugins Plus marketplace — [tonsofskills.com](https://tonsofskills.com/plugins/trading-strategy-backtester/)
- staskh/trading_skills and VictorVVedtion/trading-skills are mentioned in a comparison snapshot but not verified — [claudeskills.info: Best Trading Skills for Claude Code (2026)](https://claudeskills.info/best/trading-skills/)
- Plugin/skill aggregator listings: [claudepluginhub: agiprolabs trading-skills](https://www.claudepluginhub.com/plugins/agiprolabs-trading-skills), [claudepluginhub: everything-claude-trading](https://www.claudepluginhub.com/plugins/brainbytes-dev-everything-claude-trading), [SkillMD: tradermonty](https://skillmd.com/plugins/tradermonty/claude-trading-skills), [skills-hub.ai: day-trader-skill](https://skills-hub.ai/sources/day-trader-skill)
- Editorial roundups: [Snyk: Top 8 Claude Skills for Finance and Quantitative Developers](https://snyk.io/articles/top-claude-skills-finance-quantitative-developers/), [Moneyflock: Claude Skills for Trading](https://www.moneyflock.com/contents/articles/claude-skills-for-trading)

### Inferences
- The community splits into two philosophies. "Process and discipline" packs like tradermonty never place orders; they focus on regime, checklists and journaling. "End-to-end" packs like day-trader-skill and everything-claude-trading wire Claude to a broker MCP. The safer end-to-end packs lean on Claude's built-in per-tool "Needs approval" permission plus paper-trading defaults.
- Crypto and prediction-market skills (agiprolabs) carry extra risk, because on-chain execution (DEX swaps, Jito bundles) is irreversible and the broker-side safeguards of IBKR/Alpaca don't exist there.
- Star counts and "best of" rankings on aggregator sites are unreliable signals. Several aggregators look auto-generated.

### Gaps
- I did not directly query skillsmp.com, the awesome-claude-skills (e.g., travisvn/ComposioHQ) or awesome-claude-code (hesreallyhim) lists for trading entries. The search did not surface a trading section in them.
- Not inspected: options-specific day-trading skills (0DTE, flow), journaling integrations (TraderSync, Tradervue) or TradingView/Pine Script skills.
- GitHub creation dates and verified star counts were unavailable because the API was blocked.

---

## 4. How do people structure a "day trading skill"?

### Takeaway
Mature community packs split day trading into a pipeline of small single-purpose skills that share state through files: scan → news → entry timing → exit plan → simulation/backtest → risk gate → sizing → broker → alerts → journal/review. Each SKILL.md has the following parts:
- YAML frontmatter, with a trigger-rich `description` and an optional `argument-hint`;
- deterministic Python scripts invoked via `${CLAUDE_SKILL_DIR}`, so numbers come from code rather than the model;
- a table of files the skill reads and writes;
- hard rules: stop required, max loss per trade, daily loss limit, reward:risk minimum, entry window, no options or crypto by default;
- explicit human-approval gates before any order.

Discipline-focused packs add offline pre-trade checklists (blocking revenge trades and oversized or planless entries), drawdown circuit breakers, a trade-memory journal and a post-trade "coach". Anthropic's official plugins use the same packaging (`.claude-plugin/plugin.json`, `skills/<name>/SKILL.md` + `references/`, `commands/*.md`, `hooks/hooks.json`, `.mcp.json`, `agents/*.md`).

### Cited Findings

**Anatomy: Jakeschincariol/day-trader-skill [COMMUNITY]**
- Every skill is a folder with a `SKILL.md` and a small Python tool. Everything writes to a shared `trader/` folder and "each skill reads what the last one wrote". Installation options:
  - plugin: `/plugin marketplace add Jakeschincariol/day-trader-skill`;
  - copying `trader-*` folders into `~/.claude/skills/` (global) or `.claude/skills/` (project);
  - pasting a single SKILL.md into a chat as a "mode", without the Python tools — [README](https://github.com/Jakeschincariol/day-trader-skill/blob/main/README.md)
- trader-risk frontmatter description: "For a day trade: a stop is required, the loss at the stop must fit your max loss per trade …, reward:risk must meet your minimum, the day's total risk must fit your daily loss limit, no more than your trades per day, and no new entries outside your entry window or when the market is closed." It also checks blocked tickers, order size, position cap, cash buffer, margin, short sales, options and crypto, and duplicates. "Getting out is never blocked by a day limit." Output is PASS or BLOCK, recorded with an order fingerprint. The skill text also warns: "Most people who day trade lose money. These limits keep each loss and each day's losses small. They do not make a trade win." — [trader-risk/SKILL.md](https://github.com/Jakeschincariol/day-trader-skill/blob/main/trader-risk/SKILL.md)
- State files: `trader/orders.json`, `trader/config.json` (limits), `trader/portfolio.json`, `trader/prices.json`, `trader/state/broker.json`, `trader/state/risk.json`, `trader/plan.json` (flat-by time) — [trader-risk/SKILL.md](https://github.com/Jakeschincariol/day-trader-skill/blob/main/trader-risk/SKILL.md); [trader-broker/SKILL.md](https://github.com/Jakeschincariol/day-trader-skill/blob/main/trader-broker/SKILL.md)
- trader-broker's three gates: "1. trader-risk passed this exact order today (matched by fingerprint). 2. The user typed an explicit yes for this one order … 3. The user clicked Allow once on Claude's own permission card, which appears because the order tool is set to 'Needs approval'."
  - Setup guidance: set `place_stock_order` to "Needs approval. Never Always allow".
  - It "Never switches `ALPACA_PAPER_TRADE` … to live".
  - Broker keys stay in environment variables or the Claude Desktop config, "never in the chat".
  - `ticket.py` "never talks to a broker"; it only renders tickets and logs. A `flatten` command builds the end-of-day close-out — [trader-broker/SKILL.md](https://github.com/Jakeschincariol/day-trader-skill/blob/main/trader-broker/SKILL.md)
- The repo includes tests and fixtures (e.g., `TSLA-2026-10-19-5m.json`, `TSLA-60d5m.json.gz`), so the scripts are unit-tested — [repo tree](https://github.com/Jakeschincariol/day-trader-skill)

**Anatomy: tradermonty/claude-trading-skills [COMMUNITY]**
- Machine-readable workflow manifests (`workflows/*.yaml`) name "the exact skills, decision gates, and artifacts in order". Examples:
  - `market-regime-daily`: a 15-minute daily check (market-breadth-analyzer → uptrend-analyzer → exposure-coach). This is effectively a pre-market routine.
  - `swing-opportunity-daily`: vcp-screener → drawdown-circuit-breaker → technical-analyst → position-sizer → trader-memory-core → pre-trade-discipline-gate.
  - `trade-memory-loop`: trader-memory-core → signal-postmortem.
  - `monthly-performance-review` — [README](https://github.com/tradermonty/claude-trading-skills)
- pre-trade-discipline-gate: "Evaluate a local pre-trade checklist before manual order entry, blocking planless, oversized, revenge-risk, market-regime-blocked, or circuit-breaker-blocked entries while journaling the decision". It is "intentionally offline. It does not place orders, cancel orders, call a broker API, or fetch market data." Use it "After a recent loss, to avoid revenge trades during the cooldown window" — [pre-trade-discipline-gate/SKILL.md](https://github.com/tradermonty/claude-trading-skills/tree/main/skills/pre-trade-discipline-gate)
- trade-performance-coach (trade journal review): "Review closed trades, partial exits, and monthly trade aggregates for process adherence, risk discipline, execution quality, and evidence-based trading behavior patterns … next-session operating rules, or psychology-aware trading behavior feedback. This skill does not provide buy/sell advice, therapy, or broker execution." — [trade-performance-coach/SKILL.md](https://github.com/tradermonty/claude-trading-skills/tree/main/skills/trade-performance-coach)
- There is a "No API Key Starter Path". FMP, FINVIZ Elite and Alpaca are optional. To use it in Claude.ai, enable "Code execution and file creation" under Settings > Capabilities — [README](https://github.com/tradermonty/claude-trading-skills)

**Official packaging conventions [OFFICIAL]**
- Anthropic's finance plugins separate:
  - Agents: system prompt plus bundled skills.
  - Skills: "Domain expertise, conventions, and step-by-step methods Claude draws on automatically when relevant".
  - Commands: "Slash actions you trigger explicitly".
  - Connectors: MCP servers in `.mcp.json`.
  - Hooks: `hooks/hooks.json`.
  - "Everything is file-based — markdown and JSON, no build step." — [anthropics/financial-services README](https://github.com/anthropics/financial-services)
- Example official skill with a validator script: `dcf-model/` ships `scripts/validate_dcf.py`, `TROUBLESHOOTING.md` and `requirements.txt`. `earnings-analysis/` ships `references/best-practices.md`, `report-structure.md` and `workflow.md` (progressive disclosure) — [repo tree](https://github.com/anthropics/financial-services)

### Inferences
A typical day-trading skill set, synthesized from the two packs:
1. **Pre-market routine.** Run a market-regime/breadth check and an economic and earnings calendar, then scan for gappers or setups and pull overnight news.
2. **Plan per trade.** Set entry trigger, stop, target, R:R and size from a max-loss-per-trade rule.
3. **Hard risk gate.** Enforce the daily loss limit, max trades per day and entry window, and block revenge trades after a loss.
4. **Execute.** Either manually, or through a broker MCP with per-order human approval and paper trading by default.
5. **Flatten by a set time.**
6. **Journal every trade and review it** weekly and monthly.

Deterministic scripts handle the numbers, and the LLM handles orchestration and narrative.

Both packs treat the LLM as a process enforcer, not a signal generator. That is consistent with the AUP's exclusion for "applying a fixed rule, formula, or algorithm where the model exercises no judgment" and with the high-risk advice rules.

### Gaps
- I did not find an official Anthropic guide or template specifically for a "day trading skill".
- I did not read every SKILL.md in full (e.g., trader-scanner's exact setup definitions, or the Time Machine's simulation method beyond the README summary).
- No independent evidence was found that any of these skills improve trading results. Neither pack claims that they do.

---

## 5. Finance-specific benchmarks Anthropic cites and the scores reported for Claude models

### Takeaway
Anthropic consistently cites **Vals AI's Finance Agent benchmark**:
- Claude 4 was said to lead in July 2025 (no number given).
- Sonnet 4.5 scored **55.3%** (Oct 2025).
- Opus 4.7 scored **64.37%** (May 2026).

Anthropic also cited Opus 4's results on the Financial Modeling World Cup (5 of 7 levels) and **83%** on complex Excel tasks (July 2025). Vals has since released new benchmark versions (v1.1, v2, v2.1). Per search snippets, which I could not verify because vals.ai was unreachable, the v2.1 leaderboard updated Dec 2, 2026 shows Claude Fable 5.2 at 69.47% (1st), Gemini 4 Neon at 68.56% and Claude Opus 5.5 at 67.85%. Scores are not comparable across versions.

### Cited Findings
- July 2025: Claude 4 models "outperform other frontier models as research agents" on Vals AI Finance Agent, with no score given. Claude Opus 4 passed 5 of 7 Financial Modeling World Cup levels and scored 83% accuracy on complex Excel tasks — [Anthropic, July 15, 2025](https://www.anthropic.com/news/claude-for-financial-services)
- Oct 2025: Claude Sonnet 4.5 "topped the Finance Agent benchmark from Vals AI with 55.3% accuracy" — [Anthropic, Oct 27, 2025](https://www.anthropic.com/news/advancing-claude-for-financial-services)
- May 2026: Claude Opus 4.7 scored 64.37% on Vals AI Finance Agent. Press coverage rounds this to 64.4% and adds that it topped GDPval-AA — [Anthropic, May 5, 2026](https://www.anthropic.com/news/finance-agents); [TheNextWeb](https://thenextweb.com/news/anthropic-financial-services-agents-claude-opus-4-7-fis)
- Vals AI leaderboards, from search-result snippets only (pages not fetchable from this session):
  - Finance Agent v1 (Feb 2026): Claude Opus 4.6 (Thinking) first with 60.65% — [Vals AI Finance Agent v1](https://www.vals.ai/benchmarks/finance_agent_v1)
  - Finance Agent v1.1 (around June 2026): Claude Opus 4.7 first with 64.37%, Claude Sonnet 4.6 second with 63.33% — [Vals AI Finance Agent v1.1](https://www.vals.ai/benchmarks/finance_agent)
  - Finance Agent v2: Claude Opus 5 at 58.63%, Claude Opus 5.5 at 58.59%, Claude Opus 4.7 at 51.51% — [Vals AI Finance Agent v2](https://www.vals.ai/benchmarks/fabv2)
  - Finance Agent v2.1 (updated Dec 2, 2026): Claude Fable 5.2 first at 69.47%, Gemini 4 Neon at 68.56%, Claude Opus 5.5 third at 67.85% — [Vals AI Finance Agent v2.1](https://www.vals.ai/benchmarks/fabv2-1); [Vals AI home](https://www.vals.ai/home)
- Other finance-agent benchmarks surfaced in search, where Anthropic is not the citing party and which I did not review: FORCE-Bench (enterprise finance), ATLAS-Finance (banking environments), FinFIRST (financial information retrieval) — [arXiv FORCE-Bench](https://arxiv.org/pdf/2607.19409); [arXiv ATLAS-Finance](https://arxiv.org/pdf/2611.22085); [arXiv FinFIRST](https://arxiv.org/pdf/2609.25192)

### Inferences
- The Finance Agent benchmark measures analyst-style research tasks (filings, financial data retrieval), not trading P&L or market prediction. No official Anthropic benchmark speaks to day-trading performance.
- Anthropic's announcements cite each model's score on whatever benchmark version was current at the time. Version changes (v1 → v1.1 → v2 → v2.1) explain why, for example, Opus 4.7 shows 64.37% on v1.1 but 51.51% on v2.

### Gaps
- vals.ai was blocked from this session, so I could not verify the exact v1/v1.1/v2/v2.1 numbers, benchmark task descriptions or update dates directly. Treat the snippet-derived numbers as provisional.
- I found no Anthropic-cited benchmark on trading, backtesting or market-forecasting ability.
- Not checked: whether Anthropic's Opus 5 / Opus 5.5 launch posts cite finance benchmark numbers.
