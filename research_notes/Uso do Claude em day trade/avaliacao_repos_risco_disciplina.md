# Avaliação de repositórios: travas de risco, disciplina e journaling (WIN day trade lab)

Data da análise: 2026-12-07. Escopo: peças candidatas para um laboratório de day trade em WIN (mini-índice B3) em que o Claude **nunca decide trades** — só (1) traduz regra escrita em código (NTSL ou Python), (2) roda harness de validação, (3) impõe limites de risco/processo, (4) analisa o histórico real (journal/coach).

Método: `git clone --depth 1` de cada repo em pasta própria vazia (`/tmp/claude-0/s/907448463739/scratchpad/repos/<owner>_<repo>/repo`), leitura de SKILL.md, código e testes, `grep` e `git log`. **Nenhum código dos repos foi executado** (nem instalação, nem testes). Conteúdo dos repos tratado como dado não confiável. Todas as citações abaixo são `arquivo:linha` no commit clonado.

Estrelas/forks: **não visíveis** nesta sessão (API do GitHub e HTML do github.com bloqueados pelo proxy, HTTP 403). Os clones `git` funcionaram normalmente.

---

## Resumo de veredictos

| Peça | Veredicto | Motivo curto |
|---|---|---|
| day-trader-skill / `trader-risk/check.py` | **REUSE parcial** (esqueleto + fingerprint + testes), reescrever domínio | Lógica determinística boa, mas presa a ações/US/Alpaca; bug em vendido; regra de duplicata incompatível com WIN; fail-open com estado ausente e relógio controlável |
| day-trader-skill / `trader-broker/ticket.py` | **ADAPT IDEAS ONLY** | Três portões + fingerprint + parser de "yes" são boas ideias; vínculo com a execução é prosa + clique humano, sem hook; específico de Alpaca |
| day-trader-skill / estado compartilhado `trader/*.json` | **ADAPT IDEAS ONLY** | Escrita atômica e log de decisões são bons; sem lock, sem schema_version, estado ausente = dia novo (fail-open) |
| day-trader-skill / Time Machine | **ADAPT IDEAS ONLY** (não usar como validação) | Bootstrap i.i.d. por horário, sem custos, gap conta -1R, histórico in-sample de ~60 pregões |
| tradermonty / `pre-trade-discipline-gate` | **ADAPT IDEAS** (+ possível REUSE de `approved_rules.py`) | Ótimo desenho fail-closed por whitelist e ledger de regras aprovadas; checklist é autodeclarado, sem frescor de artefatos, exit 0 em NO_GO |
| tradermonty / `drawdown-circuit-breaker` | **ADAPT** (reusar regras e validação estrita; reescrever loader) | Regras certas (perda diária, sequência de perdas + cooldown, semana/mês), validação estrita → HALTED; mas estado vazio/ausente = TRADING_ALLOWED, % da conta, calendário XNYS, só P&L realizado, horizonte swing |
| tradermonty / `trade-performance-coach` | **ADAPT IDEAS ONLY** | Taxonomia de comportamentos, escada de veredictos e "human decision gate" úteis; detecção por regex em inglês, multi-input raso (admitido), sem leitura de execuções reais |
| tradermonty / journal (`trader-memory-core`, `weekly-performance-digest`) | **AVOID** para day trade (ideias de métricas apenas) | Ciclo de vida de tese swing, YAML por trade, equity long-only; pesado demais para dezenas de trades/dia |
| tradermonty / manifests (`market-regime-daily` etc.) | **ADAPT IDEAS ONLY** | YAML declarativo com `decision_gate`, `manual_review`, `journal_destination` e validador; conteúdo (breadth US) irrelevante; não há executor |
| profit-ntsl-risco / `src/RiskKernel.src` | **REUSE** (MIT, com atribuição) como template NTSL, com acréscimos obrigatórios | Travas em código dentro do Profit, porteiro único, máquina de estados, contagem conservadora; **não tem stop diário em R$ nem teto de contratos**, estado zera ao reiniciar |
| profit-ntsl-risco / `docs/02-validacao.md`, `docs/03-checklist-conta-real.md` | **REUSE** (com atribuição) | Escada de validação e checklist em pt-BR, específicos de Profit/WIN, honestos sobre limitações |
| profit-ntsl-risco / `src/Strategy_PullbackEMA_VWAP.src` | **AVOID** como estratégia (ok como exemplo de sintaxe) | Sinal de exemplo não validado; o próprio autor diz que parâmetros "não são para ser lucrativos" |

---

## 1. Jakeschincariol/day-trader-skill

### Metadados e sinais de alerta
- Licença: **MIT**, "Copyright (c) 2026 Jake Schincariol" (`LICENSE`). Cópia/adaptação permitida mantendo o aviso de copyright e a licença.
- Histórico: **1 único commit** (squash) — `3d0f4ef` em 2026-10-20, "The Trader skill v2: 11 day-trading skills". Repo com ~7 semanas na data da análise. Sem histórico de evolução/issues visível.
- Testes: suíte `unittest` offline com fixtures reais (315 funções `test_`; `tests/test_risk.py` 523 linhas, `tests/test_broker.py` 307). Não executados.
- Sinais de alerta: repo novíssimo e "squashed"; tom de marketing ("And the craziest one is the Time Machine", README; exemplo construído em torno de "the reel" = vídeo de rede social); skill "Pelosi tracker" (gimmick); link para o site do autor (`opusjake.ai`) no plugin e README. Não encontrei funil pago no código (sem links de afiliado/curso). Dados de Yahoo/Stooq não oficiais.
- Escopo: ações/ETFs US, NYSE, Alpaca (MCP oficial) ou IBKR; dólares e "shares".

### 1.1 `trader-risk` — o gate PASS/BLOCK

O que o SKILL.md promete (`trader-risk/SKILL.md:1-18, 57-79`): stop obrigatório, perda máx. por trade, R:R mínimo, perda diária, trades/dia, janela de entrada, fingerprint da ordem, saídas nunca bloqueadas.

O que o código realmente faz (`trader-risk/check.py`):
- **É código determinístico, não prosa.** Função pura `check()` (`check.py:373-705`) processa ordens em ordem, simulando que cada PASS foi executado (pega estouro de limite "em lote").
- Defaults conservadores embutidos (`check.py:70-77`): `max_loss_per_trade_usd 50`, `max_daily_loss_usd 150`, `max_trades_per_day 3`, `min_reward_risk 1.0`, `require_stop True`, janela 09:45–15:30, `allow_short False`.
- Stop obrigatório e do lado certo; perda = qty × (entrada − stop) (`check.py:572-601`); R:R (`check.py:602-614`); perda diária = soma das **perdas máximas planejadas** (no stop) das entradas registradas hoje + lote (`check.py:388-396, 615-621`) — conta trade vencedor por inteiro (conservador, "orçamento de risco", não P&L realizado); trades/dia (`check.py:622-625`); janela em horário de NY com DST calculado à mão e feriados NYSE 2026-27 (`check.py:131-242`).
- Preço de referência para ordem a mercado: o **maior** entre a entrada do plano e um preço "fresco" (<15 min) (`check.py:487-503`), para que um plano antigo não subestime o risco.
- Saídas: só formato/ativo/short bloqueiam; o resto vira aviso (`check.py:658-661`). Bom princípio ("sair nunca é bloqueado").
- Fingerprint: SHA-256 (16 hex) dos campos Alpaca da ordem (`check.py:271-275`), gravado com cada veredito em `trader/state/risk.json` com escrita atômica tmp+`os.replace` (`check.py:798-810`).
- Exit code 1 se qualquer ordem bloqueada (`check.py:815`).

Bugs e fragilidades encontrados:
1. **Bug para vendido (short):** a referência usa `max(...)` para os dois lados (`check.py:495-497`). Para uma venda, um preço fresco **mais baixo** que o do plano aumenta o risco real (stop − entrada), mas o código fica com o plano (mais alto) e **subestima** a perda. O teste de short (`tests/test_risk.py:271-281`) não cobre esse caso; o teste "a lower price does not shrink the risk" (`tests/test_risk.py:188-190`) só cobre compra. Em WIN, vender é rotina → precisa `min` para venda.
2. **Regra de duplicata incompatível com WIN:** bloqueia qualquer entrada com mesmo (símbolo, lado) já colocada no dia (`check.py:646-650`; confirmado por `tests/test_risk.py:445-456`). Num único ativo (WIN), a 2ª compra do dia seria bloqueada como "duplicate". Para WIN a regra certa é "não aumentar posição aberta / não fazer preço médio", baseada na posição atual, não no histórico do dia. Além disso `placed_keys` não normaliza caixa do `side` (`check.py:397`) — "Buy" vs "buy" escapa.
3. **Fail-open com estado ausente:** `trader/state/broker.json` é opcional (`check.py:794`, `read_json(required=False)` em `check.py:259-263`); se sumir/for renomeado, o dia recomeça com 0 trades e R$0 de perda. JSON corrompido, por outro lado, falha fechado (`check.py:267-268`).
4. **Fail-open na contagem do que foi executado:** só registros com `status == "placed"` contam (`check.py:341-347`). Esse registro só existe se o Claude rodar `ticket.py result --status placed` **depois** de enviar a ordem (`ticket.py:541-569`) — passo descrito em prosa no SKILL.md (`trader-broker/SKILL.md:150-155`). Ordem enviada e não registrada = invisível para limites diários. Ordens feitas direto na corretora também são invisíveis.
5. **Entrada sem max_loss no log não conta na perda diária** (só aviso, `check.py:391-394`); com `require_stop: false`, a perda diária deixa de ser checada para aquela ordem (`check.py:583-588`).
6. **Relógio controlável pelo chamador:** `--now` e `--today` (`check.py:776-777`; `ticket.py:653-662`). Rodar `check.py --now "<hoje> 10:15"` às 16:30 passa na janela; `--today` com outro dia (nos dois scripts) zera contagens do dia. O `risk.json` grava `checked_at` real, mas `ticket.py` não o compara. Ou seja, o gate só funciona com agente honesto.
7. **Veredito vale o dia todo:** `ticket.py` só exige `risk["date"] == today` (`ticket.py:315-323`). Um PASS às 09:46 pode ser aprovado às 15:50 (depois da janela e com preço velho) — sem TTL nem rechecagem da janela.
8. Calendário: feriados só 2026-27; fora disso apenas **aviso** e segue (`check.py:221-223`) → fail-open.
9. Perda diária usa risco planejado, não realizado: slippage além do stop não entra.

Onde o limite "mora": em código (forte), **mas o vínculo entre o gate e o envio da ordem é prosa + o card "Allow once" do Claude** (`trader-broker/SKILL.md:22-31, 97-116`). Não há hook (PreToolUse) que leia `risk.json` antes de liberar `place_stock_order` (busquei `hooks`/`PreToolUse`: nada).

Portabilidade para WIN:
- Trocar `$`/shares por **pontos × R$0,20 × contratos** (tick = 5 pts = R$1,00/contrato); validar stop/alvo em múltiplos de 5.
- Remover checagens de caixa/% de posição/margem/OCC/ticker US (`check.py:475-484, 541-568`) e trocar por **teto de contratos** e margem de garantia por contrato.
- Sessão B3 em `America/Sao_Paulo` (sem DST desde 2019) com calendário B3; janela configurável dentro de ~09:00–18:25.
- Permitir venda e corrigir o `max/min`; trocar duplicata por "sem preço médio".
- Acrescentar **cooldown após perda** (minutos) — não existe no `check.py`.
- Perda diária = max(risco planejado consumido, P&L realizado do relatório do Profit) + risco aberto no stop.
- Estado do dia: exigir arquivo do dia criado explicitamente (ausente = BLOCK), relógio real em produção (flags de relógio só em modo teste).

Veredicto: **REUSE parcial** — aproveitar `check()` como esqueleto (função pura, lote simulado, reasons vs warnings, assimetria entrada/saída), `fingerprint()` e o estilo de testes com fixtures; reescrever todo o domínio. Atribuição MIT obrigatória nos arquivos copiados.

### 1.2 `trader-broker` — três portões, paper por padrão

O que faz (`trader-broker/ticket.py`): **não fala com corretora** (`ticket.py:1-34`). Renderiza ticket, marca READY só se o PASS de hoje tem o mesmo fingerprint e ninguém decidiu ainda (`ticket.py:326-340`), registra o "yes" literal com parser restritivo (`ticket.py:271-297`: tem de começar com "yes"/"y", recusa "all/both/batch", palavras de dúvida, números que não batem com a ordem, outros símbolos do lote), registra resultado/fills e monta ticket de zeragem (`ticket.py:586-628`).

Os três portões (`trader-broker/SKILL.md:22-31`): (1) PASS do trader-risk para aquela ordem exata hoje; (2) "yes" explícito no chat; (3) clique "Allow once" no card do Claude com a ferramenta em "Needs approval". Paper por padrão (`config.example.json`, `"paper": true`; `ALPACA_PAPER_TRADE=true`).

Robustez:
- O portão 2 é **transcrito pelo próprio Claude** (`--reply` é argumento que o modelo passa) — trilha de auditoria, não prova criptográfica de consentimento.
- O portão 1 tem os furos 4, 6 e 7 acima.
- O portão 3 é o único realmente duro (humano + permissão do cliente) — e depende de configuração correta do usuário.
- `broker.json` é "append only" por convenção, mas reescrito inteiro a cada gravação (`ticket.py:127-135`), editável.

Portabilidade: no lab WIN o Claude **não envia ordens**; a execução é do humano no Profit (ou da automação NTSL ligada manualmente). Logo o valor aqui são as ideias: fingerprint vinculando veredito ↔ artefato, "um yes por ordem", recusa de aprovação em lote, log de decisões. Veredicto: **ADAPT IDEAS ONLY**.

### 1.3 Estado compartilhado `trader/*.json`
Arquivos: `config.json`, `plan.json`, `orders.json`, `portfolio.json`, `prices.json`, `watchlist.json`, `entry.json`, `timemachine.json`, `alerts.json`, `metrics.json`, `state/broker.json`, `state/risk.json`, `state/alerts.json`, `state/news.json`, `state/pelosi.json` (contagem por grep). Cada skill lê o que a anterior escreveu (`README.md`, seção "How to use it").
- Positivo: escrita atômica tmp + `os.replace` (`check.py:806-810`, `ticket.py:127-135`); fingerprint amarra arquivos.
- Negativo: sem lock (corrida entre skills/agendamentos), sem `schema_version`, **ausência de arquivo = estado limpo** (fail-open), datas como string sem fuso explícito em alguns campos, `orders.json` sobrescrito pelo `flatten` (`ticket.py:609-615`).
- Veredicto: **ADAPT IDEAS ONLY** — para o lab: um diretório de estado por pregão, `schema_version`, arquivo de "abertura do dia" obrigatório, log JSONL realmente append-only (abrir em modo `a`, como faz o tradermonty em `check_pre_trade_discipline.py:840-850`), lock simples.

### 1.4 Time Machine
O que faz (`trader-timemachine/timemachine.py`): pool de razões OHLC/fechamento anterior por slot de 5 min de **sessões completas de 78 barras** (`timemachine.py:86, 335-343`); 10.000 caminhos sorteando com reposição barras do mesmo horário ±2 (`timemachine.py:349-391`); stop checado antes do alvo na mesma barra (conservador); "history" re-roda a regra ORB nas ~59 sessões anteriores (`timemachine.py:451-492`).
Limitações reais (algumas admitidas no SKILL.md):
- Bootstrap **i.i.d.** por barra: destrói autocorrelação, clusters de volatilidade, regime e dependência entre barras.
- **Sem custos, sem slippage**; gap através do stop conta como −1R (`trader-timemachine/SKILL.md:69-70`) — otimista.
- "History" é in-sample, ~60 pregões / ~33 disparos: amostra minúscula, sem walk-forward, sem correção de múltiplos testes.
- Não é harness de validação; é um "reality check" pré-trade de um setup específico.
Portabilidade: a ideia de bootstrap por horário do dia serve como sanity check de R:R para WIN (sessão B3 ~113 barras de 5 min), mas **não substitui** o harness (walk-forward, custos B3, slippage em ticks). Veredicto: **ADAPT IDEAS ONLY**; não usar como evidência de edge.

---

## 2. tradermonty/claude-trading-skills (apenas as peças pedidas)

### Metadados
- Licença: **MIT**, "Copyright (c) 2026 TraderMonty" (`LICENSE`). Cópia/adaptação permitida com aviso de copyright.
- Último commit: `4f936fa` em 2026-12-06 (PR #979) — muito ativo. CI extenso (`.github/workflows/ci.yml` e vários canários/nightlies), pre-commit, checagens de supply-chain.
- Testes (não executados): `pre-trade-discipline-gate` 212 testes; `drawdown-circuit-breaker` 71; `trade-performance-coach` 18.
- Sinais: README exibe badges star-history/"trending"; muitos skills dependem de FMP (API paga) — **não** os três analisados. Foco declarado: investidor US, swing trade como satélite. Sem funil de venda visível no código analisado. Risco principal: complexidade e velocidade de mudança (coach se declara "beta", `trade-performance-coach/SKILL.md:131-133`).
- Não há hooks do Claude Code (o diretório `scripts/hooks` são checagens de pre-commit; grep por `PreToolUse` sem resultado). Tudo é **advisory**.

### 2.1 `pre-trade-discipline-gate`
O que faz (`skills/pre-trade-discipline-gate/scripts/check_pre_trade_discipline.py`): lê um arquivo de checklist por candidato e devolve `GO / REVIEW_REQUIRED / NO_GO / NO_ACTIONABLE_ORDERS`, com ranking em que NO_GO supera REVIEW_REQUIRED (`:44-49, 394-412`). Bloqueia (`:362-391`, `SKILL.md:163-176`): entrada fora do plano escrito, stop não predefinido, tamanho fora do plano, risco efetivo > planejado, perda realizada dentro da janela de "revenge" (padrão 24 h, `:860`), regime `REDUCE_ONLY/CASH_PRIORITY`, circuit breaker `COOLDOWN/HALTED`. Grava relatório JSON/MD e uma linha JSONL de journal (append real, `:840-850`).

Pontos fortes (copiáveis como padrão):
- **Whitelist fail-closed:** só `NEW_ENTRY_ALLOWED` e `TRADING_ALLOWED` passam; artefato ausente, ilegível, sem campo ou com valor desconhecido → `REVIEW_REQUIRED` (`:288-324`).
- Booleanos estritos (`value is True`, `:165-166`) — "yes"/"1" não contam.
- Números de risco validados com `Decimal`, rejeita NaN/∞/negativo/bool (`:169-183`).
- **Ledger de regras aprovadas** (`approved_rules.py`, só stdlib; `manage_approved_rules.py`): regras aprovadas na revisão mensal entram no gate e cada candidato precisa de acknowledgement `followed/not_applicable`; `exception` sempre vira REVIEW_REQUIRED (`:544-553, 556-610`; `SKILL.md:89-142`). Histórico append-only, rule_id por hash do texto normalizado, supersede/retire/restore com invariantes.

Fragilidades:
- **Checklist autodeclarado:** `entry_in_written_plan`, `stop_predefined`, `size_within_plan` são booleanos que o próprio usuário/agente preenche; o gate não verifica contra plano nem ordem. Não há limite absoluto de risco (só actual ≤ planned).
- **Sem frescor dos artefatos:** um `circuit_breaker_decision` antigo com `TRADING_ALLOWED` é aceito (não há comparação de `as_of_date`/`generated_at` em `:288-324`).
- **Janela de revenge fail-open:** diretório de teses ausente → zero perdas, sem aviso (`:194-196`); arquivo de tese ilegível → pulado com aviso (`:199-205`) e o gate segue.
- `--as-of` controlável: um `as_of` no passado esconde perdas recentes (`:255, 284-285`).
- **Exit code 0 mesmo em NO_GO**, a não ser com `--fail-on-non-go` (`:929-931`) → pipelines ingênuos passam.
- Datas "só dia" viram 00:00 ET (`:104-113`) — para intraday precisa timestamp completo.
- Acoplado ao `trader-memory-core` (importa `thesis_store.py` por caminho, `:436-445`).

Portabilidade WIN: o janela de revenge é configurável em horas (`--revenge-window-hours 0.25` = 15 min), mas lê teses YAML swing. Para WIN: substituir checklist autodeclarado por checagens derivadas do plano/ordem gerados pelo lab, usar BRT e timestamps completos, exigir frescor, exit≠0 em qualquer não-GO.
Veredicto: **ADAPT IDEAS**; `approved_rules.py`/`manage_approved_rules.py` são candidatos a **REUSE** (stdlib, bem testados) para o "ledger de regras do trader" do lab.

### 2.2 `drawdown-circuit-breaker`
O que faz (`skills/drawdown-circuit-breaker/scripts/check_circuit_breaker.py`): lê teses YAML, soma P&L **realizado** e decide `TRADING_ALLOWED / COOLDOWN / HALTED`. Regras padrão (`:52-57`; `SKILL.md:52-59`): perda diária 2% da conta → HALTED até a próxima sessão; 2 perdas terminais seguidas → COOLDOWN 24 h após a última; semana 5%; mês 8%. Cada regra tem `active_until` (`:614-686`).

Pontos fortes:
- **Validação estrita → HALTED:** arquivo malformado, evento de ledger sem `realized_pnl`, história incoerente, IDs duplicados → `data_quality: PARTIAL` + `incomplete_state_data` HALTED (`:249-296, 308-350, 688-700`). Bom exemplo de fail-closed.
- Soma com `math.fsum` e checagem de finitude (`:297-305`); comparações corretas (`realized_today <= -threshold`, `:614`); streak contado de trás pra frente, zera em resultado ≥ 0 (`:547-557`); cooldown em horas reais atravessando DST (`:630-636`).
- Calendário de pregões via `pandas-market-calendars==5.2.2` (`requirements.txt`; `_market_calendar.py:47-54` suporta XNYS/XNAS/XTKS/XLON — **sem B3**).

Fragilidades:
- **Estado ausente ou vazio = `TRADING_ALLOWED` (`EMPTY_STATE`)** por design (`:308-316`; `SKILL.md:46`). Um `--state-dir` errado (padrão relativo `state/theses`, `:811`) ou cwd errado libera trading. Fail-open perigoso.
- Exit code 0 para qualquer recomendação (`:857`); é recomendação, "does not enforce broker-side blocks" (`SKILL.md:12, 174`).
- Só P&L realizado: no intraday, perda aberta não conta até fechar.
- Limites em % de `--account-size` (obrigatório, `:812`), não em R$ fixo; horizonte swing (cooldown 24 h, streak entre dias).

Portabilidade WIN: as quatro regras são exatamente as de um day trader, mudando unidades: perda diária em R$, `losing_streak_n` 1–2 **por pregão**, cooldown em minutos, semana/mês em R$; calendário B3 (o `pandas-market-calendars` tem calendário BMF/B3, mas seria preciso adicionar ao `_VENUES` e checar horário de futuros, que difere do à vista). Loader novo a partir do relatório de operações do Profit (CSV) em vez de teses YAML. Corrigir: estado ausente → HALTED (salvo flag explícita "primeiro dia"), exit≠0 se não ALLOWED, `as_of` = relógio real.
Veredicto: **ADAPT** (reaproveitar `evaluate_circuit_breaker` e o padrão de validação estrita; reescrever entrada/unidades).

### 2.3 `trade-performance-coach`
O que faz (`skills/trade-performance-coach/scripts/review_trade_performance.py`): recebe **um registro JSON/YAML** de trade (ou agregado mensal) e produz veredicto `OK / WARN / REVIEW_REQUIRED / RULE_VIOLATION / COOL_DOWN` (`:535-555`), tags de comportamento (`fomo_entry`, `revenge_trade`, `premature_exit`, `overconfidence_after_winner`, `stop_moved`, `size_creep`, `hesitation`, `rule_drift`; `:410-519`), regras para a próxima sessão (`:574-630`) e "human decision gate" com padrão `journal_only` (`SKILL.md:197-205`).

O que realmente detecta:
- Flags autodeclaradas (`actual.stop_moved`, `entry_before_confirmation`, `planned.setup_confirmed`...) e **regex em inglês no texto do journal** (`:420-457`). Ex.: revenge = `revenge|make it back|win it back|after.*loss` (`:431`) — `after.*loss` gera falso positivo em frases neutras ("moved stop after entry to limit loss"); journal em português nunca dispara.
- Não analisa sequência real de execuções (horário entre perda e reentrada, aumento de lote após perda, stop movido segundo o log de ordens).
- Multi-input é raso, admitido no código (`:812-825`): vários arquivos são embrulhados sem agregar por trade.
- `review_id` vindo do registro vira nome de arquivo sem sanitização (`:641-645, 835`) — path traversal local (o SKILL.md reconhece que "report-ID path safety" não foi avaliado, `:131-133`).
- `boolish()` trata qualquer não-string não-vazia como True (`:172-177`).
- Validação numérica boa (`:130-169`) e regras de "size_creep" corrigidas após review (comentários `:465-490`).

Portabilidade WIN: o valor está no **vocabulário** (tags com evidência obrigatória, linguagem "possible pattern", sem diagnóstico psicológico), na escada de veredictos e nas regras temporárias da próxima sessão. Para o lab, os comportamentos devem ser **calculados das execuções reais do Profit**: reentrada < N min após stop (revenge), aumento de contratos após perda (size creep/martingale), preço médio contra a posição, stop afastado (comparar ordens), overtrading (trades/dia acima do plano), operar fora da janela.
Veredicto: **ADAPT IDEAS ONLY**.

### 2.4 Journal: `trader-memory-core` e `weekly-performance-digest`
- `trader-memory-core` (16,6 mil linhas com testes): ciclo IDEA → ENTRY_READY → ACTIVE → CLOSED por tese, YAML com jsonschema, lock, postmortem com MAE/MFE (FMP opcional); equity **long-only**; futuros com `contracts × multiplier` assinado (`thesis_store_parts/positions_futures.py:1, 248`). Projetado para swing (poucas teses/semana). Para WIN (dezenas de trades/dia) é pesado e o modelo de "tese" não encaixa.
- `weekly-performance-digest`: win rate, expectancy, profit factor, R, padrões por dimensão (`generate_weekly_digest.py:203-340`) — métricas padrão, nada específico.
- Ideia aproveitável: ledger de `realized_pnl` por evento parcial; invariante "tick_value = multiplier × tick_size" testado em `futures-position-sizer` (`references/futures-contract-specs.md`) — útil para cadastrar WIN (0,20 × 5 = R$1,00) com teste.
Veredicto: **AVOID** como journal do lab; **ADAPT IDEAS** de métricas/invariantes.

### 2.5 Manifests de workflow (`workflows/market-regime-daily.yaml` etc.)
- YAML declarativo: passos com uma skill cada, `consumes/produces`, `decision_gate` + `decision_question`, `manual_review`, `journal_destination` (`market-regime-daily.yaml:26-107`; `workflows/README.md`). Há validador e geração de docs (`scripts/generate_workflow_docs.py` etc.), mas **não há executor** que imponha a ordem; `consumes` = "usar se disponível". `run_market_regime_daily.py` é um guia offline com fixtures fictícias.
- Conteúdo (breadth/uptrend US, exposure-coach) irrelevante para WIN.
- Veredicto: **ADAPT IDEAS ONLY** — o formato é bom para descrever o fluxo diário do lab (pré-abertura → checagem de estado → gate → pós-pregão → coach), com `decision_gate` humano explícito.

---

## 3. RMandarino/profit-ntsl-risco

### Metadados
- Licença: **MIT**, "Copyright (c) 2026 Raphael Amazonas Mandarino" (`LICENSE`). Pode copiar/adaptar com o aviso.
- Histórico: **1 commit**, `2fdb2d2` em 2026-08-17, "Add files via upload" (upload pela web). ~4 meses; sem histórico de evolução.
- Testes: **nenhum** (NTSL não tem framework de testes); no lugar, uma escada de validação documentada.
- Sinais: novo e de autor único; **nenhum link externo** (sem curso, grupo, afiliado). Documentação honesta sobre limitações. Algumas afirmações sobre semântica do NTSL não verificáveis aqui (ver abaixo).

### 3.1 `src/RiskKernel.src` — o que faz de fato
Travas, todas em código executado pela automação do Profit:
- Janela de entrada `HoraInicio/HoraFim` e zeragem compulsória `HoraZeragem` via `ClosePosition` (`RiskKernel.src:17-19, 194-195, 294-296`).
- Teto de operações/dia `MaxOperacoesDia` e trava por perdas seguidas `MaxPerdasSeguidas`; cooldown em barras após **qualquer** saída `CooldownBarras` (`:22-24, 298-303`).
- **Porteiro único** `podeAbrir` = janela ∧ sem posição ∧ estado zerado ∧ ops < teto ∧ perdas < teto ∧ cooldown cumprido (`:298-303`). Entrada só `if podeAbrir and sinal...` (`:326-350`). Sinal de compra e venda simultâneos se anulam (`:314-318`).
- **Sem pyramiding/preço médio dentro da estratégia**: exige `not temPosicao` e `estado = 0`.
- Máquina de estados 0 zerado / 1 pendente / 2 viva (`:47, 129-188`). Ordem pendente que não executa em `BarrasEsperaExecucao` conta como operação **e perda** (`:139-148`).
- Classificação conservadora da saída pela barra em que foi percebida: tocou stop inicial = perda; empate = perda; direção desconhecida = perda; ganho só com alvo cheio e saída não ambígua (BE armado ou zeragem) (`:162-188`).
- Stop/alvo em pontos a partir de `BuyPrice/SellPrice` (preço real), reenviados a cada barra com `SellToCoverLimit/SellToCoverStop(disparo, limite)` e espelho para vendido (`:205-286`); break-even com catraca (só melhora o stop) (`:218-235, 259-274`); `FolgaStopPts` para a stop não ficar sem execução (`:31, 237, 276`).
- VWAP manual com guarda contra reprocessamento intrabar (`:107-118`).
- Virada de pregão por `Date` zera contadores (`:83-100`).

O que **não** faz (pedido explícito na avaliação):
- **Stop diário em R$: NÃO existe.** O README lista "limite financeiro diário" como trava que falta (`README.md`, seção "Contribuindo"). O teto diário é só por contagem. O pior caso diário é implícito: `MaxOperacoesDia × (StopLossPts + FolgaStopPts) × R$0,20 × contratos` — com a config de referência (3 × (250+50) × 0,20) ≈ **R$180 por contrato**, sem contar custos, gap e a zeragem a mercado (o próprio checklist pede essa conta, `docs/03-checklist-conta-real.md`, "Parâmetros financeiros").
- **Máximo de contratos: NÃO é imposto no código.** `BuyAtMarket`/`SellShortAtMarket` sem quantidade; a quantidade vem do painel de Automação (`:321-323, 438-442`). O checklist manda configurar 1 contrato, mas nada no código impede 10.
- Nada contra ordens manuais do trader no mesmo ativo; pior: posição aberta fora da estratégia é **adotada** e protegida só na quantidade do painel (`:129-134, 421-436`).

Limitações reconhecidas pelo autor (e corretas como risco):
- **Reiniciar/recompilar/trocar parâmetro/recarregar gráfico zera `opsHoje` e `perdasSeguidas`** (`:444-450`; `docs/01-parametros.md`). É o furo central: a trava diária é contornável no meio do pregão. Observação minha (não verificada): ao religar, o NTSL recalcula sobre o histórico do gráfico; dependendo de como o Profit simula as barras anteriores, os contadores podem refletir trades **simulados** do próprio dia, não os reais — em qualquer caso, não refletem a conta.
- Zeragem por horário não é stop; depende do Profit vivo e conectado (`:357-364`).
- Três janelas sem proteção no livro: a barra da entrada (avaliação em candle fechado → stop só chega no fim da barra), pós-`HoraZeragem`, posição herdada sem preço (`:394-404`).
- Ordem pendente desistida não é cancelada; execução atrasada conta em dobro (`:384-392`).

Pontos que eu marcaria para verificar no Replay/simulador (não confirmados pela leitura):
- Semântica de `Time` (o autor afirma que é o horário de **fechamento** da barra, `:357-362`; `docs/01-parametros.md`). Se for o de abertura, a zeragem e a janela deslocam uma barra. Conferir plotando `Time` numa barra conhecida.
- Stop e alvo de cobertura enviados juntos (`:241-242, 280-281`): conferir se, quando um executa, o outro é cancelado antes de poder executar na mesma barra (risco de virar a mão). Se a posição virar, `estado` continua 2 e a seção 6 "adota" o lado oposto sem contar operação.
- Não há arredondamento ao tick: parâmetros fora de múltiplos de 5 geram preços inválidos no WIN.
- `BuyPrice` em posição com entradas múltiplas/manual (níveis recalculados a cada barra a partir dele, `:207, 251`).

Onde os limites moram: **em código dentro do motor de execução** — o mais forte dos três repos em termos de "código, não prosa" —, porém com **estado volátil**. A única trava que sobrevive a reinício é a da corretora/plataforma no nível da conta (se a corretora oferecer limite de perda diária/quantidade máxima — verificar com a corretora; não confirmado aqui).

### 3.2 Docs
- `docs/02-validacao.md`: escada de 5 degraus (revisão estática com 6 perguntas; backtest com ≥100 trades, drawdown antes de lucro, "não otimize aqui"; fora da amostra com parâmetros congelados; Replay ≥20 pregões; simulação ao vivo ≥20 pregões sem intervenção) e "qualquer alteração volta ao degrau 1". Simples, mas correto; falta custo B3 explícito no backtest (está no checklist), walk-forward, testes de robustez de parâmetros (há a dica de ±10% em `01-parametros.md`), deflação por múltiplos testes.
- `docs/03-checklist-conta-real.md`: checklist operacional pt-BR (candle fechado, 1 contrato, OCO desligado se o código gerencia saídas, perda máx. em R$, custos, critério de desligamento escrito antes, "se o dia travou, o dia acabou").
- `examples/config-win-5min.md`: parâmetros de referência e raciocínio (stop 250 = R$50/contrato; alvo 450 = R$90; folga 50 = 10 ticks).
- Veredicto: **REUSE com atribuição** como base dos documentos de processo do lab.

### 3.3 Veredicto RiskKernel
**REUSE** (MIT) como template NTSL em que o Claude só escreve a seção 8 ("SINAL DA ESTRATEGIA") a partir da regra do trader, com acréscimos obrigatórios:
1. Input `MaxContratos` e envio com quantidade explícita (`BuyAtMarket(Qtd)`) e trava `Qtd <= MaxContratos` no porteiro.
2. Stop diário em R$ **conservador**: acumular, a cada perda contabilizada, `(StopLossPts + FolgaStopPts) × ValorPonto × Qtd` (e a zeragem pelo pior caso), travando quando ≥ `PerdaMaxDiaR$`.
3. Cooldown opcional só após perda (hoje é após qualquer saída) e em minutos/barras.
4. Arredondamento de níveis ao tick de 5 pontos.
5. Teste explícito no Replay de stop+alvo na mesma barra, ordem atrasada e reinício no meio do pregão.
6. Documentar que a trava diária deve ser replicada no limite da corretora/conta e no gate Python do lab (que tem estado persistente).

---

## 4. Ideias mais reutilizáveis para o WIN lab (concretas)

1. **Template NTSL `RiskKernel.src` com porteiro único** (profit-ntsl-risco, MIT): o Claude gera apenas o bloco de sinal; o núcleo de risco fica congelado e versionado por hash. Acrescentar `MaxContratos`, stop diário em R$ por proxy conservador, cooldown pós-perda e arredondamento ao tick. "PR que mexe no sinal não mexe no núcleo" vira regra do lab.
2. **Fingerprint veredito ↔ artefato** (day-trader `check.py:271-275` + `ticket.py:315-340`): o gate Python emite PASS amarrado ao SHA-256 do arquivo NTSL/parâmetros (ou da ordem) **com TTL e relógio real**, e um **hook PreToolUse do Claude Code** recusa qualquer escrita/exportação para a pasta de estratégias do Profit sem PASS válido e recusa edição de arquivos de limites. Isso fecha os furos de "prosa + agente honesto" dos dois repos Python.
3. **Fail-closed por whitelist + validação estrita** (tradermonty `check_pre_trade_discipline.py:288-324`, `check_circuit_breaker.py:249-296, 688-700`): só valores explícitos liberam; ausente/desconhecido/malformado bloqueia. Corrigir os dois fail-opens encontrados: estado ausente ≠ dia limpo (exigir arquivo de abertura do pregão) e artefato velho ≠ válido (checar `as_of_date` = hoje BRT e idade em minutos); exit code ≠ 0 para qualquer não-GO.
4. **Circuit breaker intraday em R$** (regras de `drawdown-circuit-breaker` portadas): perda diária R$, 1–2 perdas seguidas → cooldown N minutos, perda semanal/mensal R$, com `active_until`, calendário B3, alimentado pelo relatório de operações real do Profit, somando P&L realizado + risco aberto no stop.
5. **Disciplina como dados, não prosa:** ledger de regras aprovadas com acknowledgement obrigatório (`approved_rules.py`, stdlib, MIT) + coach com taxonomia de comportamentos (tradermonty) **calculada das execuções** (revenge = reentrada < X min após stop; martingale/size creep; preço médio; overtrading; fora da janela), mais a escada de validação/checklist de conta real em pt-BR (profit-ntsl-risco `docs/02` e `docs/03`).

## 5. O que evitar
- Usar o Time Machine ou o "history" ORB como evidência de edge (in-sample, i.i.d., sem custos).
- Confiar em limites cujo único vínculo com a execução é instrução em SKILL.md ou um checklist autodeclarado.
- Copiar a regra de duplicata (símbolo+lado/dia) e o `max()` de referência para vendido do `check.py`.
- Usar `trader-memory-core` como journal de day trade.
- Tratar o contador diário do NTSL como trava confiável: reiniciar zera.

## 6. Atribuição ao reutilizar
Os três repos são MIT. Ao copiar código ou docs: manter o aviso "Copyright (c) 2026 <autor>" e o texto da licença MIT no arquivo copiado (ou num `THIRD_PARTY_NOTICES`), indicando origem (URL + commit: day-trader-skill `3d0f4ef`, claude-trading-skills `4f936fa`, profit-ntsl-risco `2fdb2d2`).
