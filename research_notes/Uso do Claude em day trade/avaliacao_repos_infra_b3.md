# Avaliação: infraestrutura Brasil/B3 (referência NTSL, custos/impostos, acesso a dados)

Data da auditoria: 07/12/2026. Grupo: "encanamento" específico do Brasil para um laboratório de day trade em WIN (mini-índice) em que o Claude **nunca decide trades**. Ele só (1) traduz regras escritas do trader para NTSL ou Python, (2) roda o harness de validação com custos reais, (3) aplica limites de risco rígidos e (4) analisa histórico real de operações, custos e impostos.

## 0. Método e limitações (leia antes)

- **Repositórios:** clonados com `git clone --depth 1` em pastas próprias, depois `git fetch --unshallow` para ver o histórico. No RepoRobos também baixei os branches remotos. Os clones ficaram em `/tmp/claude-0/s/907448463739/scratchpad/repos/{nelogica-skills,nota-do-trader,profitdll-wrapper,RepoRobos}/src`.
- **Nenhum código dos repositórios foi executado:** sem instalação, sem testes, sem scripts. Só leitura, `grep` e `git log`.
- **Bloqueios de rede nesta sessão:**
  - A API do GitHub (`gh api`) respondeu 403, então não há estrelas, forks nem o campo "license" da API. A licença foi verificada pelos arquivos do próprio repositório.
  - O WebFetch e o `curl` foram bloqueados pelo proxy da sessão para `www.b3.com.br`, `edu.b3.com.br`, `arquivos.b3.com.br`, `ajuda.nelogica.com.br`, `normas.receita.fazenda.gov.br`, `www.normasbrasil.com.br` e `www.mql5.com`. Para liberar, é preciso permitir esses hosts nas configurações de rede da sessão.
  - Por isso, todo fato web abaixo vem de **trechos de resultados de busca (WebSearch)**, marcados como **[snippet]**. Os únicos dados web que consegui ler diretamente foram os metadados do PyPI.
- **Datas:** "hoje" é 07/12/2026. Regras fiscais e tarifas mudam, então cada número traz o nível de confiança.

---

## 1. Resumo executivo

| Repo | O que realmente é | Licença | Último commit | Testes | Ordens reais? | Veredito |
|---|---|---|---|---|---|---|
| morettto/nelogica-skills | Cópia **verbatim** do Manual NTSL v4.7 e de cerca de 780 resumos de artigos da Central de Ajuda da Nelogica, empacotados como skills | **Nenhuma** (sem arquivo LICENSE e sem menção no README) | 12/11/2026 (4 commits no mesmo dia; um autor é "Nelodoc <nelodoc@agentes.local>", um agente automatizado) | Nenhum | Não se aplica | **AVOID** como dependência ou cópia. **ADAPT IDEAS ONLY**: estrutura das skills e lista de armadilhas, mas sempre lendo o PDF oficial baixado pelo próprio usuário |
| marcos-963/nota-do-trader | Calculadora HTML/JS de **uma única operação** (custos, IR, margem, preço médio), vinculada à venda de livros na Amazon | **Nenhuma** | 16/11/2026 (23 commits, criado em 15/11/2026) | Uma página HTML com 13 casos (`testes/contas.html`), sem CI | Não | **ADAPT IDEAS ONLY**. Não serve como motor fiscal: não faz apuração mensal nem compensação de prejuízo, e a margem de WIN está desatualizada |
| diogojrdev/profitdll-wrapper | Wrapper Python (ctypes) da ProfitDLL: market data, livro, histórico tick a tick (até 30 dias), roteamento de ordens, ingestão para SQLite/CSV/Parquet/Postgres | **MIT** (Copyright 2026 Diogo Ribeiro). A DLL é proprietária e não vem junto | 03/09/2026 (v0.4.1, 17 commits, 0.1.0 em 22/08/2026) | 242 funções `test_*` com backend falso, mais testes de integração marcados. CI: ruff, mypy, bandit, pip-audit | **Pode enviar.** O padrão é `mode="market_data"`; para rotear exige `mode="routing"` mais senha de roteamento. Não tem limites de risco nem modo papel | **ADAPT** (reuso possível só como coletor de dados, com o roteamento desligado ou removido) |
| wesleyzilva/RepoRobos | `main` tem só 3 arquivos NTSL e 1 .md. Os branches `abril_teoria` e `marco_Tradeoperador` têm cerca de 140 NTSL, 10 MQL5 (para XAUUSD/NAS100, não WIN), scripts Python e CSVs exportados do Profit | **Nenhuma** | main: 23/02/2026. `abril_teoria`: 04/04/2026 | Nenhum | NTSL e MQL5 executam ordens se forem ligados a uma conta real | **AVOID**. O backtest Python roda **ao contrário no tempo** (CSV vem do mais novo para o mais velho), não tem custos e os robôs usam funções que não existem no manual |

**Dados intraday de WIN, as duas melhores opções:**
1. **Nelogica "Base Histórica de Dados"** (paga, compra única): candles de 1 minuto e negócio a negócio do WINFUT desde 01/05/2012, em CSV via sFTP **[snippet]**.
2. **MetaTrader 5 em conta (demo ou real) de corretora brasileira**: séries `WIN$N`/`WIN$`/`WIN$D`, exportação M1 com o pacote Python `MetaTrader5`, que só funciona no Windows (verificado no PyPI). A profundidade varia por corretora **[snippet de fórum]**.

O export do Profit e a ProfitDLL servem para os meses recentes ou para ir montando um arquivo próprio daqui para frente, não para histórico longo.

---

## 2. Parte A: repositórios

### 2.1 morettto/nelogica-skills

**O que faz (lido no código e nos arquivos):**
- São 15 skills (8 de NTSL e 7 do Profit), 109 arquivos e cerca de 1,8 MB (`README.md:1-30`).
- O README diz: "Manual NTSL v4.7, 575 páginas" e "Central de Ajuda, 780 artigos, baixados em 12/11/2026" (`README.md:3`).
- As referências declaram cópia literal:
  - `ntsl-fundamentos/SKILL.md:8`: "Conteúdo verbatim em `refs/`".
  - Cada arquivo em `refs/` diz "Conteúdo extraído verbatim do manual (títulos e referências de página preservados)" e cita a URL do PDF oficial `downloadserver-cdn.nelogica.com.br/content/profit/manual_ntsl/ManualNTSL.pdf` (ex.: `ntsl-fundamentos/refs/01-estrutura-e-fluxo.md:3-5`).
- As refs do Profit são verbetes de cerca de 540 caracteres em média, cada um com a URL `ajuda.nelogica.com.br/...` e a data de atualização (ex.: `profit-modulos-plugins-e-dados/refs/02-datafeed-dll.md`).

**Licença e legalidade (pontos centrais):**
- **O repositório não declara licença nenhuma.** Não há `LICENSE`, e nenhuma ocorrência de MIT, CC, Apache ou "licença" sobre o conteúdo (busca no repositório inteiro). Sem licença, o padrão no GitHub e na Lei 9.610/1998 é "todos os direitos reservados". O repositório não concede nada a terceiros.
- Mesmo que concedesse, **não poderia licenciar o texto da Nelogica**:
  - O manual (575 páginas) e os artigos da Central de Ajuda são obras protegidas da Nelogica.
  - A Lei 9.610/98 exige autorização prévia e expressa para reprodução (art. 29). As exceções do art. 46, como citar trechos com a fonte, não cobrem a reprodução integral de um manual inteiro.
  - O fato de o PDF ser público para download não equivale a licença de redistribuição.
- **Não encontrei permissão da Nelogica.** As buscas por termos de uso da Nelogica sobre reprodução não trouxeram o texto dos termos do site **[snippet]**. Só apareceram os termos do Comdinheiro, produto da Nelogica, que reservam a titularidade e vedam a revenda de dados **[snippet]**.
- Nada no repositório indica autorização ou vínculo. O commit `a5e8fdc` tem como autor "Nelodoc <nelodoc@agentes.local>", um pseudônimo de agente automatizado, não um domínio da Nelogica.
- **Conclusão legal (confiança média-alta; não sou advogado):** redistribuir o conteúdo é muito provavelmente infração de direito autoral. O laboratório não deve copiar, vendorizar nem republicar essas skills.
- **Alternativa legítima:** o próprio trader baixa o PDF oficial da Nelogica. O lab indexa localmente, só para uso privado, e as nossas skills trazem só resumos próprios com citações curtas e o número da página.

**Qualidade (problemas concretos):**
- **Artefatos de extração de PDF corrompem exemplos de código**, o que é perigoso para gerar NTSL.
  - `ntsl-fundamentos/refs/04-funcoes-e-procedimentos.md:43-60`: as declarações aparecem como `nValor nMedia` / `: Float;` / `: Float;`, e a atribuição `:= 100;` ficou deslocada para a linha 60.
  - A linha 57 mistura duas linhas: `nValor nMedia := CalcMediaSimples(nValor, nPeriodo);`.
- **Conteúdo duplicado:** cada seção aparece duas vezes (`## X` e depois `### X` com o mesmo texto).
  - `04-funcoes-e-procedimentos.md:18` e `:100` têm o mesmo parágrafo.
  - `02-variaveis-tipos-series.md` repete o capítulo inteiro (CompareFloat nas linhas 1029 e 2175).
  - Isso infla o contexto do agente sem acrescentar nada.
- **Assinatura truncada** justamente na seção "Assinaturas conferidas": `ntsl-backtesting-e-ordens/SKILL.md:26`, `BuyStop(... bCanReversePosition:` sem tipo nem fechamento.
- **Verbetes da Central de Ajuda truncados:** 260 de 780 terminam no meio de uma frase. Exemplo: `profit-pro-plataformas-versoes-e-licencas/refs/02-duvidas-comuns.md:13` termina em "Dessa forma, a utilização de d". Não substituem o artigo.
- **Erro factual:** "RLP (relação de repasse de liquidez)" em `profit-pro-plataformas-versoes-e-licencas/refs/00-planos-e-precos.md:3`. Na B3, RLP é *Retail Liquidity Provider*.
- **Preços datados de uma única corretora** (Nova Futura, 12/11/2026) em `00-planos-e-precos.md:5-12`. O próprio texto avisa que mudam.

**O que é bom (vale como ideia):**
- O "SKILL.md" de cada área é curto, com "regras que não se negociam" tiradas do Anexo 28 do manual.
- `ntsl-backtesting-e-ordens/SKILL.md:10-19` lista armadilhas de ordens no mesmo fluxo:
  - `BuyAtMarket; CancelPendingOrders;` não cria ordem nenhuma.
  - Não existe posição dentro do mesmo fluxo.
  - `CompareFloat` em vez de `=`.
- A instrução "não invente função; se não está no manual, diga que não achou" (`ntsl-fundamentos/SKILL.md:26`) é exatamente o comportamento que o lab precisa.
- Semântica de backtest útil: "No modo de backtest OHLC, as ordens são simuladas com base no preço de abertura do candle" (`ntsl-backtesting-e-ordens/refs/01-conceitos-de-backtest.md:45`). O modo Tick a Tick simula Limit e Stop no nível real (`:29`).
- **Uso que fiz nesta auditoria:** a lista das 38 funções de backtest (`ntsl-backtesting-e-ordens/SKILL.md:41`) permitiu checar os robôs do RepoRobos (seção 2.4). Isso mostra o valor de ter um índice de funções válidas. O lab deve montar o **seu** índice a partir do PDF oficial.

**Testes e manutenção:** nenhum teste, nenhuma validação automática de que as assinaturas compilam. Tudo foi gerado em um único dia.

**Veredito: AVOID** (risco legal e qualidade de extração). **ADAPT IDEAS ONLY:**
- Ter skill por área e lista de armadilhas.
- Montar um "linter" de nomes de função a partir de um índice extraído localmente do PDF que o usuário baixou.
- Sempre citar a página do manual.

### 2.2 marcos-963/nota-do-trader

**O que faz:**
- É um único `index.html` de cerca de 188 KB, com JS embutido, mais `en/index.html` (Forex/ouro), QR codes e textos para colocar nos livros.
- `COMO-PUBLICAR.md:1-33` e `PAGINA-FINAL-DO-LIVRO.md` mostram que o objetivo é ser a "ferramenta de apoio" de livros vendidos na Amazon (links ASIN em `index.html:577-584`).
- A calculadora simula **uma** operação (entrada, stop e alvo): custos, IR, "dedo-duro", margem e cenários.
- Tem abas extras (Diário, Mesa proprietária, Pre-market). A Pre-market chama APIs públicas de câmbio (`index.html:1491-1505`).
- O código expõe `window.__notaTeste` para a página de testes (`index.html:1747`).

**Licença:** nenhuma. Não há LICENSE nem aviso no HTML. Não é reutilizável legalmente como código.

**Último commit e testes:**
- 23 commits entre 15 e 16/11/2026, um único autor.
- `testes/contas.html:24-39` tem 13 casos feitos à mão (ponto do WIN, WDO, pips, IR 20%), rodados no navegador. Não há CI nem testes de impostos mensais.

**Regras verificadas contra o que vale em dezembro de 2026:**

| Item | No repo (arquivo:linha) | Situação em dez/2026 | Avaliação |
|---|---|---|---|
| Valor do ponto WIN | R$ 0,20/pt (`index.html:641`); tick de 5 pts usado nos exemplos | R$ 0,20 por ponto, tick de 5 pontos (especificação B3) | **Correto** (alta) |
| IR day trade | 20% (`index.html:866`) | 20% continua. A MP 1.303/2025, que unificaria em 17,5% (mantendo 20% no day trade), **caducou**: foi retirada de pauta na Câmara em out/2025 e as regras anteriores seguem **[snippet: Agência Câmara, Contábeis, Exame]** | **Correto** (alta) |
| Base do IR | IR = 20% × lucro líquido **de uma operação** (`index.html:868`, função `tax`) | O IR é sobre o **resultado líquido mensal** de day trade, depois de compensar prejuízos de day trade acumulados | **Simplificação enganosa** para análise real. Serve só para ilustrar uma operação |
| IRRF ("dedo-duro") | 1% do lucro da operação (`index.html:866`) | 1% sobre o resultado positivo do day trade apurado pela corretora (por dia), dedutível do IR do mês | **Aproximadamente correto**. A base real é o resultado diário consolidado na corretora, não cada trade |
| DARF | Código 6015, até o último dia útil do mês seguinte (`index.html:940`) | Igual | **Correto** (alta) |
| Compensação de prejuízo | "Prejuízo de day trade só compensa lucro de day trade, nos meses seguintes" (`index.html:940`) | Prejuízo de day trade só compensa lucro de day trade, no mesmo mês ou nos seguintes, sem prazo **[snippets: XP, InfoMoney, Portal Tributário citando o Perguntas e Respostas da RFB]**. A redação literal do art. 65 da IN RFB 1.585/2015, vista só em snippet, diz "realizadas no mês". O programa da Receita faz o carregamento **[snippet]** | **Correto na essência** (alta para "só com day trade"; média para os detalhes de carregamento). A calculadora **não implementa** compensação nenhuma |
| Prejuízo de operações comuns contra lucro de day trade | Não trata | **Fontes conflitantes** **[snippets]**: um especialista no InfoMoney diz que não pode. A redação geral do Perguntas e Respostas abre margem | **Não verificável aqui.** No lab, manter as caixas separadas e marcar para validação com contador |
| Isenção de R$ 20 mil | "Não existe para mercado futuro" (`index.html:940`) | Correto | **Correto** (alta) |
| DARF mínimo de R$ 10 | Ausente | Abaixo de R$ 10, o valor se acumula para os meses seguintes (Lei 9.430/96, art. 68; conhecimento prévio, não reverificado nesta sessão) | **Faltando** (média-alta) |
| Emolumentos + registro WIN | R$ 0,30 por contrato por ponta (`index.html:596`, ×2 em `:852`) | Cerca de R$ 0,25 por ponta (R$ 0,50 a 0,51 ida e volta) na primeira faixa de PF **[snippets: B3 Educação, calculadoras]**. Varia por faixa de volume e versão da tabela B3 | **Conservador** (cerca de +20%). Aceitável como teto, mas é rotulado como "referência" sem data nem fonte |
| Emolumentos WDO | R$ 1,10 por ponta (`index.html:595`) | Não verifiquei | **Não verificável** nesta sessão |
| Margem WIN | R$ 100 (`index.html:596`); exemplo com R$ 120 (`:613`) | A B3 fixou **margem mínima de day trade de R$ 155** para o mini-índice desde 02/02/2026 (Ofício Circular 059/2025) **[snippet: página B3 "Margem mínima requerida", InfoMoney]** | **Desatualizado/errado.** Abaixo do mínimo da B3 |
| Swing: IRRF 0,005% | Aplicado sobre o lucro, "simplificado" (`index.html:866`, `:941`) | Nos futuros, a base é a soma dos ajustes diários positivos. O próprio texto admite a aproximação | Aproximação declarada |
| Slippage | Stop = 2× (entrada e saída a mercado), alvo = 1× (`index.html:848`) | Hipótese razoável (alvo com ordem limitada) | OK como premissa explícita |

**Segurança:** não envia ordens e não coleta dados. Guarda tudo no `localStorage` e só chama APIs públicas de câmbio.

**Veredito: ADAPT IDEAS ONLY.**
- Vale aproveitar a lista de linhas de custo (corretagem, emolumentos, spread, slippage assimétrico entre stop e alvo), o alerta "custos levam o alvo a zero", "quantos stops até zerar" e as notas fiscais em linguagem simples.
- Não vale reutilizar o código (sem licença), nem os números (margem errada, emolumentos sem data), nem tratar como motor fiscal. O lab precisa de uma apuração **mensal**: separar day trade de comum, carregar prejuízo, abater IRRF e somar o DARF mínimo.

### 2.3 diogojrdev/profitdll-wrapper

**O que faz:**
- É um wrapper Python sobre a ProfitDLL (C/Pascal, `stdcall`), escrito só com a biblioteca padrão (`README.md:42-51`).
- Tem 7.060 linhas em `src/` e cobre:
  - Market data: trades, livro e price depth (`client/_market_data.py`).
  - Histórico tick a tick (`get_history_trades`, `client/_market_data.py:146-159`).
  - Ingestão para SQLite, CSV, Parquet ou Postgres/TimescaleDB, com o CLI `profitdll-ingest` (`ingest/runner.py`, `ingest/schema.py`).
  - Roteamento: limite, mercado, cancelamento e posição (`client/_routing.py`).
- PyPI (lido diretamente): versões 0.1.0 (22/08/2026) até 0.4.1 (03/09/2026).

**Licença:** MIT (`LICENSE`). O README deixa claro que não tem vínculo com a Nelogica e que a DLL proprietária não é distribuída (`README.md:26-38`, `:134-147`).

**O que a ProfitDLL exige:**
- **Licença paga da Nelogica.** A inicialização usa uma `ACTIVATION_KEY` mais usuário e senha (`.env.example:9-11`, `README.md:140-145`).
- **Preço não público.** As buscas não acharam tabela. A Customer Dev diz que condições e preço da licença são definidos pela Nelogica conforme o uso **[snippet]**.
- **Windows.** A DLL é PE32/PE64 `stdcall` (`README.md:122`). A própria Nelogica publicou o artigo "ProfitDLL no Linux", com Python para Windows dentro do Wine (verbete em `nelogica-skills/profit-modulos-plugins-e-dados/refs/02-datafeed-dll.md`).
- **O roteamento** exige conta na corretora habilitada e uma **senha de roteamento**, diferente da senha de login (`.env.example:13-20`).
- **Limitações relevantes** (`README.md:294-314`):
  - **O histórico de trades fica limitado a 30 dias pelo servidor.** Pedidos mais antigos geram `HistoryPeriodLimitError` (`_bindings/errors.py:92-97`).
  - Só um ciclo de vida da DLL por processo.
  - Com a ProfitDLL não dá para montar histórico profundo, só ir acumulando daqui para frente.

**Envia ordens reais por padrão?**
- **Não por padrão.**
  - `ProfitClient(..., mode: Mode = "market_data")` (`client/_client.py:87`).
  - `mode="routing"` sem `routing_password` gera `ValueError` (`client/_client.py:95-100`).
  - As funções de envio resolvem a senha de roteamento e falham se ela não existir (`client/_routing.py:36-55`).
- **Mas não há proteção de risco nenhuma.**
  - Não existem limite de quantidade, kill switch, limite de perda nem modo papel (a busca por `max_qty`, `kill`, `dry_run`, `paper` em `src/` não achou nada).
  - Também não há distinção entre simulador e produção: quem decide é o `BROKER`/conta do `.env`. O comentário em `_types/accounts.py:16` diz "3 = Nelogica Simulator".
  - Scripts em `scripts/` enviam ordens a mercado de compra e venda sem confirmação interativa (`scripts/test_simple_market_order.py:135-176`) para o broker do `.env`, com padrão `15003` (`:82`).
  - Os exemplos `04_send_order.py` e `06_trading_bot_sample.py` enviam ordens limitadas reais se a conta for real.

**Qualidade:**
- Pontos bons: arquitetura "pure enqueue" (callbacks só enfileiram), dataclasses imutáveis, erros tipados (`_bindings/errors.py`) e testes com backend falso (`tests/fakes/backend.py`), num total de 242 funções `test_*`.
- CI com ruff, mypy, bandit e pip-audit (`.github/workflows/ci.yml`).
- Ingestão com conclusão pelo callback de progresso em vez de "silêncio" (`ingest/runner.py:1-20`).
- Pontos fracos:
  - Projeto jovem (cerca de 2 semanas de commits) e de um único autor.
  - O README se contradiz no número de testes (287 em `README.md:22`, 225 em `:324`).
  - Não suporta ordens stop (`client/_routing.py:88-91`).
  - Não verifiquei se a ABI bate com a DLL atual, porque não executei nada.

**Veredito: ADAPT**, com reuso possível só como **coletor de dados**:
- Usar apenas `mode="market_data"` e o `ingest`.
- Fazer um fork ou wrapper que **remova ou bloqueie `_routing`**, já que no lab o Claude nunca roteia.
- Rodar o coletor diariamente (cada janela até 30 dias) para montar o arquivo tick a tick próprio.
- Pré-requisitos: licença ProfitDLL e Windows (ou Wine).

### 2.4 wesleyzilva/RepoRobos

**O que realmente existe:**
- `main` (HEAD de 23/02/2026) tem só 4 arquivos: `TS/TS_fev/Profit/fev_PriceActionNewton.ntfl`, `fev_mediasTrend9_20_50_200.ntfl`, `fev_roboMediasTrend.ntr` e `teoria_preservar_dinheiro.md`.
- O conteúdo grande está em outros branches (`git ls-remote`):
  - `marco_Tradeoperador` (11/03/2026): cerca de 139 `.ntsl` e 10 `.mq5`.
  - `abril_teoria` (04/04/2026): 8 scripts Python, cerca de 105 CSVs exportados do Profit, "skills" e "agents" para Copilot.
  - `chore/ruleset-protection`: cerca de 374 CSVs de resultados.
- As **MQL5 não são para WIN.** Os arquivos `automacao_backtests/REVERSAO_MEDIA/mql5/*.mq5` têm todos o mesmo cabeçalho copiado de "mar_MT5_PPV01_exemplo.mq5 … Ativo sugerido: XAUUSD (Ouro) ou US30". `plataformas/mql5/` traz XAUUSD e NAS100 para Tickmill (README do branch `marco_Tradeoperador`).

**Licença:** nenhuma, em nenhum branch.

**Problema adicional:** o branch `abril_teoria` **republica dados de mercado B3 exportados do Profit** (`DadosCandlesBacktest/*/WINFUT_F_0_*.csv`, WDOFUT etc.). Isso provavelmente viola as políticas de consumo de market data da B3 e da Nelogica. Fornecedores como a Cedro também proíbem redistribuição sem autorização **[snippet]**.

**Look-ahead e correção, Python (`abril_teoria:scripts/walk_forward_win.py`):**
1. **Simulação de trás para frente (bug fatal).**
   - O CSV do Profit vem em ordem **decrescente**: a primeira linha de `DadosCandlesBacktest/2022_24/WINFUT_F_0_15min.csv` é 28/12/2023 18:15 e a última é 03/01/2022 09:00.
   - `ler_csv` (linhas 79-106) não lê a data nem reordena, e `simular` (linhas 172-244) trata `rows[i+1]` como "próximo candle".
   - Na prática, as médias e o ATR em `rows[i-k..i]` são candles **futuros**, e o "próximo candle" das saídas é o **anterior**. O resultado não tem significado nenhum.
2. **Vendas nunca acontecem.** `calc_forca` devolve `massa*vrat*100`, com `massa = abs(...)/rng` sempre ≥ 0 (linhas 133-141). Por isso a condição de venda `(-forca) >= forca_min` (linha 238) nunca é verdadeira.
3. **O candle seguinte à entrada é pulado.** A entrada acontece no fechamento do candle i. Na iteração i+1, a saída checa `rows[i+2]` (linhas 184-207), e o candle i+1 nunca é avaliado.
4. **Não é walk-forward.**
   - Os parâmetros são fixos e "calibrados com dados reais de 2020-2026" (linha 68), ou seja, incluem o período de "teste" (vazamento).
   - Não há otimização na janela de treino, só a comparação de três períodos com o critério "teste ≥ 60% do treino" (linha 75).
5. **Custos zero.** Os resultados ficam em pontos, sem emolumentos, corretagem, slippage ou IR (o arquivo não tem nada disso).
   - `scripts/analisa_backtest_profit.py:38-39` tem `CUSTO_POR_TRADE_RS = 5.00` (spread mais slippage), sem B3, sem IR e sem apuração mensal.
6. **Série contínua ajustada.**
   - `WINFUT_F_0` é a série contínua do Profit com ajuste de rolagem. Os preços (172.466 em 28/12/2023) estão bem acima do contrato negociado na época (cerca de 135 mil pontos, de memória).
   - Isso distorce níveis absolutos e regras em pontos ou porcentagem.
   - As janelas de indicadores também atravessam dias e rolagens sem tratamento.

**NTSL (correção e realismo):**
- `main:TS/TS_fev/Profit/fev_roboMediasTrend.ntr`:
  - O cabeçalho diz "Autor: Wesley (Gemini Code Assist)" (linha 3).
  - Usa `SetStopLoss`, `SetProfitTarget` (linhas 42-43), `Buy(...)`, `SellShort(...)`, `Sell(...)` (78, 82, 92) e `BuyToCover(...)` (99). **Nenhuma dessas consta da lista de 38 funções de backtest do Manual NTSL v4.7.** O manual usa `BuyAtMarket`, `SellShortAtMarket`, `SellToCoverAtMarket`, `BuyToCoverAtMarket` etc.
  - É sintaxe de EasyLanguage alucinada. Provavelmente nem compila (verificar no editor).
  - Não zera a posição no fim do pregão, então não é day trade.
- `marco_Tradeoperador:automacao_backtests/BREAKOUT/ntsl/mar_BRK_04_v1_maxmin_abertura_dia.ntsl`:
  - Usa `SellAtMarket` (linhas 56 e 71), que **não existe no manual v4.7** (o correto é `SellToCoverAtMarket`), e `exit` (56-57), que não está documentado.
  - Registra `fPrecoEntrada := Close` (78, 85). Porém, no backtest OHLC do Profit, a ordem executa na **abertura do candle seguinte** (manual, conceitos de backtest). O P&L do "gestor de risco" embutido (40-55) usa preços errados e ignora custos (só `ValorPorPonto`).
  - Stop e alvo são checados no `Close` (71-72), não dentro do candle.
  - Não há zeragem por horário.
  - Ponto positivo: tem a **ideia** de trava de perda diária, semanal e de stops consecutivos dentro do robô (linhas 36-57).
- MQL5 (`REVERSAO_MEDIA/mql5/mar_REV_01_v1_pullback_mme21.mq5`):
  - Usa o candle fechado `[1]` (linhas 174-178), o que é correto contra look-ahead.
  - `CTrade` envia ordens reais (`trade.Buy`/`trade.Sell`, linhas 340 e 364) quando o EA roda em conta real com AutoTrading ligado.
  - O filling `ORDER_FILLING_IOC` (linha 102) é pensado para CFD.
  - Não modela comissão.

**Testes:** nenhum. Existe `_scripts/validate_ntsl.py` no branch `abril_teoria`, mas não o executei.

**Veredito: AVOID.** Ideias que se aproveitam:
- O formato do export CSV do Profit (seção 3.2).
- A trava de risco diária e semanal dentro do NTSL, como lembrete do que o lab deve impor por fora.
- Os erros servem de **casos de teste negativos** para o harness: dados em ordem decrescente, sinal nunca simétrico, candle pulado, funções inexistentes.

---

## 3. Parte B: dados intraday de WIN

### 3.1 Quadro comparativo

| Opção | Custo | Profundidade | Granularidade | Formato | Ressalvas |
|---|---|---|---|---|---|
| **Nelogica Base Histórica de Dados** | Pago, "aquisição única" (escolhe período, formato e ativos). Preço **não público** (não achei) | WINFUT/WDOFUT e INDFUT/DOLFUT intraday e tick **desde 01/05/2012**; Bovespa intraday desde 01/01/2017; diário BM&F desde 2005 **[snippet: Central de Ajuda Nelogica, "Disponibilidade de Dados Históricos para exportação em .CSV" e "Introdução ao produto Base Histórica de Dados"]** | Daily; Intraday = **candle de 1 minuto**; Trade = negócio a negócio (Times & Trades) **[snippet]** | CSV por sFTP **[snippet]**; layout no artigo "Tipos de Arquivos e Exemplos de Layout" | Uso pessoal; sem redistribuição. Conferir se vem por contrato (WINZ26 etc.) ou só contínua. Um blog da Nelogica diz que só há intraday de 1 min, então os demais tempos gráficos precisam ser agregados **[snippet]** |
| **Export do Profit (gráfico → CSV)** | Incluso na assinatura (Profit Pro cerca de R$ 165/mês na Nova Futura em 12/11/2026, segundo o repo nelogica-skills; muitas corretoras zeram com RLP) | **[snippet, artigo "Como exportar dados para o Excel"]**: cerca de 2 anos para tempos gráficos; teto de candles de **50.000 no Profit Pro** e **100.000 no Ultra / Automação Premium**. Evidência empírica no RepoRobos: 1 min WINFUT de 26/09/2025 a 30/12/2025 (36.540 linhas), 5 min de 19/06/2024 a 30/12/2025 (43.421 linhas), 15 min em blocos de 2 anos desde 11/2020 | 1 min ou mais; "Trade" também aparece listado como export do Profit Pro **[snippet, página antiga]** | CSV `;`, latin-1, número pt-BR (`172.466`, `2.016.544.846,83`), colunas `Ativo;Data;Hora;Abertura;Máximo;Mínimo;Fechamento;Volume;Quantidade`, **ordem decrescente**. "Volume" = financeiro | 1 min cobre só cerca de 3 a 6 meses (50 mil a 100 mil candles com cerca de 560 candles por pregão). A série `WINFUT` sai **ajustada**. É manual (pela interface) |
| **MetaTrader 5 via corretora BR** (XP, Genial, Modal etc.) + pacote Python `MetaTrader5` | Grátis com conta (demo serve para dados em várias corretoras) | Varia por corretora: um usuário relata XP só até 2020 (demo e real); outro baixou M1 desde 2014 e ticks desde 2018; Clear teria parado as séries WIN@/WIN$ em 30/12/2019 **[snippets: fórum MQL5]** | M1 (`copy_rates_range`), ticks (`copy_ticks_range`) | DataFrame/NumPy; símbolos `WIN$N` (sem ajuste, com gaps na rolagem), `WIN$` (ajuste multiplicativo), `WIN$D` (ajuste por diferença, pode ficar negativo) **[snippet: LSQuant]** | **Somente Windows**: PyPI `MetaTrader5` 5.0.6231 (27/09/2026) publica só `win_amd64.whl` (verificado). Exige o terminal MT5 aberto e logado; o limite vem de "Máx. barras no gráfico". A qualidade depende do servidor da corretora. Termos de uso da corretora |
| **ProfitDLL** (via profitdll-wrapper) | Licença Nelogica, preço não público | **Tick histórico de no máximo 30 dias** (`profitdll-wrapper/README.md:310-314`) | Tick a tick (preço, quantidade, agressor, corretoras) e diário | O que o código gravar (SQLite, Parquet, Postgres) | Windows/Wine. Bom para montar arquivo próprio daqui para frente, não para backfill |
| **B3 dados públicos** | Grátis | O FTP `ftp.bmf.com.br` foi **desativado** em 2018-2019, com migração para UP2DATA **[snippet: avisos B3]**. Hoje existe o "Boletim Diário – Pesquisa por pregão", com arquivos de negócios e um "Negócio a Negócio" (glossário `DD-MM-AAAA_NEGOCIOSAVISTA`, hora em UTC-3) **[snippet]**. Reorganizado pelo CE 007/2025-VTEC (13/11/2025) em capítulos (Renda Variável, Derivativos…) **[snippet]**. Uma biblioteca de terceiros usa `arquivos.b3.com.br/apinegocios/tickercsv/<data>` (ZIP diário) **[snippet]** | Tick a tick do dia, por pregão | CSV/ZIP; layout no glossário "NegociosListados" | **Profundidade gratuita não confirmada** (site bloqueado nesta sessão; acredito que sejam poucas semanas). Sem série contínua: montar por contrato e rolar à mão. Verificar a política de consumo de market data da B3 |
| **B3 UP2DATA On Demand** | Pago (tabela na "Política Comercial UP2DATA", v2.4.5 de 2026; preços não extraídos) | Séries históricas, incluindo "dados intraday" **[snippet: notícia B3 de 2018]** | Varia | TXT, CSV, XML, JSON | Voltado a instituições; para pessoa física, consultar a B3 ou distribuidor |
| **Outros pagos** | Cedro Market Data Cloud / API Tick By Tick (proíbe redistribuição **[snippet]**); TradingView (dados B3 pagos; tick com 7 dias nos planos menores **[snippet]**) | — | — | — | brapi.dev tem WIN **só diário** **[snippet]**. Datasets do Kaggle e de fóruns têm licença duvidosa. Há gente pedindo no fórum MQL5 para comprar ticks de WIN$ de 2024 **[snippet]**, sinal de que é difícil de obter |

### 3.2 Notas técnicas para o harness (independentes da fonte)

- **Rolagem:** o WIN vence na quarta-feira mais próxima do dia 15 dos meses pares (especificação B3, conhecimento prévio, não reverificado nesta sessão). Guardar **dados brutos por contrato** mais uma **tabela de rolagem explícita**. Gerar a série contínua no lab, com ajuste documentado, em vez de confiar em `WINFUT`/`WIN$`.
- **Testar a ordem temporal** na carga: a exportação do Profit vem decrescente (é o bug do RepoRobos).
- **Horário:** o glossário B3 diz que a hora do negócio é UTC-3. O Profit exporta horário local (BRT). Há leilões e after-market (o CSV do Profit mostra candles às 18:15).
- **Preenchimento no backtest:** replicar a convenção do Profit OHLC (ordem a mercado gerada no candle N executa na abertura de N+1) e usar o modo tick a tick para stops e alvos, quando houver ticks.
- **Volume:** no export do Profit, "Volume" é financeiro (R$) e "Quantidade" é a quantidade negociada. Confirmar no layout oficial.

### 3.3 Recomendação

1. **Melhor custo-benefício para histórico longo e limpo:** comprar uma vez a **Base Histórica Nelogica** do WINFUT (1 min, e se der também tick de 2012 até hoje). Pedir arquivos **por vencimento** e o layout antes de fechar.
2. **Opção gratuita:** **MT5 numa corretora com histórico profundo** (testar `WIN$N` M1 em 2 ou 3 corretoras, numa máquina Windows), cruzando com o export do Profit nos meses recentes para validar.
3. **Daqui para frente:** coletar diariamente os ticks (ProfitDLL em modo market_data, com o roteamento removido, ou os arquivos B3 do dia) para ter tick a tick próprio para o modo "tick a tick" e para análise de slippage.
4. **Nunca publicar os dados** (B3, Nelogica e as corretoras restringem redistribuição).

---

## 4. Custos e impostos para o modelo do lab (com confiança)

| Fato | Valor | Fonte | Confiança |
|---|---|---|---|
| IR day trade (futuros, PF) | 20% sobre o **resultado líquido mensal** de day trade | Várias fontes 2026; MP 1.303/2025 caducou (Câmara, out/2025) **[snippets]** | **Alta** |
| IRRF day trade | 1% sobre o resultado positivo do day trade (por dia, retido pela instituição), dedutível do IR do mês | IN RFB 1.585/2015 e guias **[snippets]** | **Alta** |
| DARF | Código **6015**, vencimento no último dia útil do mês seguinte; abaixo de R$ 10 acumula | Fontes de 2026 **[snippets]**; regra do R$ 10 é conhecimento prévio | **Alta** (6015 e prazo); **média-alta** (R$ 10) |
| Compensação | Prejuízo de day trade **só** compensa ganho de day trade (mesmo mês ou seguintes, sem prazo) | IN 1.585/2015 art. 65 (texto via snippet) e Perguntas e Respostas RFB via Portal Tributário **[snippet]** | **Alta** (só day trade); **média** (carregamento) |
| Prejuízo comum contra lucro de day trade | Fontes divergem | **[snippets]** | **Baixa**. Manter separado e perguntar ao contador |
| Isenção de R$ 20 mil | Não se aplica a futuros nem a day trade | **[snippets]** | **Alta** |
| IRPF mínimo (Lei 15.270/2025) | A partir de 2026, renda anual acima de R$ 600 mil; ganhos em bolsa parecem entrar na base, com o IR já pago dedutível | Planalto, Mayer Brown, CRC-MG **[snippets]** | **Média**. Impacto prático pequeno no day trade (20% fica acima do teto de 10%) |
| Emolumentos + registro B3, WIN day trade | Cerca de **R$ 0,25 por contrato por ponta** (cerca de R$ 0,50 a 0,51 ida e volta) na faixa inicial de PF. Redução de day trade de 35% a 75% conforme o volume diário; PIS/COFINS de 9,25% incluídos | Página B3 "Tarifas de Ibovespa – futuros" e exemplo B3 Educação **[snippets]**; calculadoras de terceiros (R$ 0,09 emolumentos + R$ 0,16 registro) **[snippet]** | **Média**. Parametrizar por data e conferir na **nota de corretagem** |
| Taxa de liquidação WIN | A página B3 lista R$ 0,30 **[snippet]**; não ficou claro se incide em day trade | **[snippet]** | **Baixa** |
| Margem mínima de day trade WIN | **R$ 155 por contrato** desde 02/02/2026 (OC 059/2025); antes era R$ 10 | Página B3 "Margem mínima requerida…" e InfoMoney **[snippets]** | **Média-alta** |
| Corretagem | Muitas corretoras cobram zero em mini; outras cobram por ordem (mais ISS) | Variável | Ler da nota real do trader |

**Implicação para o lab:**
- O motor de custos precisa ser **paramétrico por data**: tabela B3 versionada, faixa de volume diário e corretagem da corretora do trader.
- Precisa ser calibrado pelas **notas de corretagem reais**. O módulo 4 (análise do histórico real) é o que fecha esse ciclo.
- O motor fiscal precisa:
  - apurar por mês;
  - manter duas "caixas" (day trade e comum);
  - carregar prejuízo;
  - abater o IRRF de 1%;
  - aplicar o DARF mínimo de R$ 10;
  - gerar um relatório para o contador, **não** uma declaração automática.

---

## 5. Fontes

**Repositórios (lidos localmente; citações arquivo:linha no texto):**
- https://github.com/morettto/nelogica-skills (HEAD 92aa3f1, 12/11/2026)
- https://github.com/marcos-963/nota-do-trader (HEAD d8dc739, 16/11/2026)
- https://github.com/diogojrdev/profitdll-wrapper (HEAD ed743bd, 03/09/2026)
- https://github.com/wesleyzilva/RepoRobos (main c2fdc3e, 23/02/2026; branches `abril_teoria` f728b71, `marco_Tradeoperador` f9d674d)

**Lido diretamente:**
- PyPI JSON: https://pypi.org/pypi/MetaTrader5/json (5.0.6231, só `win_amd64`) e https://pypi.org/pypi/profitdll-wrapper/json

**Só por snippet de busca (sites bloqueados nesta sessão):**
- Câmara: [MP sobre tributação de investimentos é retirada de pauta e perde a validade](https://www.camara.leg.br/noticias/1209479-MP-SOBRE-TRIBUTACAO-DE-INVESTIMENTOS-E-RETIRADA-DE-PAUTA-E-PERDE-A-VALIDADE); [Contábeis](https://www.contabeis.com.br/noticias/73398/mp-perde-validade-e-altera-regras-de-tributacao-financeira/); [Exame](https://exame.com/future-of-money/mp-1-303-com-rejeicao-na-camara-tributacao-de-criptos-nao-vai-subir-em-2026-veja-regras-atuais/)
- IR day trade 2026: [Renova Invest](https://renovainvest.com.br/blog/day-trade-o-que-e-e-como-funciona/), [Awake Trader](https://www.awaketrader.com/pt/educacao/impostos-mini-indice-mini-dolar-b3-2026), [XP – day trade no IR](https://conteudos.xpi.com.br/guia-de-investimentos/relatorios/day-trade-no-imposto-de-renda/), [Portal Tributário](https://www.portaltributario.com.br/irpf/e-permitida-a-compensacao-de-perdas-com-ganhos-em.htm), [InfoMoney](https://www.infomoney.com.br/?p=2811844), [IN RFB 1.585/2015 – LegisWeb](https://www.legisweb.com.br/legislacao/?id=302887)
- Lei 15.270/2025: [Planalto](https://planalto.gov.br/ccivil_03/_ato2023-2026/2025/lei/l15270.htm), [Mayer Brown](https://www.mayerbrown.com/pt/insights/publications/2025/12/enactment-of-law-no-15270-2025-which-establishes-dividend-taxation-expands-the-exemption-threshold-and-introduces-a-minimum-tax-on-high-incomes), [CRC-MG](https://crcmg.org.br/wp-content/uploads/2025/12/Cafe-com-o-Contabilista-Lei-n.-15.270-e-a-tributacao-de-dividendos-e-de-altas-rendas-16dez2025.pdf)
- Tarifas e margem B3: [Tarifas de Ibovespa – futuros](https://www.b3.com.br/pt_br/produtos-e-servicos/tarifas/listados-a-vista-e-derivativos/renda-variavel/tarifas-de-ibovespa-e-indice-brasil-50/futuros-e-estruturadas/), [B3 Educação – Day Trade](https://edu.b3.com.br/day-trade), [Margem mínima requerida (B3)](https://b3.com.br/pt_br/solucoes/plataformas/puma-trading-system/para-participantes-e-traders/regras-e-parametros-de-negociacao/margem-minima-requerida-e-guia-educacional-para-minicontratos/), [InfoMoney – margens mínimas](https://www.infomoney.com.br/mercados/b3-revisa-margens-minimas-redefine-capital-exigido-no-day-trade/), [Autoprofit – calculadora](https://autoprofit.trade/calculadora-custos-b3)
- Dados Nelogica: [Disponibilidade de Dados Históricos para exportação em .CSV](https://ajuda.nelogica.com.br/hc/pt-br/articles/11169188636443-Disponibilidade-de-Dados-Hist%C3%B3ricos-para-exporta%C3%A7%C3%A3o-em-CSV), [Introdução à Base Histórica de Dados](https://ajuda.nelogica.com.br/hc/pt-br/articles/11169074066715-Introdu%C3%A7%C3%A3o-ao-produto-Base-Hist%C3%B3rica-de-Dados), [Como exportar dados para o Excel](https://ajuda.nelogica.com.br/hc/pt-br/articles/360044287672-Como-exportar-dados-para-o-Excel), [Blog Nelogica – Base Histórica tick a tick em Python](https://blog.nelogica.com.br/base-historica-tick-tick-python/), [Customer Dev – Profit DLL](https://customer.dev.br/blog/profit-dll/)
- MT5: [Fórum MQL5 – Histórico M1 WIN@N](https://www.mql5.com/pt/forum/337329), [Fórum MQL5 – séries contínuas](https://www.mql5.com/pt/forum/23768/page8#comment_14437419), [LSQuant – diferenças das séries](https://lsquant.com.br/portal/forums/topic/diferencas-sobre-as-series-historicas-no-metatrader/), [Fórum MQL5 – ticks WIN$ 2024](https://www.mql5.com/en/forum/503846)
- B3 dados públicos e UP2DATA: [Pesquisa por pregão](https://www.b3.com.br/pt_br/market-data-e-indices/servicos-de-dados/market-data/historico/boletins-diarios/pesquisa-por-pregao/), [Glossário Negócios Listados](https://b3.com.br/data/files/14/42/28/31/FEC4A8103234E0A8AC094EA8/Glossario_NegociosListados_PT.pdf), [CE 007/2025-VTEC](https://www.b3.com.br/data/files/28/C7/3A/11/33F7A9105B12E5A9AC094EA8/CE%20007-2025-VTEC%20MELHORIAS%20NO%20ACESSO%20AOS%20DADOS%20NO%20SITE%20B3_PT.pdf), [UP2DATA On Demand](https://www.b3.com.br/pt_br/noticias/up2data-on-demand-8AA8D0CC963AC85801963E19F1E219E6.htm), [Política Comercial UP2DATA 2.4.5](https://www.b3.com.br/data/files/44/20/90/B2/E7D5F910CEC024F9AC094EA8/UP2DATA_Politica_Comercial_2.4.5.pdf), [b3-data (tickercsv)](https://github.com/WesleyBatista/b3-data), [Cedro – API Market Data](https://cedrotech.com/blog/api-market-data/), [brapi – futuros](https://brapi.dev/docs/futuros/historico)
- Nelogica e termos: [Termos Comdinheiro (Nelogica)](https://comdinheiro.com.br/Download/20241112_TERMOS%20DE%20USO%20-%20COMDINHEIRO%20-%20VF.pdf)
