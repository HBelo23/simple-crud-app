# Avaliação de repositórios: motores de backtest e validação (lab WIN)

Data da avaliação: 07/12/2026. Escopo: grupo "motores de backtest e validação" do laboratório de day trade em WIN
(mini-índice, B3), em que o Claude nunca decide operações. O Claude só (1) traduz a regra escrita do trader em código
(NTSL ou Python), (2) roda um harness de validação que mata estratégias ruins, (3) aplica limites de risco rígidos e
(4) analisa o histórico real de operações do trader.

Método: `git clone --depth 1` de cada repositório em
`/tmp/claude-0/s/907448463739/scratchpad/repos/<nome>` (o alfa-aberta foi aprofundado com `git fetch --unshallow`).
Li o código-fonte, rodei grep e git log e inspecionei os CSVs com leitura simples. Não executei nem instalei nada dos
repositórios e não rodei os testes. Estrelas e forks não aparecem nesta sessão, porque o acesso à API do GitHub foi
bloqueado (403).

Referências de WIN usadas na crítica: tick = 5 pontos = R$ 1,00 por minicontrato; 1 ponto = R$ 0,20; pregão de
~09:00 a 18:25 (horário de Brasília); vencimento nos meses pares, na quarta-feira mais próxima do dia 15.

---

## Resumo dos vereditos

| Repositório | Licença | Veredito | Por quê, em uma linha |
|---|---|---|---|
| thiagopatzdorf/alfa-aberta | HEAD: AGPL-3.0-only ou comercial; commit 5e4610c (20/11/2026): MIT | **ADAPTAR IDEIAS** (código só do snapshot MIT, se necessário) | Gerador genético com "atestado" que tem vazamentos: walk-forward contaminado e p-valor sem correção da seleção. Não lida com sessão, custo é em %, e o projeto funciona como funil de venda |
| dessgrouptech/dess-trader | **Nenhuma** (todos os direitos reservados) | **ADAPTAR IDEIAS** (o melhor desenho específico para WIN) | Semântica de execução correta e conservadora para WIN, testes anti-look-ahead exemplares e custos em R$/tick. Sem licença, sem dados reais, com 1 bug de parsing |
| AlexPMendonca/lara-ml-trading | **Nenhuma** | **EVITAR** (só aproveitar o checklist de auditoria de ML) | Robô MT5 com XGBoost que não generaliza (o próprio autor admite). Tem descompasso de features entre treino e produção, holdout de 3 dias, nenhum custo e pickle versionado |
| turkomaluco/prumo | **Nenhuma** (`"private": true`) | **ADAPTAR IDEIAS** (o harness estatístico mais sofisticado) | Teste de permutação aninhado, DSR, PBO e portões fail-closed são ótimas ideias. Mas há bugs sérios: CPCV sem retreino, PBO com a matriz transposta, sobreposição de janelas e dados fora da grade de tick |

---

## 1. thiagopatzdorf/alfa-aberta

### Identificação
- Histórico público completo (após `--unshallow`), só 2 commits:
  - `5e4610c` 2026-11-20 21:08 UTC, "feat: primeiro commit" (LICENSE = MIT; `package.json` `"license": "MIT"`).
  - `1089bbf` 2026-12-01 16:54 UTC, "feat(licenca): AGPL-3.0 ou licença comercial a partir de 01/12/2026, com preços
    de referência e suporte" (LICENSE = AGPL v3; `package.json` `"license": "AGPL-3.0-only"`; acrescenta `LICENCA.md` e
    `LICENSE-MIT-ATE-2026-12-01`). O mesmo commit acrescenta ~1.000 linhas de código novo: núcleo Rust/WASM,
    `montecarlo.js`, `gpu.js` e `plataformas/`, além de mexer em `robustez.js`, `gerador.js`, `indicadores.js` e
    `exportar.js`.
- Autor dos commits: "James.V1" `<noreply@factory.mybagcenter.com>`, com co-autoria de `james@genesisinnovation.io`.
  A mensagem traz "Espelho-de: espelhos-agpl@…", o que indica um espelho gerado por automação a partir de um monorepo
  privado da Genesis Innovation.
- Sinais de funil comercial: produto hospedado (`alfa.genesisinnovation.io`), login, limites por plano
  (`src/limites.js`), licença comercial com tabela de preços (R$ 150/mês, R$ 750 uma vez, white-label R$ 290/mês,
  suporte via WhatsApp a R$ 100/mês) e vídeo promocional (`bin/gravar_video.cjs`). O projeto é novíssimo (17 dias de
  vida, 2 commits).
- Alerta de proveniência: o README diz que "o trabalho de engenharia reversa que existe em `apps/sqx-clone` não é
  fonte deste app". Existe, no mesmo monorepo, um clone por engenharia reversa de um gerador comercial (o nome sugere
  o StrategyQuant X). A empresa declara "sala limpa", mas não há como verificar.

### Licença: o que um terceiro pode fazer hoje (não é parecer jurídico)
Arquivos lidos: `LICENSE` (texto AGPL v3 reformatado), `LICENCA.md` e `LICENSE-MIT-ATE-2026-12-01` (MIT,
"Copyright (c) 2026 Genesis Innovation").

**Código tirado de um commit anterior a 01/12/2026.** No espelho público só existe um: `5e4610c`.
- Vale a **MIT**: dá para usar, copiar, modificar, fundir, publicar, distribuir, sublicenciar e vender, para qualquer
  fim (inclusive código fechado, SaaS e uso comercial). A única condição é manter o aviso de copyright e o texto da
  permissão em todas as cópias ou partes substanciais. Não há garantia.
- O próprio `LICENCA.md` do HEAD confirma: "MIT, para sempre: quem já tem uma cópia continua com os direitos da MIT"
  e "Uma licença não volta atrás sobre o que já foi entregue". Isso é coerente com a MIT, que não tem cláusula de
  revogação.
- Na prática, use `git checkout 5e4610c` (um clone `--depth 1` não tem esse commit) e preserve o LICENSE MIT original
  junto com uma nota de proveniência (hash e data).
- O snapshot MIT já contém o motor completo (`backtest.js`, `estrategia.js`, `gerador.js`, `robustez.js` com os 7
  testes, o Monte Carlo em ponto flutuante, os exportadores Python/Pine/MQL5/NTSL e os testes).

**Código tirado do HEAD (`1089bbf`, 01/12/2026).** Vale a **AGPL-3.0-only** ou uma licença comercial negociada à
parte.
- Pela AGPL, é permitido rodar, estudar, modificar e distribuir, inclusive vendendo. Porém qualquer obra derivada
  distribuída precisa ser licenciada inteira como AGPL-3.0, com o código-fonte correspondente.
- Pela §13, quem **modifica** o programa e deixa **usuários interagirem com ele pela rede** precisa oferecer a eles
  o código-fonte da versão modificada.
- Uso privado e interno (sem distribuir e sem terceiros acessando pela rede) praticamente não gera obrigação de
  publicar código.
- Embutir código AGPL no lab tornaria o lab inteiro sujeito à AGPL no momento em que ele fosse distribuído ou servido
  a terceiros.
- O código que só existe no HEAD (núcleo Rust/WASM, `montecarlo.js` em ponto fixo, `gpu.js`, `plataformas/` com o
  NTSL de teste da PETR4 e as mudanças em `robustez.js`, `gerador.js` etc.) **nunca foi publicado sob MIT**: está
  disponível apenas sob AGPL ou licença comercial.

**Pontos de atenção**
- O `LICENCA.md` diz que a MIT cobre "tudo o que o espelho público publicou até o commit `21da421a` do monorepo
  (01/12/2026)". Esse hash não existe no espelho público, então não dá para verificar. O único snapshot MIT
  verificável é o `5e4610c`.
- O nome do arquivo "MIT-ATE-2026-12-01" poderia sugerir que 01/12 também é MIT. Mas o commit de 01/12 trouxe o
  código novo **junto** com a AGPL, então ele deve ser tratado como AGPL.
- Arquivos que não mudaram entre os dois commits têm bytes idênticos e podem ser obtidos sob MIT pelo commit antigo.
  Se forem tirados do HEAD, chegam sob AGPL; por isso, documente a origem.
- O cabeçalho do código exportado mudou de "licença MIT" para "licença AGPL-3.0" (`public/motor/exportar.js:41`). O
  exportador Python embute uma reimplementação do motor. A saída que contém trechos do programa pode ser considerada
  obra coberta (AGPL §2: "output … covered only if … constitutes a covered work").
- Contribuições externas exigem cessão de direitos para AGPL e licença comercial (`LICENCA.md`, seção
  "Contribuições"), o que só importa se alguém for contribuir de volta.
- **Conteúdo de terceiros redistribuído:**
  - `public/dados/*.csv`: dados da B3 (COTAHIST: PETR4, VALE3, ITUB4, BBAS3, WEGE3, BOVA11, diários) e do Binance
    Vision (BTC, ETH, SOL). Não são cobertos pela MIT nem pela AGPL e seguem os termos de cada fonte.
  - SVGs do "G" do Google e do Invertocat do GitHub (`public/ui/conta.js:8-9`) são marcas registradas, e a licença
    do código não cede direito de marca.

### O que realmente faz versus o que o README promete
- É um gerador de estratégias por programação genética em ilhas (`public/motor/gerador.js`): indicadores clássicos
  (SMA, EMA, Bollinger, máxima/mínima de N barras, RSI, estocástico, CCI, ROC, MACD) combinados em até 3 condições
  ligadas por E, com saídas por stop/alvo em ATR, por tempo ou por inversão. A venda é o espelho da compra.
- O "atestado de robustez" (`public/motor/robustez.js`) tem 7 testes: fora da amostra, walk-forward reotimizado,
  Monte Carlo das operações, Monte Carlo de custos piores e sinais perdidos, parâmetros vizinhos (±20%), contra
  entradas aleatórias e outros mercados. A nota vai de A a E.
- Não envia ordens. O README diz "O app não executa ordens em corretora", e não há código de corretora em `src/`.
  O NTSL exportado é uma estratégia de execução do Profit: se o usuário ligar a automação no Profit, ela opera.
- Dados: não há intraday grátis da B3; o usuário envia o próprio CSV (`README`, seção "Dados").

### Correção do backtest (`public/motor/backtest.js`)
- **Look-ahead na entrada: OK.** Sinal no fechamento da barra i, entrada na abertura de i+1 com slippage contra
  (`backtest.js:2`, `:40-46`, `:48-54`). Há teste para isso: `test/backtest.test.mjs:24`.
- **Indicadores causais**: OK. `maiorAnterior` e `menorAnterior` excluem a barra atual
  (`indicadores.js:56-75`). Os percentis usados para sortear constantes olham só a parte de evolução
  (`gerador.js`, função `percentis`). Há o teste `dados_fora_da_amostra_nunca_influenciam_a_evolucao`
  (`test/gerador.test.mjs:18`).
- **Preenchimentos**:
  - O stop é checado antes do alvo; se os dois cabem na mesma barra, conta o stop.
  - Um gap além do stop ou do alvo executa na abertura (`backtest.js:58-61`).
  - O alvo é preenchido com um simples toque, sem exigir que o preço passe do alvo. Isso é otimista para ordens limite.
- **Custos**: em % por lado (`CUSTOS_PADRAO = {custo_pct: 0.05, slippage_pct: 0.02}`, `backtest.js:16`), com
  notional fixo de 1x e resultado em % do capital. Não há modelo por contrato (R$ por contrato e ticks).
  - Com o WIN a ~130.000 pontos, o padrão dá ~91 pontos de custo por lado, muito acima da realidade (taxas de
    ~R$ 0,25-1,00 por contrato e 1-2 ticks de slippage).
  - Dá para converter manualmente, mas a granularidade em tick se perde.
- **Sessão**: **inexistente.** Não há zeragem no fim do dia, janela de horário nem tratamento de rolagem. A posição
  atravessa a noite, e a única saída forçada é na última barra da série (`backtest.js:64`). Para day trade em WIN isso
  é desqualificante como motor.
- **Leitor de CSV** (`dados.js:30-50`):
  - Datas sem fuso são lidas como UTC (`:25`).
  - Não aceita decimal com vírgula nem colunas separadas de Data e Hora: a exportação padrão do Profit falha ou
    precisa de conversão.
  - Não remove timestamps duplicados.

### Validação: problemas graves no "atestado"
1. **O walk-forward não é cego em relação à evolução.** A evolução escolhe a estrutura da regra nos primeiros 70%
   (`gerador.js:18`, `fracao_is: 0.7`).
   - O WF usa 5 janelas com 70/30 sobre a série **inteira** (`robustez.js:43-70`), e as janelas de teste ficam em
     ~[0,32n-0,45n], [0,45-0,59], [0,59-0,73], [0,73-0,86] e [0,86-1,0].
   - Três das cinco janelas "cegas" estão quase inteiras dentro do trecho usado para escolher a estrutura.
   - A regra de aprovação (≥ 60% das janelas lucrativas) pode ser cumprida só com janelas contaminadas.
   - A reotimização só perturba parâmetros; o candidato `v === 0` é a própria estratégia evoluída.
2. **"Contra o acaso" ignora a seleção.**
   - O lucro comparado é o da série inteira (`robustez.js:135`, `original.lucro_pct` vem de `completo`, `:158`).
   - Esse lucro inclui o trecho em que a estratégia foi escolhida como a melhor de ~3.720 avaliações (evolução
     padrão).
   - As entradas aleatórias também se espalham pela série inteira (`:132-133`).
   - Resultado: o p < 0,05 vale para uma estratégia pré-especificada, não para a melhor de milhares. Falta correção
     por múltiplos testes (SPA, Reality Check, DSR).
3. **O Monte Carlo das operações** (`:76-83`, `:163`) reamostra as operações da série inteira, incluindo as do
   trecho de evolução. Um "p5 > 0" fica inflado pela própria seleção.
4. **Seleção humana sobre o OOS.** `fecharBanco` (`gerador.js:205-224`) mostra as métricas fora da amostra das 20
   melhores estratégias do banco. Quem escolhe "a melhor fora da amostra" transforma o OOS em dado de seleção.
5. O teste de **outros mercados** usa diários de ações e cripto, irrelevante para WIN intraday.
6. Pontos positivos de desenho:
   - Cada teste devolve a regra de aprovação junto do número (`regra`).
   - O RNG tem semente fixa (mulberry32, `acaso.js`), então os resultados são reprodutíveis.
   - Há paridade bit a bit testada entre JS, WASM e o Python exportado (`test/exportar.test.mjs:98`,
     `test/nucleo.test.mjs`).
   - O teste "entrada aleatória com as mesmas saídas e o mesmo número de sinais" é uma boa ideia, desde que rode
     **só no OOS** e com o processo de seleção incluído no nulo.

### NTSL
O exportador NTSL (`exportar.js:972-1145`) **nunca foi compilado num Profit**; o próprio aviso diz isso
(`:1139-1144`, `plataformas/README.md`). Há divergências conhecidas em relação ao motor:
- stop e alvo só valem a partir da barra seguinte;
- a saída por tempo acontece na abertura seguinte;
- stop e alvo são calculados a partir do preço executado.

O `teste-profit-petr4.ntsl` (só no HEAD, portanto AGPL) é um teste em PETR4 diário, não em WIN.

### Testes
São ~58 testes `node:test` (`test/*.mjs`) cobrindo entrada na abertura seguinte, stop antes do alvo, gap, custos,
paridade JS/WASM/Python e determinismo. Não os executei.

### Veredito: ADAPTAR IDEIAS
O motor não serve para WIN intraday (falta sessão, os custos são em %, o OOS é contaminado e não há correção por
múltiplos testes), e o gerador genético é justamente o que o lab deve evitar, porque minera dados. Ideias que valem a
pena: a regra escrita no resultado de cada teste, a semente fixa, a paridade entre implementações e o nulo de
"entradas aleatórias com as mesmas saídas", rodado só no OOS. Se for copiar código, copie apenas do `5e4610c`, sob
MIT e com o aviso.

---

## 2. dessgrouptech/dess-trader

### Identificação
- 1 commit: `43e416c` 2026-12-04 13:21 -03:00, autor "Lucas-marques98" (gmail pessoal). Projeto novíssimo.
- **Sem arquivo LICENSE e sem campo de licença**: o código é "todos os direitos reservados", e reaproveitá-lo exige
  permissão do autor.
- Tem `CLAUDE.md` (o projeto foi escrito com ajuda do Claude), com regras de engenharia e pesquisa explícitas: "OOS
  usado UMA vez por hipótese", "nunca apresentar resultados de dados sintéticos", "taxa de acerto sempre com IC de
  Wilson".
- O status é honesto: "CANDIDATA NÃO VALIDADA", NTSL não compilado, sem backtest com dados reais
  (`README.md`, `docs/G_PARECER_HOMOLOGACAO.md`: "NÃO HOMOLOGADA", conta real "Vetado").
- Não parece funil de venda. Fala de uma "meta de 70% de acerto" de um cliente ou dono e de versões antigas ("DESS
  Scalp Flow") não fornecidas.

### O que faz
- `ntsl/DESS_Scalp_Trend_v1_0_SIM.ntsl`: estratégia de scalp por pullback na EMA 9, a favor da tendência, com
  filtros de VWAP diária, EMA 9/21, eficiência direcional, inclinação e volatilidade ATR/choque.
  - Entrada por stop-limit no rompimento da barra de sinal; stop de 150 e alvo de 100 pontos fixos (OCO).
  - Limites diários: até 6 operações, 2 perdas seguidas e 300 pontos de perda.
  - Entradas das 09:15 às 16:30 e zeragem às 16:45.
- `backtest/dess_bt/`: espelho em Python (só biblioteca padrão), com:
  - motor de execução (`engine.py`);
  - métricas com IC (`metrics.py`);
  - validação: divisão cronológica, walk-forward, sensibilidade, ablação e estresse (`validation.py`);
  - CLI `backtest | validar | paridade | auditar` (`cli.py`).

### Correção do backtest (`backtest/dess_bt/engine.py`): o melhor do grupo para WIN
- **Causalidade**: indicadores e sinal no fechamento da barra i usando só barras ≤ i (`strategy.py:8-10`,
  `:104-149`). A ordem vale **só para a barra i+1** e depois expira (`engine.py:207-224`).
- **Preenchimento da stop-limit** (`engine.py:265-280`):
  - abertura além do gatilho e dentro do limite: preenche na abertura + slippage, limitado ao preço limite;
  - abertura além do limite: só preenche se o preço voltar ao limite;
  - toque no gatilho: preenche no gatilho + slippage.
- **Saídas** (`engine.py:170-188`):
  - gap além do stop executa na abertura − slippage;
  - stop executa no preço do stop − slippage;
  - o **alvo exige negociação além dele** (alvo + 1 tick), e não um simples toque;
  - stop e alvo na mesma barra contam como stop.
- **Modo pessimista** (`:283-299`): a OCO já vale na barra da entrada; se a mínima atinge o stop, conta stop; o alvo
  na barra de entrada só conta se o fechamento passar dele.
- **Modo paridade_ntsl**: as saídas só começam na barra seguinte, como no backtest do Profit, para comparar operação
  a operação.
- **Sessão** (`:190-194`, `:235-242`): zera no fechamento da barra com hora ≥ `hora_zerar` (a execução fica para a
  abertura seguinte) ou na última barra do dia. Há um `assert` que impede carregar posição para o dia seguinte.
  - O "último do dia" é descoberto espiando a barra seguinte (`nxt`); é benigno, porque a saída é no fechamento.
  - O horário usa a hora de **abertura** da barra (`data.py:40-42`). Em barras de 2 minutos, "16:30" fecha às
    16:32, uma pequena defasagem.
- **Custos em unidades de WIN** (`engine.py:35-40`): R$ 0,20 por ponto, R$ 1,00 por contrato ida e volta
  (configurável, marcado "CONFIRMAR com a corretora") e 1 tick de slippage por lado em ordens stop/mercado; o alvo
  limite não tem slippage. A conta do ponto de equilíbrio em `docs/B_PESQUISA.md` §1 está correta: acerto de
  equilíbrio de 64,7% com stop 150 e alvo 100.
- **Risco diário** (`RiskState`, `engine.py:103-132`): máximo de operações, perdas consecutivas, perda diária em
  pontos e pausa após perda, zerados a cada dia.
- **Rolagem**: série contínua WIN$. Como opera só intradiário, o efeito se limita ao ATR e às EMAs no dia da rolagem,
  e isso está reconhecido em `dados/LEIA-ME.md`. As EMAs e o ATR atravessam a noite; só a VWAP zera por dia.
- **Renko** a partir de candles (`data.py:183-208`) é aproximado e otimista, e está marcado como tal.

### Bugs e limitações encontrados
- **`parse_number` (`data.py:62-69`)**: "130.150" sem vírgula vira `float("130.150") = 130.15`. O próprio exemplo de
  `dados/LEIA-ME.md` usa preços "130.150" e "130.250". Em `auditar` (`cli.py:160`, `:166`), sem a coluna
  `resultado_brl` o resultado sai ~1000x errado.
  - No loader de candles, o padrão do Profit "130.125,0" funciona, mas um preço com separador de milhar sem
    decimais seria lido errado em silêncio (passa na checagem OHLC).
- **Sem nulo por entradas aleatórias ou permutação.** Há só o teste de passeio aleatório (sobre o motor, não sobre a
  estratégia em dados reais) e a conta do equilíbrio.
- **Sem correção por múltiplos testes.** A grade do WF tem 27 combinações (`validation.py`, `GRADE_PADRAO`), mais 21
  variações de sensibilidade e 6 ablações. A mitigação é procedimental: OOS usado uma vez, registro em
  `F_PERFORMANCE.md` e hipótese pré-registrada em `B_PESQUISA.md`.
- A sensibilidade e o estresse não têm regra de aprovação automática, só tabela.
- **Não há dados nem resultados reais**, e o NTSL nunca foi compilado. A premissa "variáveis `var` persistem entre
  barras" ainda é teste pendente (P0 em `docs/E_TESTES.md:54-60`).

### Validação e estatística
- Divisão cronológica por **dias**, 60/40 (`validation.py:44`).
- Walk-forward por dias (60 de treino, 20 de teste), com o treino servindo de aquecimento e só contando operações
  **com entrada nos dias de teste** (`validation.py:65-94`).
- Objetivo de seleção conservador: média − 1 erro padrão, com mínimo de 30 operações.
- `metrics.py`:
  - IC de Wilson para o acerto (`:17-24`);
  - **bootstrap por dias inteiros** para a expectativa, preservando a correlação dentro do dia (`:45-63`);
  - acerto de equilíbrio, concentração no melhor dia, lucro sem o melhor dia, MFE/MAE;
  - quebras por regime, hora, mês e motivo de saída.

### Testes (29, não executados)
`backtest/tests/test_engine.py` tem testes muito reaproveitáveis como ideia:
- `test_signal_engine_is_causal` (`:107`): o prefixo dos sinais não muda quando se acrescenta o futuro.
- `test_no_edge_on_driftless_random_walk` (`:118`): num passeio aleatório sem deriva, a estatística t da
  expectativa bruta deve ficar abaixo de 2,5; acima disso, há suspeita de look-ahead ou de preenchimento favorável.
- `test_engine_no_lookahead_across_days` (`:136`).
- Testes de preenchimento: stop-limit, alvo que exige negociação além dele, gap, barra de entrada, horário, limites
  diários.

`test_ntsl_static.py` verifica o NTSL estaticamente: proíbe `[n]` e laços, exige identificadores declarados e
compara as constantes do NTSL com as do Python.

### Segurança
- O Python não envia ordens.
- O NTSL é uma estratégia de execução (`BuyStop` e `SellShortStop` em `:291-292`, `ClosePosition`, OCO). Num Profit
  com automação ligada em conta real, ele **operaria**: a proteção é só o comentário "Não ativar em conta real" e o
  parecer. Não existe trava em código, e o NTSL não tem como distinguir simulador de conta real de forma confiável.

### Veredito: ADAPTAR IDEIAS
É o desenho mais correto para WIN do grupo, mas não tem licença; para reaproveitar código, peça uma licença (MIT ou
Apache) ao autor. Reimplementar a **especificação** da execução e os **testes anti-look-ahead** é altamente
recomendado. Corrija o `parse_number` se reaproveitar o parser.

---

## 3. AlexPMendonca/lara-ml-trading

### Identificação
- 1 commit visível: `ba3f319` 2026-10-14 -03:00, "Atualiza contrato para WINZ26 e adiciona script de ordem de
  teste".
- **Sem LICENSE** (todos os direitos reservados). Projeto pessoal e de portfólio, com README em PT e EN.
- Não é funil de venda. O resultado principal é **negativo e assumido**: AUC de treino 0,99 contra 0,53 no teste
  (`modelo_..._SIMPLIFICADO_V1.meta.json`: `train roc_auc 0.9936`, `test roc_auc 0.527`, `rows_test 42`).

### O que faz
- Bot ao vivo via MetaTrader 5 (`lara/motor_lara.py`, 1.602 linhas). A cada 15 s calcula EMA 20/100, ATR(14) e
  volatilidade normalizada em M1 e aplica XGBoost para estimar a probabilidade de atingir o alvo antes do stop, com
  stop e alvo de 150 pontos.
- Limiares de 0,70 para compra e 0,60 para venda, mais filtros de cooldown e de bloqueio dos 30 primeiros minutos.
- Supervisor diário, troca automática de contrato, logs CSV e simulação "shadow" a partir dos logs
  (`simular_shadow.py`).
- Auditorias de ML em `research/auditorias/`.

### Correção do backtest e do ML
- **Shadow sim** (`simular_shadow.py:181-238`): entrada na **abertura da barra M1 seguinte** ao horário do sinal
  (`_find_bar_index`, `:155-164`, `searchsorted(side="left")`), sem look-ahead. Stop e alvo na mesma barra contam
  como stop, e há zeragem no fim do dia.
  - **Sem custos nem slippage** (também admitido no README, "Próximos passos" 3).
  - A hora do log precisa ser alinhada com o relógio do MT5 por heurística (`:119-153`, o "+3h"), uma fonte de erro.
- **Descompasso entre treino e produção nas features** (achado próprio desta revisão):
  - No dataset de treino, `pc` e `pv` são probabilidades contínuas vindas da versão anterior do modelo
    (`dataset_lara4_...csv`: 0,239, 0,761, 0,583…).
  - Em produção, `_features_from_ind` (`motor_lara.py:355-387`) passa `pc` e `pv` como **constantes heurísticas**
    (0,60, 0,40 ou 0,50).
  - Ou seja, 2 das 5 features (`features_esperadas`) têm distribuição diferente entre treino e uso.
- **Holdout**: só os 3 últimos pregões, com 42 linhas (`treinar_modelo.py:90-96`). A métrica `auc_kfold_mean` do
  meta.json é a mesma AUC do teste, com rótulo enganoso.
- **Portão de qualidade inócuo**: `qualidade_minima_auc: 0.52` (`config_lara.json`) deixa passar um modelo com AUC
  de 0,527, praticamente cara ou coroa.
- **Otimização de filtros**: 3.969 combinações escolhidas e avaliadas nos **mesmos 10 pregões**, sem custos
  (`research/backtest/otimizacao_combinacoes.py`). O README chama isso, corretamente, de alerta de data snooping.
- **Indicadores ao vivo**: `copy_rates_from_pos(..., 0, 300)` (`motor_lara.py:182`) inclui a barra M1 **em
  formação**. Isso não é look-ahead ao vivo, mas é uma diferença de semântica em relação a backtests com barras
  fechadas.

### Rolagem e sessão
- `lara/atualizar_contrato_win.py`: vencimento na quarta-feira mais próxima do dia 15 dos meses pares
  (`:51-74`), correto pela regra da B3.
  - Não trata feriados.
  - O comentário diz "3 dias úteis", mas a constante vale 2 (`:32`).
- Zeragem de fim do dia por relógio local, das 17:58 às 18:00 (`motor_lara.py:~170`).

### Segurança
- Ordem real só com `simulacao: false` **e** `permitir_execucao_real: true` (`motor_lara.py:74-80`).
  - Os padrões são seguros (`config_lara.json`: `simulacao: true`, `permitir_execucao_real: false`).
  - Em simulação, o bloqueio `shadow_lock` impede o envio (`:830-831`).
  - Faz `order_check` antes do `order_send`.
- `lara/teste_ordem.py` **envia uma ordem a mercado de verdade** ao MT5 conectado, mas aborta se a conta não for
  DEMO (`:49-51`). Ele contorna `_real_trading_enabled` e depende só da checagem de `trade_mode`.
- **Pickle versionado**: `modelo_..._V1.pkl`. As auditorias fazem `pickle.load`
  (`research/auditorias/auditar_memorizacao.py:159`, `calibrar_threshold.py:127`). Carregar um pickle de terceiros
  é execução arbitrária de código: **não carregue**.

### O que vale como ideia
O checklist de auditoria de ML:
- auditoria do split por dia (interseção de dias, duplicatas);
- PSI de drift por feature;
- distância do teste ao vizinho mais próximo do treino;
- AUC isolada de cada feature (detecta troca de sinal);
- calibração por faixa de probabilidade;
- composição por lado e regime (`research/auditorias/auditar_split_oos.py`, `auditar_features.py`,
  `auditar_memorizacao.py`).

### Veredito: EVITAR como motor
Aproveite como ideia só o checklist de auditoria, para o caso de algum dia aparecer ML na regra do trader, e a regra
de vencimento. O sistema está fora do escopo do lab (o ML toma a decisão e há execução ao vivo), não tem licença,
tem o descompasso entre treino e produção e não tem custos.

---

## 4. turkomaluco/prumo

### Identificação
- 1 commit visível: `4ea9c43` 2026-12-06 19:35 -03:00 (véspera desta avaliação), "feat(scripts): add fail-closed
  merge and gap guard for WINFUT 5min series".
- Versões v0.7.0 (README) e 0.8.0 (`package.json`, `pyproject.toml`).
- **Sem LICENSE**, com `"private": true` no `package.json`: todos os direitos reservados.
- Documentação extensa, com aparência de geração assistida por IA (`docs/*`). Desktop Tauri 2 + React + motor Python
  local (servidor loopback com token).
- CI no GitHub Actions (`.github/workflows/ci.yml`) com ~92 funções pytest e ~58 testes TS (não executados).
- Não parece funil de venda: é uma ferramenta pessoal ("Estação Quantitativa Privada").

### O que faz
- Pesquisa e validação estatística (Python `engine/prumo_engine/validation.py` e TS `src/lib/prumo/validation.ts`),
  modelo de execução e custos unificado (`execution_model.py`) e paper trading.
- Controles de risco fail-closed (`risk_controls.py`, `safety.py`), diário de forward-test (`forward_journal.py`),
  macro BCB e notícias.
- IA (Gemini via litellm, FinBERT-PT-BR) só como "auditor read-only" (`ai.py`, desligada por padrão em
  `.env.example`).

### Segurança: OK
- `orders_enabled` é sempre `False`, sem nenhum caminho de envio. Não existe `order_send`, SendOrder ou MT5 no
  código.
- `ProfitDLLAdapter` é um stub que falha fechado (`feed_adapter.py:195-213`).
- `safety.evaluate_gate` (`safety.py:26-78`) devolve sempre `entry_permitted: False`.
- `risk_controls.evaluate_operational_risk` (`risk_controls.py:31-106`): **qualquer limite ausente bloqueia**
  ("Política de risco incompleta") e qualquer contexto ausente bloqueia. Esse padrão é ótimo para o lab.

### Validação: ideias fortes
- **Teste de permutação aninhado** (`src/lib/prumo/validation.ts:352-367`): para cada série substituta, embaralhada
  em blocos de barras relativas (`blockShuffleDataset`, `:268-296`), o código repete **todo** o procedimento: grade
  de parâmetros no treino, escolha, OOS e walk-forward.
  - Assim, o p-valor já desconta a seleção entre candidatos. É exatamente o que falta no alfa-aberta.
  - O padrão é de 60 permutações (`:326`), o que dá p mínimo de ≈ 0,016.
- **DSR** (`stats.ts:82-103`) com variância **empírica** do Sharpe entre tentativas e `nTrials = candidatos ×
  tamanho da família` (`validation.ts:335-345`).
- Bootstrap em blocos circulares para os ICs do Sharpe e da expectativa em R (`stats.ts:105-131`).
- Retenção de Sharpe entre IS e OOS ≥ 45%.
- Escolha de parâmetros suavizada pelos vizinhos da grade (`validation.ts`, `robustScore = 0.55*raw +
  0.45*média dos vizinhos`).
- Embargo entre treino e teste.
- Veredito com precedência: "AMOSTRA_INSUFICIENTE", depois "REPROVADO_OVERFITTING", depois "APROVADO_PARA_PESQUISA".
- Python (`validation.py`):
  - PSR (`:71-88`, fórmula correta com curtose não excedente);
  - E[max SR] e DSR (`:91-106`);
  - MinTRL (`:109-124`);
  - **PBO via CSCV** (`:195-265`), com implementação correta **desde que a matriz seja T×M**.
- Perfis de custo por corretora com `validated` e fail-closed (`config/broker-cost-profiles.json`,
  `broker_costs.py`). Exemplo: WIN na Inter com R$ 0,30 por contrato por lado e 5 pontos de slippage; fallback
  conservador de R$ 0,60 e 10 pontos.

### Bugs e falhas encontrados
1. **O "CPCV" do Python não é CPCV** (`validation.py:165-192`). `evaluate_cpcv` corta uma série de retornos **já
   calculada** em grupos e mede o Sharpe dos grupos de teste. Os índices de treino, o purge e o embargo nunca são
   usados para reajustar nada. Na prática é só um teste de estabilidade por subperíodo, com rótulo enganoso.
2. **PBO com a matriz transposta.**
   - `scripts/validate_win_csv.py:289` envia `returns_matrix = trials_matrix`, que está em M×T (uma lista de retornos
     por configuração).
   - `probability_of_backtest_overfitting` espera T×M (`validation.py:201`).
   - Evidência nos relatórios versionados: `data/WINFUT_daily_agg_zscore_dailycap_seed42_report.json` traz
     `"n_trials": 8` com `"n_models": 178` (178 = número de pregões, ou seja, o tempo virou "modelos").
   - Relatórios posteriores (`txm4`) mostram `n_models: 4`, então houve correção em algum script que não está no
     repositório, mas o script versionado continua com o erro.
3. **DSR com tentativas subestimadas.**
   - `batch_research.py:148` fixa `n_trials=4`, e o servidor também usa 4 por padrão (`server.py:314`).
   - `deflated_sharpe_ratio` usa `trial_sr_std=0.5` constante (`validation.py:100`), em vez da dispersão real dos
     Sharpes das tentativas, na mesma unidade dos retornos.
   - O resultado pode ser arbitrariamente conservador ou frouxo.
4. **Janelas sobrepostas duplicam retornos.** `run_research_cycle` usa janela de 500 e passo de 250
   (`batch_research.py:94-95`, `:111-130`). Cada barra entra em ~2 janelas, e os retornos são concatenados em
   `all_returns`, o que infla o n do PSR e do MinTRL.
5. **Entrada no fechamento da barra do sinal.** Em `validate_win_csv.py:117-200` (`simulate_mtm_variation`), as
   médias incluem `closes[idx]` (`:168`) e a entrada é `entry_price = cur_px` (`:172`, `:177`).
   - É o viés clássico de executar no mesmo fechamento que gerou o sinal.
   - Stop e alvo são checados só no fechamento (`:150`, `:159`).
   - Não há sessão nem zeragem diária: a posição atravessa a noite.
6. **`run_unified_backtest`** (`execution_model.py:154-284`):
   - entrada na abertura i+1: OK;
   - o slippage arredonda para cima em ticks, o que é conservador;
   - mas um **gap além do stop é preenchido no preço do stop**, não na abertura (`:221-238`), o que é otimista;
   - o alvo é preenchido com simples toque;
   - **não há sessão**: `max_hold_bars=20` pode atravessar a noite.
7. O **backtest TS** (`backtest.ts:302-522`) trata o gap corretamente (sai na abertura). Mas os custos padrão são em
   % (`DEFAULT_COSTS_B3`: `feePct 0.03`, `slippagePct 0.05`, `:21-30`, o que dá ~65 pontos por lado no WIN), o
   dimensionamento é por % de risco com "shares", e não há zeragem diária (só `maxBars`).
   - O nulo `blockShuffleDataset` mantém os timestamps mas embaralha os retornos. Isso **destrói a sazonalidade
     intradiária** (gaps de abertura caem no meio do pregão), e para WIN intraday é melhor um nulo que embaralhe
     dias inteiros ou blocos dentro da mesma faixa de horário.
8. **Dados versionados de procedência desconhecida e não negociáveis.**
   - `data/WINFUT_1min.csv` tem 100.000 barras de 178 pregões (20/03 a 04/12/2026), e **63,5% dos fechamentos não
     são múltiplos de 5**: a série está ajustada na rolagem (back-adjusted) ou é sintética, e não serve para simular
     preenchimento na grade de tick.
   - O volume tem casas decimais.
   - `WINFUT_5min_clean.csv` diverge do 1 min em ~10.600 pontos no fim: 181.555 contra 170.905-170.965 às ~18:20 de
     04/12/2026.
   - `scripts/merge_audit_win_5min_seed42.py` não cruza as duas séries ("skipped_existing_bars").
   - Redistribuir dados de mercado de terceiros sem licença também é um risco.
9. Todos os relatórios versionados dão `"approved": false`. O sistema é honesto ao reprovar.

### Veredito: ADAPTAR IDEIAS
O harness estatístico é o mais completo do grupo, mas não tem licença, tem os bugs 1 a 6 e os dados são duvidosos.
Ideias a portar, reimplementadas e com testes próprios:
- o permutation test aninhado;
- o DSR com registro honesto de tentativas e variância empírica;
- o PBO/CSCV com matriz T×M verificada por teste;
- o portão de risco em que "limite ausente = bloqueia";
- os perfis de custo por corretora com flag `validated`;
- o diário de forward-test, que registra a decisão antes do desfecho.

---

## O que levar para o lab WIN (ideias concretas, a reimplementar)

1. **Especificação de execução do WIN** (vem do dess-trader, `engine.py`):
   - sinal no fechamento; ordem válida só na barra seguinte (stop-limit ou mercado);
   - stop antes do alvo na mesma barra;
   - alvo limite exige negociação além do preço (+1 tick);
   - gap além do stop executa na abertura − slippage;
   - modo pessimista na barra de entrada e modo "paridade com o Profit" separado;
   - zeragem obrigatória por horário (até ~18:20) e assert de que nenhuma posição passa a noite;
   - custos em R$ por contrato mais slippage em ticks (R$ 0,20 por ponto, tick de 5 pontos);
   - `RiskState` diário (máximo de operações, perdas seguidas, perda diária, pausa após perda).
2. **Kit de testes anti-look-ahead, obrigatório em toda regra que o Claude codificar** (dess-trader `tests/test_engine.py`):
   - invariância de prefixo dos sinais;
   - operações dos primeiros N dias não mudam quando se acrescentam dias futuros;
   - passeio aleatório sem deriva com estatística t da expectativa bruta abaixo de 2,5;
   - paridade estática de constantes entre NTSL e Python.
3. **Nulo que considera a seleção** (vem do prumo, `validation.ts:352-367`): repetir otimização + walk-forward
   inteiros em séries substitutas; trocar o embaralhamento por blocos de barras por **embaralhamento de dias
   inteiros** ou de blocos na mesma faixa horária. Complementar com o nulo de **entradas aleatórias com as mesmas
   saídas** do alfa-aberta, **só no OOS**.
4. **Múltiplos testes e honestidade estatística:**
   - registrar **todas** as tentativas feitas (contador global por hipótese) e usar no DSR com a variância empírica
     dos Sharpes (prumo `stats.ts`);
   - calcular o PBO/CSCV com teste unitário que trave a orientação T×M da matriz;
   - pré-registrar a hipótese e os critérios e usar o OOS uma única vez, com log (dess-trader `CLAUDE.md` e
     `docs/B_PESQUISA.md`).
5. **Análise do histórico real do trader:**
   - formato normalizado de operações em que posição sem saída é **reportada**, nunca descartada (dess-trader `cli.py
     auditar`, com o `parse_number` corrigido para "130.150");
   - IC de Wilson do acerto contra o acerto de equilíbrio;
   - bootstrap por **dias** para a expectativa;
   - concentração no melhor dia e lucro sem o melhor dia;
   - quebras por hora, mês, regime e motivo de saída;
   - portão de risco fail-closed do prumo (`risk_controls.py`, em que limite ausente bloqueia);
   - regra de vencimento do WIN (lara `atualizar_contrato_win.py`; acrescentar calendário de feriados da B3).

**Licenças, na prática:** só o alfa-aberta tem código que se pode copiar legalmente sem pedir nada (snapshot
`5e4610c`, MIT). dess-trader, lara-ml-trading e prumo não têm licença: reimplemente as ideias com código próprio ou
peça licença aos autores.
