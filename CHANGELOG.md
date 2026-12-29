# Changelog

## 0.47.0 — 2026-12-29

- **O método da sessão central entra em `skills/implementar-spec/central.md`:** uma conversa que abre a
  sessão da entrevista e as da implementação, uma por spec, confere o fim no repositório, limpa e
  relata. Traz o que escrever no pedido, os comandos de abertura, o critério de paralelo ou sequência
  (no máximo duas specs por projeto), quem publica primeiro e os avisos. Sem comando próprio: seria só
  do Claude Code. A pesquisa que o embasa:
  [sessão central nos vizinhos e no Claude Code](docs/referencias/sessao-central-nos-vizinhos-e-no-claude-code.md).
- **Campo `depois de` na linha `Processo`:** a spec que o traz não se publica antes de a outra estar
  concluída na branch de produção. O `criar-spec` lê as outras specs abertas e o grava; o
  `implementar-spec` o confere; o `proxima-demanda` recomenda a outra primeiro; no fechamento ele sai.
- **"Esperar a vez", no `autonomia.md`:** com a dependência pendente, ou outra sessão publicando, o
  código fica numa branch própria, e a sessão espera pela ferramenta `Monitor`, em rodadas de 30 minutos,
  até seis horas. Comando comum em segundo plano não serve: sessão sem ninguém dentro pode ser desligada
  depois de uma hora, e a documentação conta o monitor como trabalho, mas não o comando
  (`curl -sL https://code.claude.com/docs/en/agent-view.md | grep -c 'A running subagent, workflow, monitor'`
  → 1, em 2026-12-29).
- **Publicar ganha quatro cuidados.** Olhar o que vai junto também antes de integrar; trazer a branch de
  trabalho remota e repetir os checks se veio commit novo; não publicar por cima de deploy que falhou;
  enviar à produção o próprio commit, e não a ponta da branch. Olhando só antes da produção, duas sessões que integrassem juntas esperariam uma pela outra.
  Código de demanda em andamento passa a ser motivo de esperar, e o de demanda pronta, parada só pela
  publicação, vai junto; antes, os dois viravam pendência.
- **O push da spec confere o que leva:** com outra sessão no mesmo checkout, `git push` mandaria também os
  commits inacabados dela.
- **O `criar-spec` avisa quem abriu a sessão**, quando o pedido diz a quem: uma mensagem, depois do push.
  Nesse caso ele não emenda a implementação, que quem foi avisado abre.
- **O `proxima-demanda` vê o que já está em andamento** noutra sessão do Claude Code e diz se há um par de
  specs que pode andar junto. **O `fechar-demanda`**, em worktree, lista o que a sessão não alcança.
- Conferir: `grep -l 'central.md' skills/*/SKILL.md` lista `ajuda`, `implementar-spec` e
  `proxima-demanda`. O ciclo inteiro com uma central depende do usuário: encerra na primeira demanda que
  passar por ela, com a `0.47.0` instalada e as sessões reiniciadas.

## 0.46.0 — 2026-12-29

- **A autonomia vira uma linha do `CLAUDE.md`.** Com `**Autonomia:** até a produção`, no arquivo do
  projeto ou no global do harness, o agente vai da spec criada até a publicação e o fechamento sem
  perguntar. Sem a linha, nada muda. O pedido do usuário vence a linha, e a do projeto vence a
  global. Antes, quem deixava a implementação rodando sozinha escrevia as regras à mão a cada vez
  (`git grep -liE 'autônom|autonom' 290c227 -- skills/ | wc -l` → 0).
  [ADR 0011](docs/adr/0011-a-autonomia-e-uma-linha-do-claude-md.md).
- **O contrato mora em `skills/implementar-spec/autonomia.md`**, lido pelo `criar-spec`, pelo
  `implementar-spec` e pelo `fechar-demanda`: o que decidir sem perguntar, os seis casos em que o
  agente para, a ordem de publicar, as esperas e o que informar no fim. Dúvida sobre o comportamento
  do produto recebe o mínimo que a spec diz e vira anotação: num projeto privado que consome estas
  skills, o agente ampliou uma regra que a spec não pedia, e isso só foi notado dias depois. Antes
  de enviar à branch de produção, o agente olha o que vai junto, e não publica se houver commit de
  outra demanda inacabada. Tarefa sem spec não ganha autorização para publicar.
- **O caminho sai do tamanho da demanda**, sem pergunta: `aicf-direto` no que cabe numa sessão, sem
  o plan mode, que exige aprovação; no que não cabe, o Matt, o Superpowers ou o direto em partes. O
  `matt.md` ganha as duas aberturas de sessão do Matt: skill de `disable-model-invocation: true` roda
  quando vem no começo do pedido que abre a sessão. Testado em 2026-12-29 no Claude Code 2.1.358, com
  uma skill qualquer por `claude --bg` e com o `/to-tickets` por `claude -p`. A abertura com o
  `/implement-spec` não foi testada: encerra na primeira demanda grande que passar por ela.
- **O `criar-spec` pergunta uma vez as exceções de cada projeto** e as grava na seção
  `### Execução autônoma` do `CLAUDE.md`; pergunta também as autorizações que a implementação vai
  pedir, e faz commit e push da spec, que já vale como aprovada.
- **O relatório ganha "Decisões tomadas sem o usuário" e "Pendências do usuário"**, sempre escritas
  com a autonomia ligada, e o fechamento definitivo chega à branch de produção. Com autonomia ou sem,
  o `fechar-demanda` roda a Verificação da spec quando nenhum passo anterior a rodou: o
  `/implement-spec` termina sem ela.
- As esperas usam o SHA completo: `gh run list -c 290c227` sai vazio e com código 0;
  `gh run list -c $(git rev-parse 290c227)` devolve o run.
- Conferir: `grep -c '^\*\*Autonomia:\*\*' skills/setup/templates/claude-md.md` → 0, porque o
  template não decide pelo projeto. Comportamento em aberto até o uso real: a pergunta única das
  exceções e a gravação sem revisão, que encerram na primeira `/aicf:criar-spec` em sessão nova na
  `0.46.0`, com a linha ligada, num projeto sem a seção.
- Projeto que já fez o setup não precisa mudar nada: a linha ligada vence a regra "pergunta com opções
  nos demais" do `CLAUDE.md` dele.

## 0.45.0 — 2026-10-25

- **O `criar-spec` invocado direto confere o caminho da entrevista.** Quem digitava
  `/aicf:criar-spec` como porta de entrada entrava na entrevista aicf sem ver o critério da regra
  da entrevista do `CLAUDE.md`, que manda o caminho ser pergunta ao usuário. Agora, depois de ler o
  que a demanda toca, a skill diz numa frase quando `brainstorming` ou `grill-with-docs` cabe com
  clareza e a coleção está instalada, e pergunta se troca; no caso que não é claro, segue calada.
  Visto em 2026-10-25, numa demanda do `ROADMAP.md` que foi direto à entrevista aicf sem que o
  titular soubesse se o agente tinha escolhido ou só seguido a skill.
- Conferir: `grep -c 'conferir o caminho da entrevista' skills/criar-spec/SKILL.md` → 1.
  Comportamento em aberto até o uso real, numa sessão nova na `0.45.0`: encerra o primeiro
  `/aicf:criar-spec` invocado direto numa demanda de desenho aberto que ofereça o `brainstorming`
  antes da primeira pergunta.

## 0.44.0 — 2026-10-24

- **O caminho do Matt oferece o `/implement-spec`.** O Matt continua um caminho só, com duas formas
  de executar os tickets: `/implement` por ticket, o padrão, ou `/implement-spec`, que roda o grafo
  inteiro com subagentes em paralelo, cada um numa worktree, juntos numa branch de integração. A
  forma se escolhe depois do `/to-tickets`, com o grafo à vista, pelo `skills/implementar-spec/matt.md`
  novo: mede a fronteira, arquivo compartilhado, migration e verificação que depende de estado não
  versionado, e recomenda. O critério numérico é o do
  [resumo da v1.3](https://developer.tenten.co/mattpocock-skills-v1-3-pr-implement-spec-retro),
  *"four or more tickets with independent parallel frontiers"*
  (`curl -s <url> | grep -o 'four or more tickets[^<\\]*' | head -1`). Numa sessão nova em que a spec
  já tem tickets, `/aicf:implementar-spec <spec>` vai direto à medição.
- **O critério dos quatro caminhos sai das duas skills** para o `skills/implementar-spec/caminhos.md`,
  lido pelo `criar-spec` e pelo `implementar-spec`. O `subagent-driven-development` passa a ser
  descrito como serial, que não se sugere para ganhar velocidade.
- **As regras do orquestrador moram no tracker do Matt**
  ([ADR 0010](docs/adr/0010-o-aicf-escreve-as-regras-do-implement-spec-no-tracker-do-matt.md)): a
  operação "Alinhar o tracker do Matt" acrescenta a seção `## Quando o /implement-spec roda` ao
  `docs/agents/issue-tracker.md` nos dois modos — o modo issue ganha a operação — e confere o
  ponteiro do `CLAUDE.md` para o tracker. O comando entregue leva um sufixo que só aponta a seção.
  Antes de editar os tickets, os nomes compartilhados se fixam ou se bloqueia: na doc do Matt, dois
  implementadores em paralelo criaram a mesma string como `blockedSince` e `blockedOn`
  (`grep -n 'blockedSince' ~/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.1/docs/engineering/implement-spec.md`
  → linha 56). No Antigravity, os subagentes rodam em background
  (*"independent, concurrent agent sessions"*:
  `curl -sL https://antigravity.google/docs/cli/features | grep -o 'independent, concurrent agent sessions'`),
  mas a worktree por subagente não foi testada; o `matt.md` avisa até uma passada no `agy`.
- O `fechar-demanda` trata a branch de integração do `implement-spec` (destino é pergunta; com o PR
  já aberto, merge ou deixá-lo aberto) e aceita o `/code-review` final dele como a revisão. A
  operação "Concluir" do `skills/midia/issues.md` adota a issue já fechada pelo merge, sem reabrir.
- O `implement-spec` entra na lista de skills de caminho do Matt (template do `CLAUDE.md` e
  `.claude/CLAUDE.md`), nos READMEs e no `ajuda`; o relatório de governança ganha a frase datada de
  que ele está publicado desde a v1.3.0.
- Conferir: `grep -lF 'subagente e com TDD' skills/*/SKILL.md` → nada;
  `grep -lF 'matt.md' skills/*/SKILL.md` → só `skills/implementar-spec/SKILL.md`;
  `grep -c 'Quando o /implement-spec roda' skills/midia/arquivo.md skills/midia/issues.md` → ≥ 1 em
  cada. Comportamento em aberto até o uso real, numa sessão nova na `0.44.0`: encerra o titular, no
  primeiro projeto com tickets do Matt, nos cenários do item 6 da Verificação da spec.
- Projeto que já fez o setup acrescenta o `implement-spec` à linha de coleções do `CLAUDE.md` à mão.

## 0.43.2 — 2026-10-23

- **O `prd` diz como escrever as primeiras linhas do `ROADMAP.md` e o que vem depois delas.** O
  passo 2 de "Ao terminar" era a única instrução sobre o roadmap e dizia só onde a linha vai. Agora
  diz que `Próximas` é intent, decidida e ainda não entrevistada; dá a forma da linha
  (`- **<título>.** <contexto>`, e `Encerra quando <condição>.` no Backlog, regra que só existia na
  legenda do template); mede uma demanda por um ciclo de entrevista e implementação; manda mostrar
  a lista antes de gravar; apaga o exemplo `> - ...` do template na primeira linha real — o
  `docs/projeto/ROADMAP.md` deste repositório ainda o tem acima das duas linhas do Backlog —; e, no
  modo revisão, propõe tirar a demanda cujo item saiu do Escopo. O passo 4 diz que nenhuma demanda
  sai como spec e aponta a entrevista e o `/aicf:proxima-demanda`. Ficam no `prd`, não só no
  `midia/arquivo.md`, porque são critério do passo que ele executa, e o ponteiro para a receita não
  garante que o agente a abra. Sai também o parêntese "(na criação, o primeiro)", resto da frase de
  antes do modo revisão (`8209bd6`), cujo "o primeiro" não tinha substantivo.
  `grep -c 'Próximas` é intent' skills/prd/SKILL.md` → 1;
  `grep -c 'Nenhuma demanda sai daqui como spec' skills/prd/SKILL.md` → 1;
  `grep -rn 'na criação, o primeiro' --exclude-dir=.git --exclude=CHANGELOG.md .` → nenhuma
  ocorrência. Comportamento não verificado: o `prd` tem `disable-model-invocation: true`, e encerra
  no próximo `/aicf:prd` num projeto em modo arquivo, quando o `ROADMAP.md` sair com linhas nessa
  forma e sem o `> - ...`.

## 0.43.1 — 2026-10-23

- **O `ajuda` deixa de citar um rótulo que o Superpowers não usa mais.** A frase dizia que
  `executing-plans` e `subagent-driven-development` declaram `finishing-a-development-branch` como
  `REQUIRED SUB-SKILL`. Desde a v6.4.1 do Superpowers (`5bf4e78`), as duas terminam só com
  "Use superpowers:finishing-a-development-branch.". O encadeamento continua o mesmo, e a regra do
  aicf de não pulá-lo também. Conferido no clone de `obra/superpowers` em `2ce8aa1` (v7.0.1):
  `grep -rc 'REQUIRED SUB-SKILL.*finishing' $R/superpowers/skills/{executing-plans,subagent-driven-development}`
  → 0 em todos os arquivos;
  `grep -rn '^Use superpowers:finishing-a-development-branch' $R/superpowers/skills/{executing-plans,subagent-driven-development}`
  → uma linha em cada (`executing-plans/SKILL.md` e `subagent-driven-development/references/final-review.md`).

## 0.43.0 — 2026-10-21

- **A primeira fase se chama registro, e os estados têm um nome só.** O `GLOSSARY.md` definia
  **Demanda** como a unidade de trabalho e usava a mesma palavra para a primeira das quatro fases;
  agora são registro → entrevista → implementação → fechamento, em inglês _Intake_. Fase é o que
  se faz; estado é onde a demanda fica — backlog, intent, spec, concluída —, e "incerto" e
  "decidido" passam a ser o critério que separa backlog de intent, não nome de estado. O README
  mostra cada fase com o estado em que deixa a demanda. As tabelas de estado de `midia/`, `ajuda`
  e `proxima-demanda` e o estado citado no `criar-spec` e no `fechar-demanda` seguem o glossário.
  Medido sobre os arquivos vivos
  (`V="README.md README.en.md GLOSSARY.md .claude/CLAUDE.md skills docs/projeto/PRD.md"`), com os
  dois `grep` da [spec](docs/projeto/concluidas/a-primeira-fase-tem-o-nome-da-demanda.md): fase com o
  nome da demanda, 9 → 0; estado com o nome do critério, 17 → 0. Sem ADR: renomear é fácil de
  reverter.

## 0.42.0 — 2026-10-20

- **O aicf deixa de se dizer agnóstico: integra o Superpowers e as skills do Matt Pocock.** README,
  PRD, manifestos e skills prometiam funcionar "por cima do caminho que você já usa" e "igual em
  qualquer caminho", mas cada coleção integrada exigiu acoplamento próprio (ADR 0008, as regras do
  `brainstorming` e do `grill-with-docs` no `CLAUDE.md`). O README abre com o lema "Você não precisa
  escolher entre Superpowers e Matt Pocock: escolha os dois, com o aicf", e o PRD põe outras
  coleções em "Fora, por decisão". As estrelas citadas no README foram medidas em 2026-10-20 com
  `gh api repos/<dono>/<repo> --jq .stargazers_count`: 302.609 (`obra/superpowers`) e 298.688
  (`mattpocock/skills`). O README diz "duas das mais populares", não "as duas maiores": a terceira,
  `affaan-m/ECC`, tem 284.922, perto demais para a frase sobreviver a algumas semanas
  (`gh api repos/affaan-m/ECC --jq .stargazers_count`). [ADR 0009](docs/adr/0009-o-aicf-integra-superpowers-e-matt.md).
- **"Governança" sai do vocabulário.** O termo colidia com governança de TI, com o `GOVERNANCE.md`
  de projeto open source e com governança de agentes, e nomeava duas coisas. A camada passa a ser
  **gestão de produto**; a outra, **engenharia de software**; o conjunto das demandas, **registro
  de demandas**; e quem conduz o **ciclo de vida da demanda** e fecha a demanda é **o aicf**. O
  commit do setup passa a ser `chore: estrutura do projeto`. Nos arquivos vivos,
  `grep -rni 'governan' $V | grep -v 'governanca-nos-frameworks-vizinhos' | wc -l` foi de 58 a 0 e
  `grep -rni 'qualquer caminho\|caminho que você já usa\|caminhos de fora' $V | wc -l` de 14 a 0,
  com `V` como na spec da demanda. Histórico (entradas anteriores deste arquivo, `concluidas/`,
  ADRs 0001 a 0008) fica como foi escrito.
- **`hero.svg` e `hero.en.svg` redesenhados:** gestão de produto no topo, o aicf no meio, e
  Superpowers, Matt Pocock e o caminho aicf embaixo. `grep -c '<script\|<foreignObject\|@import' docs/assets/hero.svg` → 0, e
  `grep -o 'https\?://[^"]*' docs/assets/hero.svg | sort -u` → só o xmlns; o mesmo no `hero.en.svg`.
- Projetos que já usam o aicf não quebram: nenhuma skill procura a palavra no `CLAUDE.md` deles. A
  troca da prosa vai nas notas da release, e o caso entra na intent do setup para projeto já
  rodando.

## 0.41.1 — 2026-10-20

- **O fechamento confere o tamanho do `CLAUDE.md` também pelo corte do Antigravity.** O passo 3 do
  `/aicf:fechar-demanda` e o template do `CLAUDE.md` só citavam o alvo de 200 linhas do Claude
  Code; o Antigravity lê o mesmo arquivo pelo `AGENTS.md` e carrega só os primeiros 24.000 bytes.
  As duas medidas não andam juntas: o `.claude/CLAUDE.md` deste repositório tem 16.697 bytes em 85
  linhas (`wc -lc .claude/CLAUDE.md`), e nesse ritmo 200 linhas dariam uns 39.000 bytes. Os dois
  textos passam a citar os dois limites (`grep -c '24.000 bytes' skills/fechar-demanda/SKILL.md
  skills/setup/templates/claude-md.md` → 1 e 1).

## 0.41.0 — 2026-10-20

- **O aicf passa a ter dois alvos, Claude Code e Antigravity, e dois harnesses compatíveis, Codex
  e opencode.** Alvo é testado a cada versão; compatível não quebra de propósito, mas não é
  testado. O termo entra no `GLOSSARY.md` (**Harness**), e o PRD troca "outros agentes fora" por
  essa divisão.
- **O `setup` cabe no que o Antigravity carrega.** O `agy` lê só os primeiros 24.000 bytes de cada
  `SKILL.md`, e o do setup tinha 31.930: o corte caía antes do envio ao remoto, da `develop` e de
  "Ao terminar". As seções que só valem em alguns casos foram para `ferramentas.md`, `padroes.md` e
  `remoto.md`, na pasta da skill, e o `SKILL.md` diz quando ler cada uma. Ficou com 21.496
  (`wc -c skills/setup/SKILL.md`). O `scripts/check.sh` ganha um quarto bloco, que reprova
  `SKILL.md` acima de 24.000 bytes; rodou vermelho no setup antes da divisão e verde depois.
- **O Codex deixa de mostrar ao modelo `setup`, `prd` e `ajuda`.** Ele ignora o
  `disable-model-invocation`; o `agents/openai.yaml` com `allow_implicit_invocation: false` nas
  três é o campo que ele lê. Com `skills/` em `.agents/skills/`, o `codex exec` listou só
  `criar-spec`, `fechar-demanda`, `implementar-spec` e `proxima-demanda`. No opencode as três
  continuam visíveis: o frontmatter dele não tem campo para isso, e o README avisa.
- **O setup detecta o ambiente pelo harness em que roda.** No Antigravity, as coleções saem de
  `agy plugin list --json`, as docs de `agy mcp list` e o global é `~/.gemini/config/AGENTS.md`;
  em outro harness, pergunta, mesmo com o CLI `claude` na máquina — antes ele acharia o que está
  instalado no Claude Code.
- **A promoção de conhecimento do `/aicf:fechar-demanda` grava no caminho do harness.** Regra por
  caminho, skill e hook ganham o par do Antigravity (`.agents/rules/` com `trigger: glob`,
  `.agents/skills/`, `.agents/hooks.json`), e o template do `CLAUDE.md` também
  (``grep -rnE '\.claude/(rules|skills|settings\.json)' skills/ | grep -vc '\.agents/'`` → 0).
- **Ferramenta do Claude Code aparece pelo nome genérico, com o nome dela entre parênteses** —
  "pergunta com opções (`AskUserQuestion` no Claude Code)", "limpar a sessão (`/clear` no Claude
  Code)" (``grep -rnE 'AskUserQuestion|/clear' skills/ --include='*.md' | grep -vc 'no Claude Code'``
  → 0).
- O README, nos dois idiomas, ensina a instalar e atualizar em cada harness e diz como invocar uma
  skill em cada um. Os comandos rodaram com `HOME` e `CODEX_HOME` isolados.

## 0.40.1 — 2026-10-19

- **A troca do ponteiro antigo no cabeçalho do PRD vale também na criação.** Na `0.40.0`, a regra
  que troca "revisar por `/aicf:criar-prd`" por `/aicf:prd` estava só na lista do modo revisão.
  Num projeto que fez o setup antes da `0.40.0` e nunca preencheu o PRD, o `/aicf:prd` entra em
  modo criação e o cabeçalho copiado do template antigo podia ficar como estava. A frase passa para
  *Onde ele fica*, que vale para os dois modos (`grep -n 'Nos dois modos' skills/prd/SKILL.md` → 1
  linha).

## 0.40.0 — 2026-10-19

- **`/aicf:criar-prd` passa a se chamar `/aicf:prd`, e a revisão confere o PRD contra o projeto
  antes de perguntar.** Com o PRD preenchido, a skill compara cada seção com as demandas, os ADRs e
  o `GLOSSARY.md` — item de Escopo já concluído ou sem demanda, item de Fora que voltou, risco
  vencido, número que o repositório desmente — e mostra cada divergência com a fonte, separada
  entre fato, que o agente corrige, e decisão, que vai para a entrevista. Num projeto privado, o
  PRD revisado pouco antes listava como fora do MVP itens já adiantados e trazia um risco com
  data vencida; o deste repositório dizia "Seis skills" com sete (`ls skills/*/SKILL.md | wc -l`).
  Continua só manual (`disable-model-invocation: true`).
- **O fechamento e a próxima demanda sugerem rodar `/aicf:prd`.** O `/aicf:fechar-demanda`, quando
  a demanda contraria o PRD; o `/aicf:proxima-demanda`, quando uma demanda aberta está no Fora do PRD
  ou um risco tem data vencida. Nenhum dos dois edita o PRD.
- O PRD dos projetos que já fizeram o setup traz no cabeçalho o nome antigo; a primeira revisão
  pela `/aicf:prd` troca a linha. Os READMEs passam a contar sete skills.

## 0.39.0 — 2026-10-17

- **Skill nova, `/aicf:proxima-demanda`: sugere a próxima demanda a pegar.** Lê o corpo de tudo o
  que está aberto (specs, intents, roadmap, backlog e, no modo issue, os três labels), o `PRD.md`
  como régua, e o trabalho começado fora do registro: branch não integrada, worktree, stash,
  ticket do Matt e plano do Superpowers. Ordena pelo custo já pago, pelo prazo escrito e pela
  condição de backlog que disparou, e responde com uma recomendação, até duas alternativas, a
  pergunta que decide e o comando de entrada. O agente a alcança sozinho, quando o usuário pergunta
  o que fazer em seguida.
- Ticket do Matt cuja linha `**Spec:**` aponta para `concluidas/` conta como resíduo: num projeto
  privado, os 27 tickets das três primeiras demandas concluídas seguiam `ready-for-agent`, enquanto
  os das três seguintes estavam `resolved`. O status do ticket pode ficar para trás; a pasta da
  spec não fica.
- O `/aicf:ajuda` e as duas tabelas de skills dos READMEs citam a skill nova.

## 0.38.1 — 2026-10-15

- **O Lema do template do `CLAUDE.md` troca os gatilhos de revisão por sinais que o agente reconhece
  no próprio diff e ganha uma frase.** "Dois mecanismos coexistindo, sincronização entre estados"
  virou "dois mecanismos para a mesma coisa, estado duplicado que precisa ficar sincronizado"; a
  frase nova resolve a tensão entre simplicidade e seguir o framework: padrão oficial não é
  over-engineering, camada opcional é. O `.claude/CLAUDE.md` deste repositório recebe o mesmo texto.
  `grep -c 'camada opcional é' skills/setup/templates/claude-md.md .claude/CLAUDE.md` devolve 1 nos
  dois.
- Projeto que já fez o setup não muda sozinho: o parágrafo do Lema se troca à mão.

## 0.38.0 — 2026-10-12

- **A spec entrevistada pelo `grill-with-docs` ganha as seções Histórias e Decisões de
  implementação**, as duas que o `to-spec` do Matt escreve e o `to-tickets` usa para fatiar. Num
  projeto privado, das 35 histórias do `to-spec`, 4 diziam algo que a prosa do aicf deixava
  implícito (medição à mão, sem comando que a refaça). Nas outras entrevistas a spec não muda.
- **O ticket do Matt leva à spec, e o `/implement` volta a receber só o ticket.** A operação nova
  "Alinhar o tracker do Matt", no `skills/midia/arquivo.md`, troca três frases do
  `docs/agents/issue-tracker.md` do Matt: a spec passa a ser a de `docs/projeto/specs/` e todo
  ticket abre com `**Spec:** docs/projeto/specs/<nome>.md`. Roda com aceite e diff, chamada no fim
  do `/aicf:criar-spec` (entrevista pelo `grill-with-docs`) e no `/aicf:implementar-spec` (caminho
  do Matt escolhido); confere antes e propõe só o que falta. Os comandos entregues voltam a ter um
  argumento: `/implement .scratch/<feature>/issues/<NN>-<slug>.md`, ou `/implement #<ticket>`.
  Escrever no tracker do Matt é relação nova, registrada no ADR 0008.
- A regra da passagem entre fases, no template do `CLAUDE.md`, troca a lista de exceções pelo
  princípio: spec mora só onde a mídia do registro manda, qualquer que seja a skill que a escreva.
  O `/aicf:setup` deixa de dizer que o aicf não escreve a config do Matt.
- Verificação de uso real em aberto: encerra o titular, no primeiro projeto que implementar pelo
  Matt nesta versão — os tickets abrem com `**Spec:**` e o `/implement` numa sessão limpa lê a spec.

## 0.37.0 — 2026-10-07

- **O caminho do Matt Pocock passa a ser oferecido com o mesmo peso dos outros.** As skills de
  caminho dele (`grill-with-docs`, `to-spec`, `to-tickets`, `implement`) têm
  `disable-model-invocation: true` e não aparecem na lista do agente, que por isso não as sugeria.
  Agora a entrevista pelo `grill-with-docs` o agente conduz, invocando `grilling` e
  `domain-modeling`. O `to-spec` sai: terminada a conversa, do `grill-with-docs` ou do
  `brainstorming`, o agente invoca o `/aicf:criar-spec`, que parte do decidido e grava a spec com a
  entrevista na linha `Processo`. Na implementação, o agente entrega `/to-tickets` e `/implement`
  com a spec junto, e o usuário os digita.
- O Matt só entra entre as opções do `/aicf:implementar-spec` com o tracker dele alinhado à mídia
  (arquivos ↔ `.scratch/`, issues ↔ GitHub). Divergindo, ou sem `docs/agents/issue-tracker.md`, o
  agente diz como alinhar e oferece os outros caminhos.
- Critérios de sugestão onde são aplicados: o de entrevista na regra do template do `CLAUDE.md`, o
  de implementação no `criar-spec` e no `implementar-spec`.
- O `criar-spec` lê os ADRs da área e ganha o item **Testes** (em que ponto a mudança é testada). O
  `implementar-spec` aplica esse ponto nos caminhos aicf, pelo `/tdd` quando o Matt está instalado.
- Os READMEs separam `grill-me` (não grava nada) de `grill-with-docs` (grava glossário e ADR:
  `grep -n 'create one when the first term' ~/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.1/skills/engineering/domain-modeling/SKILL.md`).
- Projeto que já fez o setup recebe as skills ao atualizar o plugin; as três linhas do `CLAUDE.md`
  (coleções instaladas, regra da entrevista, passagem entre fases) se trocam à mão, pelo trecho das
  notas da release.
- O `/aicf:setup` e a `ajuda` avisam que tracker do Matt divergente da mídia o tira da
  implementação, e o setup manda escolher markdown local no Matt quando a mídia é arquivo.
- Verificação de comportamento em aberto: encerra o titular, na primeira demanda que for pelo Matt
  num projeto com o trecho aplicado, e na primeira vez que o tracker divergir da mídia.

## 0.36.0 — 2026-10-06

- **O glossário do domínio passa a se chamar `GLOSSARY.md`.** O Matt Pocock trocou
  `CONTEXT.md` por `GLOSSARY.md` na `1.3.0` (PR #1120), e as skills dele só procuram o nome novo:
  num projeto com as duas coleções, o `domain-modeling` não enxergava o `CONTEXT.md` do aicf e
  criava um segundo glossário ao lado. Mudam o template do `CLAUDE.md`, o passo 3 do
  `/aicf:fechar-demanda`, a `ajuda`, a `criar-prd`, a `criar-spec`, os dois READMEs e o PRD; o
  glossário deste repositório foi renomeado com `git mv`. Medição:
  `grep -rn 'CONTEXT.md' --include='*.md' skills/ .claude/CLAUDE.md README.md README.en.md docs/projeto/PRD.md | wc -l`
  devolve 10 em `064ee85` e 0 nesta versão.
- Projeto que já fez o setup não muda sozinho: a migração é `git mv CONTEXT.md GLOSSARY.md` e a
  troca do nome na linha **Glossário do domínio** do `CLAUDE.md`, descrita nas notas da release.
  Nenhuma skill aceita os dois nomes.
- Monorepo (`GLOSSARY-MAP.md`, ADR por contexto) continua fora, até o primeiro monorepo com as
  duas coleções.
- Verificação de comportamento em aberto: o template só chega a um projeto pelo `/aicf:setup`, que
  só o titular invoca; encerra no primeiro setup real ou quando o `grill-with-docs` gravar um termo
  num `GLOSSARY.md` migrado sem criar outro arquivo.

## 0.35.1 — 2026-10-02

- **O `/aicf:criar-prd` aceita pasta como material de partida.** `/aicf:criar-prd docs/insumos/`
  lê os arquivos de texto da pasta antes da primeira pergunta. O `argument-hint` passa a citar
  `[arquivo, pasta ou texto de contexto]`. Antes, pasta funcionava pedindo a leitura em texto, mas
  nem o hint nem a skill a mencionavam.
- Verificação de comportamento em aberto: a `criar-prd` só o titular invoca; encerra na primeira
  rodada real com uma pasta como argumento.

## 0.35.0 — 2026-09-29

- **O `/aicf:criar-prd` aceita material de partida.** `/aicf:criar-prd ideia-inicial.md` ou
  `/aicf:criar-prd <texto>`: a skill lê o arquivo, ou usa o texto, antes da primeira pergunta,
  mostra o que ele já responde de cada seção e entrevista o resto. O que o material afirma se
  confirma com o usuário antes de entrar no PRD. Antes, o argumento chegava ao agente só como
  `ARGUMENTS: …` acrescentado no fim da skill, sem instrução do que fazer com ele. Usa argumento
  nomeado (`arguments: contexto`), que a doc do Claude Code garante virar string vazia quando
  não há argumento (code.claude.com/docs/en/skills, seção *Available string substitutions*).
- O `/aicf:criar-spec` fica como está: o contexto extra de uma demanda vai para o intent, que a
  skill já lê antes de perguntar.
- Verificação de comportamento em aberto: a `criar-prd` só o titular invoca; encerra na primeira
  rodada real com material de partida.

## 0.34.3 — 2026-09-29

- **A despedida do `/aicf:setup` não pede mais para conferir o `CLAUDE.md` no `/context`.** Nem
  `/context` nem `/context all` listam os arquivos de memória por caminho — mostram só o total de
  **Memory files** —, então o usuário não tinha como fazer a conferência. E o `CLAUDE.md` da raiz
  carrega sempre, o que tirava o motivo do passo. Os passos seguintes subiram um número.

## 0.34.2 — 2026-09-29

- **O `/aicf:setup` num repositório com histórico não mexe em branch.** Com commit em qualquer
  branch, a governança vai num commit na branch ativa, e chega à produção pelo fluxo do projeto. O
  setup não troca de branch, não cria `develop` (o `git branch develop` saía com 128 quando ela já
  existia), não envia ao remoto (o código `0` de `git ls-remote --exit-code` fazia o resumo afirmar
  "histórico próprio" de uma `main` que era só a local já enviada), e o `CLAUDE.md` nasce sem a seção
  `## Git`. No modo issue, `gh repo create` roda sem `--push`, para uma `feature` ativa não virar a
  default no GitHub. Antes, o texto dizia que o commit caía na produção e ele caía na branch ativa.
- **O commit do setup nomeia os caminhos** (`git commit -m … -- <caminhos>`), em qualquer caso:
  sem eles, o que o usuário tinha em stage ia junto. Com histórico, merge em andamento, HEAD
  destacado ou branch ativa sem commit param o setup antes do commit — o primeiro faz o commit com
  caminhos sair com 128, e os outros dois deixariam o commit fora do histórico do projeto.

## 0.34.1 — 2026-09-29

- **O `/aicf:setup` deixa de supor que o `git init` cria `main`.** Sem `init.defaultBranch`
  configurado, o git cria `master`, e numa máquina nova o `git push -u origin main` saía com
  `error: src refspec main does not match any`. O setup agora roda `git init -b main`; num
  repositório que o usuário iniciou antes, ainda sem commit, renomeia a branch para `main`
  (`git branch -m main`). Com histórico, não renomeia: a produção é a `main`, se existe, ou a branch
  ativa, e o nome real substitui `main` nos comandos, na linha Git do `CLAUDE.md` e no resumo.
  "Sem commit" quer dizer em branch nenhuma (`git rev-list -n 1 --all` vazio): uma branch órfã
  ativa ao lado de uma `main` com histórico cai no caso com histórico.
- O template do `CLAUDE.md` diz "O setup deixou as duas", porque a produção pode já existir.
- Verificação de comportamento em aberto: o `setup` só o titular roda; o item 4 de
  `docs/referencias/verificacao-do-setup.md` diz como exercitar a máquina sem
  `init.defaultBranch`.

## 0.34.0 — 2026-09-29

- **A refatoração contínua passa a ter passo que a aplique.** O `/aicf:implementar-spec`, ao ler
  os arquivos que a spec nomeia, pergunta se o trecho que a demanda vai mudar ficou complexo demais
  para recebê-la; se ficou, simplificá-lo é parte da demanda, sem mudar comportamento e num commit
  próprio antes do commit da mudança. A frase do escopo traça a mesma linha: trecho tocado é parte
  da demanda, trecho vizinho vira registro.
- A frase "Refatoração contínua" sai do Lema do template do `CLAUDE.md` e do `CLAUDE.md` deste
  repositório: ela estava em contexto em toda sessão, mas nenhum passo a disparava, e a regra de
  escopo do `implementar-spec` a vencia. Os caminhos Superpowers e Matt Pocock ficam sem ela.

## 0.33.0 — 2026-09-29

- **O `/aicf:setup` envia a `main` antes da `develop` quando o `origin` já existe.** Antes, só o
  `gh repo create --push` do modo issue enviava a `main`; com um remoto configurado na mão, o modo
  issue enviava só a `develop`, e o modo arquivo não enviava nada — e a primeira branch que chega a
  um repositório vazio do GitHub vira a default. A seção nova "A `main` no remoto" lê
  `git ls-remote --exit-code --heads origin main`: `2` envia a `main` com confirmação, `0` (já tem
  `main`) e `128` (não responde) seguem sem push, com uma linha no resumo.
- No modo arquivo sem remoto, com `gh` instalado e logado, o setup oferece criar o repositório ainda
  com a `main` ativa. Toda vez que a `main` não sobe — recusa, sem `gh`, sem login, remoto que não
  responde —, o resumo diz para enviá-la antes da `develop`.
- A `develop` só é enviada se a `main` subiu no mesmo setup, nos dois modos.
- Verificação de comportamento em aberto: o `setup` só o titular roda, e as condições estão em
  `docs/referencias/verificacao-do-setup.md`.

## 0.32.0 — 2026-09-26

- **A passagem entre fases é da governança, e o `CLAUDE.md` diz isso.** Pelo `brainstorming` do
  Superpowers, o design aprovado — o arquivo do caminho _architectural_ ou o design curto do
  _bounded_ — vira a spec da demanda pela receita da mídia, com `entrevista: brainstorming` na
  linha `Processo`, e não em `docs/superpowers/specs/`; então o agente para e pergunta o caminho da
  implementação. O `brainstorming` manda chamar o `writing-plans`, e a regra "rodar o processo de
  implementação inteiro" fazia isso parecer encadeamento; a frase que separava as fases só estava
  no `/aicf:ajuda`, que desde a `0.31.0` o agente não carrega. Regra nova no repositório e no
  template, e a lista passa de cinco para seis regras.
- O `/aicf:ajuda` descreve a regra em vez de uma permissão, e a tabela do `implementar-spec` cita
  as duas execuções que o `writing-plans` oferece, `subagent-driven-development` ou
  `executing-plans`.
- O Matt Pocock fica de fora: `grill-with-docs`, `to-spec`, `to-tickets` e `implement` só o usuário
  invoca, e a passagem de fase é ele digitando o próximo comando.

## 0.31.0 — 2026-09-26

- **O mapa vira `/aicf:ajuda`, que só o usuário invoca.** A skill `workflow-demanda` passa a se
  chamar `ajuda` e ganha `disable-model-invocation: true`: a description sai do contexto do agente e
  a skill só carrega quando o usuário digita o comando. Antes, o `CLAUDE.md` mandava invocá-la no
  começo de toda demanda, e o fluxo usava um ponto dos 11.229 bytes dela
  (`git show 0b3ce9a:skills/workflow-demanda/SKILL.md | wc -c`). O mapa enxuto tem 7.900
  (`wc -c < skills/ajuda/SKILL.md`), com o ciclo, o vocabulário e a governança comum às duas mídias.
- **O que o fluxo usava vai para quem o aplica.** A tabela de caminhos de implementação, com o
  `/setup-matt-pocock-skills` e o gotcha do `## Task N` do Superpowers, entra no passo 3 do
  `implementar-spec`. As portas de entrada da entrevista (`/aicf:criar-spec`, `brainstorming`,
  `grill-with-docs` → `to-spec`) entram na regra da entrevista do `CLAUDE.md`, e a ideia que surge
  no meio de outra demanda ganha regra própria, com o critério **certeza, não urgência**: "Quatro
  regras" viram cinco, no repositório e no template.
- **Os anexos de mídia saem do mapa e bastam sozinhos:** `skills/midia/arquivo.md` e
  `skills/midia/issues.md`, numa pasta sem `SKILL.md`. Cada um traz os quatro estados e o "um
  item, um lugar" da própria mídia; o cabeçalho que remetia ao mapa sai.
- **O `/aicf:setup` apresenta o método lendo `ajuda/SKILL.md` com `Read`**, porque a ferramenta
  Skill passa a ser recusada para o mapa. A proibição de `cat` continua.

## 0.30.1 — 2026-09-25

- **O fechamento termina dizendo se a sessão pode acabar.** Com nada pendente — trabalho
  commitado, enviado e com o CI conferido, quando o projeto tem —, a última mensagem do
  `fechar-demanda` diz que já dá para fechar a sessão ou dar `/clear`; com algo pendente, lista o
  que falta e quem faz. Substitui "sugerir `/clear` se o contexto estiver pesado — não a cada
  demanda por reflexo", que deixava o usuário sem sinal e perguntando.

## 0.30.0 — 2026-09-25

- **O critério de workspace mora no `implementar-spec`, que é quem o aplica.** O default vem da
  seção `## Git` do `CLAUDE.md`; sem ela, a branch atual. Sair dele continua sendo pergunta ao
  usuário. Branch própria se propõe quando vale descartar em bloco ou revisar antes de entrar: mais
  de um commit de código, ou área onde erro custa dinheiro ou dado. Worktree só se propõe quando o
  checkout atual precisa continuar em uso, e nunca com estado não versionado.
- **Nos caminhos aicf, trabalho em branch própria ou worktree se integra antes do relatório:**
  checks e revisão do fechamento rodam na branch, e o `implementar-spec` pergunta entre merge na
  branch de origem, PR, ou deixar a branch; o commit de fechamento vai onde o código ficou. O
  portão do `fechar-demanda` diz a mesma ordem. Antes, a coluna Integração do mapa remetia a um
  critério que só falava de onde trabalhar.
- **A tabela de promoção do `fechar-demanda` ganha o hook como destino.** Procedimento que apareceu
  pela terceira vez vai para skill em `.claude/skills/`; regra que pode falhar sem ninguém perceber
  vai para hook em `.claude/settings.json`. O gatilho discordava entre as duas skills ("já se
  repetiu" contra "terceira vez").
- O `workflow-demanda` perde o parágrafo "Branch, ou worktree", reduz "Trabalho recorrente não é
  demanda" à triagem e tira worktree da lista de ferramentas de escolha livre, que contradizia o
  critério. Os três `SKILL.md` somam menos bytes que antes: 25.365 em `780a386`, 25.352 em
  `de813b3`
  (`for f in workflow-demanda implementar-spec fechar-demanda; do git show <sha>:skills/$f/SKILL.md; done | wc -c`).

## 0.29.4 — 2026-09-24

- **No modo arquivo, a issue aberta por alguém de fora tem receita de triagem.** Duas linhas novas
  na tabela de `midia-arquivo.md`, e quem aceita ou recusa é o usuário. Aceita, vira arquivo em
  `backlog/` ou `intents/` com `Origem: #<n>`; depois do commit e do push, a issue fecha com o link
  do arquivo naquele sha, gerado por `gh browse <caminho> --commit=<sha> -n`. Link para `main`
  quebraria no primeiro `git mv`. Recusada, fecha com `--reason "not planned"` e o motivo. A issue
  não guarda estado da demanda, que continua só em `docs/projeto/`.
- A tabela Arquivo × Issue dos dois READMEs deixa de dizer que a contribuição de fora no modo
  arquivo é por pull request (`grep -c 'Contribuição de fora | pull request' README.md` devolve 0).
- Este repositório ganha o formulário de issue `.github/ISSUE_TEMPLATE/sugestao.yml`, bilíngue,
  com o problema como único campo obrigatório, e a seção `## Sobre` / `## About` dos READMEs aponta para ele.
  A migração da governança daqui para issues, que era a intent original, saiu na entrevista
  (`docs/projeto/concluidas/governanca-em-issues-neste-repo.md`).

## 0.29.3 — 2026-09-24

- **Com o Matt Pocock habilitado e sem `docs/agents/issue-tracker.md`, a pergunta da mídia avisa que
  o setup dele vai perguntar o mesmo.** O aviso vai na descrição de cada opção. Na de arquivos,
  informa que o Matt guarda o trabalho em `.scratch/`, separado de `docs/projeto/`. Na de issues,
  diz para escolher GitHub no setup do Matt, e os dois ficam nas mesmas issues. O enunciado não
  cresce, e sem o Matt nada muda.
- A linha do Matt na tabela de entrevista do `workflow-demanda` deixa de prometer
  `specs/<nome>.md` no modo arquivo: a spec do `to-spec` fica em `.scratch/`, e o aicf não a
  adota. O tracker local do Matt também recebe tickets e mapas, e apontá-lo para a pasta de estados
  do aicf é um alinhamento que o aicf não suporta.

## 0.29.2 — 2026-09-24

- **O roadmap do projeto novo nasce com `## Próximas` vazio.** As duas linhas do template
  (`Repositório no GitHub e CI mínimo` e `PRD.md preenchido`) estavam sob um cabeçalho que diz
  "Decidido", no mesmo formato de um item real, e o projeto não tinha como separar exemplo de
  decisão. Neste repositório uma delas durou quatro versões como item decidido. A `0.23.1` tinha
  mantido a linha de CI, com o argumento de que o setup não cria o remoto no modo arquivo; isso
  mostra que o item é plausível, não que o projeto o decidiu. A primeira linha real sai do
  `/aicf:criar-prd`, que o setup já sugere como próximo passo.
- A regra de templates (`.claude/rules/templates.md`) generaliza para "template não afirma o que o
  projeto não decidiu", e a verificação do setup confere a seção vazia no projeto gerado
  (`docs/referencias/verificacao-do-setup.md`).

## 0.29.1 — 2026-09-24

- **O que a detecção achou abre o enunciado da pergunta da mídia**, dentro do `AskUserQuestion`, em
  vez de ir num texto antes dela. Duas passadas seguidas (`0.28.0` em `app2`, `0.29.0` em `app3`)
  detectaram certo e chamaram a pergunta sem escrever nada antes, e a linha só apareceu no resumo
  final, depois do commit — a segunda com o roteiro já dizendo onde ela ia. Na mesma passada da
  `0.29.0` o agente pôs sozinho no enunciado da pergunta dos padrões o que tinha lido do global: o
  enunciado é campo obrigatório da ferramenta, e o agente o preenche.

## 0.29.0 — 2026-09-24

- **A pergunta dos padrões de engenharia passa a falar do que já existe.** "Nenhum dos dois" parecia
  remover o padrão do projeto para quem já tinha o global pronto. Agora o setup lê o
  `~/.claude/CLAUDE.md` antes e oferece duas formas da pergunta. Com global que já tem padrões:
  **Manter o global como está** (default), **Completar o global** e **Acrescentar no projeto** — este
  último cola só as seções que o global não tem. Sem global: **No global**, **No projeto** e **Não
  usar**. Decidido que "Acrescentar no projeto" soma ao global em vez de copiar tudo: serve a quem
  trabalha sozinho, e o roteiro avisa em uma linha que equipe copia o resto à mão, porque o global
  não viaja no `git clone`.
- **O que a detecção achou é anunciado junto da pergunta da mídia**, antes de qualquer arquivo
  existir. Na passada da `0.28.0` (`~/.claude/projects/-home-mh-dev-tmp-app2/*.jsonl`) o agente
  detectou certo e não perguntou, mas as coleções só apareceram no resumo final, depois do commit —
  tarde para o usuário corrigir.
- Os dois READMEs dizem que o setup procura as ferramentas na máquina em vez de perguntar.

## 0.28.0 — 2026-09-23

- **O `/aicf:setup` detecta as ferramentas antes de perguntar.** Cofre de senhas e fonte de docs saem
  do `~/.claude/CLAUDE.md`; o Context7 também de `claude mcp list`, que o mostra como plugin ou como
  servidor MCP direto; as coleções, de `claude plugin list --json` filtrado pelo que está habilitado
  no diretório. Ter o binário `bw` na máquina não conta como cofre declarado. O que achou, o agente declara numa linha e segue; o que não achou, explica
  e sugere (Bitwarden, Context7, Superpowers, Matt Pocock), aceitando "nenhum". Sem o CLI `claude`,
  volta a perguntar. Nas duas passadas de verificação da `0.24.0` os agentes já faziam isso por conta
  própria, contrariando o roteiro — mas liam `~/.claude/plugins/cache/`, que guarda plugin
  desabilitado; o filtro de escopo existe porque, sem ele, o Superpowers aparecia cinco vezes na
  máquina onde isto foi escrito, quatro de escopo `project` em outros diretórios
  (`claude plugin list --json | jq -r '.[] | select(.enabled) | .id' | grep -c '^superpowers@'`).
- **O mapa do método não cai mais na tela no fim do setup.** O passo 2 de "Ao terminar" manda invocar
  `/aicf:workflow-demanda` pela ferramenta Skill e proíbe `cat`/`Read` do `SKILL.md`, que nas duas
  passadas despejou 167 linhas (`git show 3b51450:skills/workflow-demanda/SKILL.md | wc -l`).
- **O default da mídia vai primeiro na lista do `AskUserQuestion`** — arquivo, salvo tracker do Matt
  apontando para o GitHub. Numa das passadas, num diretório `teste-aicf-issues`, issues saiu primeiro.
- **Mídia e padrões de engenharia podem ir na mesma chamada de `AskUserQuestion`**, a critério do
  agente; o roteiro descrevia duas.

## 0.27.0 — 2026-09-23

- **Os dois READMEs abrem com um banner da marca.** `docs/assets/banner.png` e `banner.en.png`, de
  1200×190, com o logo do AI Coding Flow, o nome e uma linha de descrição. O fundo escuro é próprio,
  então a faixa lê igual no tema claro e no escuro do GitHub, sem precisar de duas versões por tema.
  É o mesmo caminho do [openspec](https://github.com/Fission-AI/OpenSpec) (1128×191) e do
  [task-master](https://github.com/eyaltoledano/claude-task-master) (800×201); o
  [Matt Pocock](https://github.com/mattpocock/skills) usa duas versões por `prefers-color-scheme`,
  que aqui não foi preciso.
- **O fundo foi gerado por IA e o logo e o texto entraram por cima.** Gerador de imagem não
  reproduz logo fiel nem tipografia legível, então a IA fez só a textura e a onda laranja; o PNG
  oficial do logo e as duas linhas de texto foram compostos com ImageMagick. A cor `#F95C28` saiu do
  próprio logo
  (`convert logo.png -resize 50x50! -colors 5 -format %c histogram:info: | sort -rn | head -2`).
- **O título perdeu o travessão e passou a ser `# AI Coding Flow Skills`** nos dois arquivos
  (`grep -c '^# .*—' README.md README.en.md` devolve 0). Nenhum dos três repositórios de referência
  usa travessão no título. A string `aicf` continua visível na seção de instalação e em todos os
  nomes de comando.
- **O diagrama das camadas desceu para a seção "O problema que isso resolve"**, onde ilustra as três
  perguntas que abrem a seção. A primeira tela ficou com uma imagem só, e o argumento continua
  começando acima da dobra
  (`sed -n '1,/^## Instalação/p' README.md | grep -c hero` devolve 0).
- **O `hero.svg` ganhou versão em inglês**, `docs/assets/hero.en.svg`, usada pelo `README.en.md`:
  `grep -c 'Governança' docs/assets/hero.en.svg` devolve 0 e `grep -c 'Governance'` devolve 2.
- **Os PNG ficaram em 109 KB e 111 KB** (`wc -c < docs/assets/banner.png`), depois do `pngquant`. A
  quantização do ImageMagick com 192 cores chegava a 56 KB mas fazia banding visível no gradiente
  escuro.
- `.tmp/` entrou no `.gitignore`, porque é onde a skill de geração de imagem trabalha.

## 0.26.0 — 2026-09-23

Reescrita da prosa dos dois READMEs. Nada mudou nas skills, nos comandos ou na estrutura de seções
(`diff <(grep '^## ' README.md) <(git show v0.25.0:README.md | grep '^## ')` não mostra diferença).

- **O estilo elaborado saiu.** O usuário apontou que o texto tentava soar inteligente e por isso
  parecia gerado por IA. Saíram as frases de efeito ("Porque não é a mesma pergunta"), as metáforas
  ("o plano vive na sessão e morre com ela"), as palavras abstratas no lugar da descrição ("elas
  param no esforço"), o "não é X, é Y" e as conclusões dramáticas de fim de parágrafo ("não sobra
  índice para envelhecer"). Conferir:
  `grep -cF 'param no esforço' README.md` e os outros trechos, todos em 0.
- **O travessão de aparte zerou nos dois arquivos**, de 18 no `README.md` e 20 no `README.en.md`
  (`grep -v '^- \|^<summary\|^# \|^|' README.md | grep -o '—' | wc -l`, contra o mesmo comando em
  `git show v0.25.0:README.md`). Os travessões que sobram separam termo e definição em item de
  lista, que é convenção de markdown.
- **A tese deixou de ser repetida.** "O aicf é a camada de governança acima dos métodos de
  implementação" aparecia quatro vezes com formulações diferentes, e agora aparece uma:
  `grep -c 'camada' README.md` devolve 1, e `grep -c 'layer' README.en.md` também.
- **Parágrafo com quatro ideias virou três parágrafos.** O passo 1 de "Começando um projeto novo"
  é o caso maior. O texto encolheu 8% em palavras, de 2336 para 2152 no `README.md` e de 2468 para
  2224 no `README.en.md` (`wc -w`), e cresceu em linhas, porque as frases se separaram.
- **Duas listas em prosa viraram tabela.** A comparação entre modo arquivo e modo issue estava
  escrita como "Arquivo: a, b, c. Issue: d, e, f", e agora é uma tabela de seis linhas.
- **Nenhum fato técnico saiu.** Continuam no arquivo o `.out-of-scope/` do Matt Pocock, o
  `wayfinder`, os 72 comandos `/gsd-*` do GSD Core, o `uv` obrigatório do BMAD, as quatro opções de
  tracker do setup do Matt e o link do [ADR 0001](docs/adr/0001-fronteira-de-fase.md).

## 0.25.0 — 2026-09-22

- **A primeira tela dos dois READMEs passa a carregar o argumento.** Onde havia a frase "Vinte
  specs bem escritas não respondem onde o projeto está" e dois parágrafos de 124 palavras
  (`git show cc28b60:README.md | sed -n 5,9p | wc -w`), entram um diagrama, uma frase com os três
  nomes que o leitor provavelmente já usa e as três perguntas que nenhum deles responde. O
  argumento saiu da linha 43 (`git show cc28b60:README.md | grep -n '^## O problema'`) para a
  linha 9 (`grep -n 'Onde o projeto está?\*\*' README.md`), antes da instalação.
- **`docs/assets/hero.svg` é desenhado à mão, não gerado.** Uma faixa "Governança" em cima, três
  caixas — aicf, Superpowers, Matt Pocock — embaixo, e uma linha de cada uma subindo até a faixa.
  Tem fundo próprio, para ler igual no tema claro e no escuro do GitHub, e nenhum recurso externo:
  `grep -c '<script\|<foreignObject\|@import' docs/assets/hero.svg` devolve 0 e
  `grep -o 'https\?://[^"]*' docs/assets/hero.svg | sort -u` devolve só
  `http://www.w3.org/2000/svg`, o namespace que o navegador exige para desenhar o arquivo.
- **A seção "O problema que isso resolve" caiu de 198 para 113 palavras**
  (`awk '/^## O problema/,/^## Começando/' README.md | head -n -1 | wc -w`, contra o mesmo
  comando em `git show cc28b60:README.md`). Cada subseção ficou só com o
  parágrafo que diz qual skill resolve e como; o parágrafo da dor saiu, porque agora está no topo.
  Os títulos viraram as três perguntas, na mesma ordem dos bullets
  (`grep -n '^### ' README.md | sed -n 1,3p`).
- **Dois bullets do topo saíram mais apertados do que a spec os escrevera, e pelo motivo de
  sempre.** O rascunho dizia que o motivo de uma recusa "não fica escrito em lugar nenhum" e que o
  que mudou no caminho "só fica registrado se alguém escrever no fim" — as duas frases erram sobre
  ferramenta de terceiro. O `triage` do Matt grava `.out-of-scope/<conceito>.md`, "Institutional
  memory: why a feature was rejected" (`sed -n 1,6p $R/skills/skills/engineering/triage/OUT-OF-SCOPE.md`),
  e o `converge` do spec-kit acrescenta as lacunas em `tasks.md` sozinho. O que os três de fato não
  têm é registro **por produto**, e spec e plano não são atualizados por ninguém — o `converge` tem
  escrito que não pode tocar neles: "MUST NOT: modify `spec.md` or `plan.md` in any way"
  (`grep -n 'modify .spec.md. or .plan.md.' $R/spec-kit/templates/commands/converge.md`). Os três
  repositórios foram clonados nos shas de
  [governanca-nos-frameworks-vizinhos.md](docs/referencias/governanca-nos-frameworks-vizinhos.md)
  e os comandos rodados antes de as frases entrarem no arquivo.

## 0.24.0 — 2026-09-21

- **O `/aicf:setup` entrega as duas branches.** O primeiro commit cai em `main`, e o último passo
  antes do fechamento cria a `develop` e deixa você nela — que é onde a primeira demanda vai
  commitar. É a correção do que a `0.23.1` tinha resolvido pelo outro lado: lá o template deixou de
  descrever `develop`/`main` porque o repositório tinha uma branch só; aqui o repositório passa a
  ter as duas, e o template volta a descrevê-las. **Quem montou a governança na `0.23.x` cria a
  branch na mão:**
  ```
  git branch develop && git switch develop
  git push -u origin develop   # se o projeto tem remoto
  ```
- **A ordem dos passos importa de novo, e pelo mesmo tipo de motivo da `0.23.0`.** A `develop` nasce
  **depois** do `gh repo create --push`: o comando roda com `main` ativa, então é `main` que sobe
  primeiro e fica sendo o default do repositório no GitHub — produção como default, que é o que o
  fluxo pede. Criada antes, a `develop` subiria primeiro e viraria o default remoto, e desfazer isso
  é mexer na configuração do repositório em vez de rodar um comando. A sequência foi conferida
  contra um remoto local: depois de a `develop` subir, `git symbolic-ref HEAD` no remoto continua em
  `refs/heads/main`.
- Os dois READMEs e a descrição do comando dizem o que ele entrega.

## 0.23.1 — 2026-09-20

Três correções nos templates que o `/aicf:setup` copia, achadas na primeira passada da `0.23.0` num
diretório novo. O roteiro rodou certo; quem errava era o que ele copiava.

- **A linha das coleções de skills parava de duplicar.** O template trazia
  `nenhuma. _(Superpowers, Matt Pocock — …)_`, e o parêntese usava como exemplo exatamente os nomes
  que substituiriam o `nenhuma` ao lado: detectadas as duas coleções, o `CLAUDE.md` nascia com
  `Superpowers, Matt Pocock. _(Superpowers, Matt Pocock — …)_`. O valor virou placeholder e o
  parêntese deixou de citar nomes.
- **O template deixa de mandar `develop` num repositório que nasceu com `main`.** O `git init` que a
  `0.23.0` introduziu cria uma branch só, e o `CLAUDE.md` gerado descrevia um fluxo de duas. Passa a
  descrever `main` como única branch, com a linha que diz o que ajustar para ter outra coisa. O
  sintoma só existe desde a `0.23.0` — antes não havia repositório para contradizer.
- **O roadmap deixa de nascer com um item já feito.** `Repositório, branch de trabalho e CI mínimo`
  virou `Repositório no GitHub e CI mínimo`: o repositório local o setup acabou de criar, e o remoto
  é justamente o que ele não cria no modo arquivo.

## 0.23.0 — 2026-09-20

- **O `/aicf:setup` passa a inicializar o repositório git.** Antes ele montava a governança inteira
  num diretório sem `.git` sem dizer uma palavra — `git init` não aparecia na skill, e `git ` só
  conferia estado alheio. O método assume versionamento em toda parte (a demanda muda de estado por
  `git mv`, o relatório vive no histórico), então a estrutura nascia num lugar onde ela não
  funciona, e o usuário só descobria no primeiro fechamento. Aconteceu nos dois diretórios de teste
  de 2026-09-20. Agora, antes da pergunta da mídia, o setup confere o `.git`, explica em uma linha
  por que o método depende dele, e roda `git init` com o sim do usuário.
- **O setup deixa tudo no primeiro commit**, nos dois modos — sem ele o `.gitkeep` não segura pasta
  nenhuma. **Por caminhos nomeados, nunca `git add -A`:** num diretório que já tem código não
  commitado, o `-A` varreria um `.env` que ainda não tem `.gitignore` para segurá-lo.
- **O modo issue deixa de ser escondido e passa a ser habilitado.** A regra antiga conferia
  `gh auth status` e `git remote -v` e, faltando qualquer coisa, oferecia só arquivo — inclusive no
  caso em que o que faltava era o repositório no GitHub, que o setup sabe criar. No lugar dela, uma
  tabela de cinco estados: `gh` ausente e `gh` deslogado deixam de ser indistinguíveis, "autenticado
  sem repositório" vira o caso que o setup resolve com `gh repo create --source=. --push`, e a opção
  só some nos dois estados que ele de fato não resolve. `gh auth login` é **conduzido**, não
  executado: é interativo, e o agente não completa esse fluxo sozinho.
- **A criação do remoto vem depois do commit, e a skill fixa essa ordem.** O `--push` empurra
  commits locais, e o `gh` confere isso antes de chamar a API: sem commit nenhum ele sai com 1 e
  ``--push` enabled but no commits found`` — sem criar repositório nenhum
  (`git init && GH_TOKEN=invalido gh repo create <nome> --private --source=. --push` reproduz: o
  token inválido nunca chega a ser usado). Nada quebra pela metade, mas o onboarding para com um
  erro. Fora dessa ordem — organização, SSH, Enterprise, escopo de token, nome em uso — a skill
  autoriza o agente a pesquisar, e não copia a documentação do `gh` para dentro de si, que
  envelheceria ali enquanto `gh repo create --help` está sempre atual.
- **A apresentação para de prometer "entre cinco e sete perguntas".** Os ramos têm tamanhos
  diferentes e o modo issue com repositório a criar passa de qualquer faixa; a promessa vira
  qualitativa.
- **A descrição do `/aicf:setup` nos dois READMEs acompanha** — ela listava o que o comando monta
  sem `git init`, sem commit e sem criação de repositório.
- **`gh label create` com label existente sai com 1, e não com aviso.** O `midia-issues.md` dizia o
  contrário desde que a receita nasceu; quem conferisse o exit code, ou rodasse sob `set -e`, agiria
  errado. A idempotência é do `|| true`, que é da sequência, não do comando.

## 0.22.0 — 2026-09-20

- **As quatro pastas de demanda passam a ser irmãs.** `backlog/`, `intents/`, `specs/` e
  `concluidas/` ficam no mesmo nível sob `docs/projeto/` — antes, `intents/backlog/` e
  `specs/concluidas/` moravam um nível abaixo. O `git mv` do fechamento descia um nível, e todo
  link relativo que **saía** do arquivo movido passava a resolver errado, enquanto o ritual só
  ensinava o sentido contrário. O dano já tinha sido pago no commit `07cb4a9`; aqui quem pegou foi
  o `scripts/check_links.py`, e num projeto sem check de links o mesmo `git mv` quebra em silêncio.
  Achatado, o arquivo muda de pasta sem mudar de profundidade. A decisão e o descarte da
  alternativa do Matt Pocock (estado como campo no corpo) estão no
  [ADR 0006](docs/adr/0006-o-layout-das-demandas-e-achatado.md).
  **Migração de quem já instalou:**
  ```
  git mv docs/projeto/specs/concluidas docs/projeto/concluidas
  git mv docs/projeto/intents/backlog  docs/projeto/backlog
  grep -rn 'specs/concluidas\|intents/backlog' --include='*.md' .
  ```
  O `grep` lista o que falta ajustar. Os links **de dentro** das pastas movidas também mudam de
  base, e o `grep` não os enxerga: são 33 aqui
  (`grep -rno '](\.\./[^)]*)' docs/projeto/backlog/*.md docs/projeto/concluidas/*.md | wc -l`), e a
  conta deles não é uniforme — de `concluidas/X.md`, `../../../adr/` vira `../../adr/`, mas
  `../<irmã-de-specs>.md` vira `../specs/<irmã>.md`. Projeto que não migrar continua funcionando —
  o plugin é instrução, não código, e as skills falarão de uma pasta que lá tem outro nome.
- **A referência entre demandas passa a ser sempre `[título](../<pasta>/<nome>.md)`**, inclusive
  para arquivo da mesma pasta. É essa forma que sobrevive ao `git mv`: link para irmão escrito como
  `[título](<nome>.md)` quebra, porque a pasta de origem deixa de conter o alvo. A regra está na
  tabela do `midia-arquivo.md`.
- **O parágrafo "Mover quebra link" encolheu em vez de crescer.** Passa a falar de um sentido só —
  quem aponta para o arquivo movido —, e diz por que o outro não precisa de comando. O passo 2 do
  `fechar-demanda` deixa de repetir o `grep` inline e aponta para a receita da mídia.
- **O `criar-spec` ganha a correção que nunca teve.** O `git mv` de `intents/` para `specs/` não
  quebra link de saída, mas quebra quem apontava para `intents/<nome>.md`, e a skill não mandava
  corrigir nada. Agora manda, pela mesma receita.
- **O `/aicf:setup` cria as quatro pastas no mesmo nível**, cada uma com seu `.gitkeep`. A tabela
  "O que criar" e a árvore acompanham.

## 0.21.0 — 2026-09-20

- **A comparação do README para de errar sobre o tracker do Matt Pocock.** Os três lugares que
  diziam "GitHub, Linear ou markdown local" — `README.md`, `README.en.md` e a própria regra do
  `CLAUDE.md` que manda conferir afirmação sobre ferramenta de terceiro — passam a dizer GitHub,
  GitLab ou markdown local, e outro tracker descrito em prosa. Linear não é opção do setup dele:
  entra como exemplo dentro de "Other (Jira, Linear, etc.)", que o usuário preenche em texto livre
  (`sed -n 44,47p $R/skills/skills/engineering/setup-matt-pocock-skills/SKILL.md`). A frase errada
  tinha sido escrita justamente para corrigir outro erro na mesma seção, em 2026-09-18.
- **Três frases da seção "Por que este" ganham a nuance que faltava.** "Nada pede que sejam
  revistos contra o que saiu" virou "o código é revisto contra o plano durante a execução, mas o
  plano e a spec ficam como foram escritos": o `subagent-driven-development` faz "task review (spec
  compliance + code quality) after each"
  (`sed -n 8p $R/superpowers/skills/subagent-driven-development/SKILL.md`); o que não acontece é o
  documento ser atualizado, e a issue [obra/superpowers#1075](https://github.com/obra/superpowers/issues/1075)
  segue aberta (`gh issue view 1075 -R obra/superpowers --json state`). "O Superpowers grava spec e
  plano em arquivo" ganhou "no caminho _architectural_" — nos caminhos _bounded_ e _spike_ é "No
  spec file, no implementation plan document"
  (`grep -n 'No spec file' $R/superpowers/skills/brainstorming/SKILL.md`). E o absoluto "nenhuma das
  duas tem o documento ... com o que ficou fora por decisão" ganhou a ressalva do Matt, que guarda o
  pedido recusado em `.out-of-scope/<conceito>.md`
  (`sed -n 1,10p $R/skills/skills/engineering/triage/OUT-OF-SCOPE.md`).
- **A seção passa a responder "por que não o GSD?".** GSD Core e BMAD têm os quatro critérios da
  governança do aicf, em forma quase idêntica, e o README só comparava com Superpowers e Matt. O
  parágrafo novo — único acréscimo da demanda; o resto é substituição — diz que a camada deles vem
  grudada num loop de execução próprio (72 comandos, `ls $R/gsd-core/commands/gsd | wc -l`; 30
  skills e `uv` obrigatório, `ls $R/bmad-method/skills | wc -l` e `sed -n 18,19p $R/bmad-method/README.md`),
  e que é esse loop que o aicf deixa de fora por decisão
  ([ADR 0001](docs/adr/0001-fronteira-de-fase.md)). O título dos dois READMEs passa a cobrir os
  quatro.
- **O bullet do planejamento macro para de ignorar o `wayfinder` do Matt.** Ele dizia que só o
  `brainstorming` trata pedido grande demais para uma spec, e que registro de ideia ainda não
  madura é do aicf; o `wayfinder` mapeia "a huge chunk of work (more than one agent session can
  hold)" e tem `## Not yet specified` para a ideia que ainda não dá para ticketar
  (`sed -n 1,8p $R/skills/skills/engineering/wayfinder/SKILL.md`). O recorte que torna a frase
  verdadeira é **esforço × projeto**: o mapa é de um esforço, acaba com ele
  (`sed -n 13p`), e o que ficou fora volta "as a fresh effort, not a resumption" (`sed -n 99p`) —
  nada liga um mapa ao seguinte
  (`grep -nic 'across efforts\|between efforts\|multiple maps\|previous map'` devolve `0`). O
  parágrafo de abertura da seção também parou de dizer que as duas coleções "começam na ideia já
  formulada", e o `wayfinder` entrou na lista de comandos vizinhos. Achado na revisão de código do
  fechamento da demanda acima, não na spec dela.
- **A fonte de tudo isto é a pesquisa** [governança macro nos frameworks vizinhos](docs/referencias/governanca-nos-frameworks-vizinhos.md),
  de 2026-09-19, que lê sete frameworks em fonte primária com sha e comando por afirmação. Os shas
  reconferidos nesta demanda: `obra/superpowers` `5bf4e78`, `mattpocock/skills` `c55ee46`,
  `open-gsd/gsd-core` `6dcc042`, `bmad-code-org/bmad-method` `f033e70`.

## 0.20.0 — 2026-09-19

- **A referência de mídia vira um arquivo por mídia.** `midia.md` trazia as duas receitas lado a
  lado, e a mídia é escolhida uma vez no setup: quem abria a referência no modo arquivo carregava
  5.666 bytes de seções que só existem para issue, num arquivo de 12.747. Agora são
  `references/midia-arquivo.md` (1.585 bytes, `wc -c < skills/workflow-demanda/references/midia-arquivo.md`)
  e `references/midia-issues.md`; o que é comum às duas — a linha de configuração, os quatro
  estados, "um item, um lugar", a divergência com o tracker do Matt — fica só no
  `/aicf:workflow-demanda`, que já tinha a configuração e os estados e agora ganha a divergência. As medições que provaram os dois comportamentos do
  `gh` saem da referência: são evidência para quem mantém o plugin, e já estão na entrada da
  `0.17.0` deste arquivo. O [ADR 0004](docs/adr/0004-midia-do-registro-e-config-propria.md) fica de
  pé — config na linha do `CLAUDE.md`, skills neutras, comando concreto num lugar só por mídia —;
  onde ele diz que uma terceira mídia entra como coluna nova, entra como arquivo novo.
- **As skills apontam, em vez de repetir.** O parágrafo de mídia que `criar-spec`,
  `implementar-spec` e `fechar-demanda` carregavam quase idêntico vira duas frases: qual arquivo
  seguir, e o aviso de divergência com `docs/agents/issue-tracker.md`. O aviso continua dentro das
  três de propósito — a revisão da `0.17.0` mostrou que no modo arquivo a referência não é aberta;
  só a justificativa dele mudou para o `workflow-demanda`. O conjunto das skills e referências cai
  de 60.080 bytes no `745d9a0` para 56.556
  (`wc -c skills/*/SKILL.md skills/workflow-demanda/references/*.md | tail -1`; para o valor antigo,
  o mesmo `wc` num checkout de `745d9a0`).
- **Três casos ganham operador.** Pular a entrevista era legítimo no `workflow-demanda` e nenhuma
  skill o executava: o passo 1 do `implementar-spec` passa a virar spec um intent que o usuário
  mandou implementar sem entrevista, com `entrevista: nenhuma`. No `/aicf:setup`, as perguntas
  sobre gerenciador de senhas e fonte de documentação só acontecem se os padrões de engenharia vão
  para algum lugar — quem escolheu "nenhum dos dois" não tinha onde guardar as respostas. E a
  apresentação prometia "cerca de seis" perguntas, que eram sete; agora diz "entre cinco e sete".
- **Três trechos voltam para perto do que explicam.** Em `criar-spec`, a lista das cinco seções da
  spec abre a seção "A spec", e o material de mídia e de estado desce para "Onde ela mora". Em
  `setup`, o parágrafo de cópia dos templates fica logo abaixo da tabela de templates, em três
  frases, e não mais depois da subseção dos labels. Em `implementar-spec`, a linha solta sobre plan
  mode sai do topo e entra no ramo `aicf-plan` do passo 3, onde o plan mode se decide.

## 0.19.0 — 2026-09-19

- **O repositório ganha verificação, e o GitHub a roda depois do push.** `./scripts/check.sh` é o
  comando único que a regra *"antes de commitar, rodar no projeto inteiro"* passa a ter aqui, e o
  `.github/workflows/ci.yml` executa **esse mesmo script** — o YAML não repete comando nenhum. São
  três checks: link relativo de markdown que aponta para arquivo inexistente (53 conferidos, 0
  quebrados no commit desta versão — `python3 scripts/check_links.py`), `claude plugin validate
  --strict` nos manifestos de `.claude-plugin/` e no frontmatter das skills, e a versão do
  `plugin.json` sendo a entrada do topo do changelog. A falta tem dano
  medido: oito links quebrados em duas demandas (2026-09-14 e 2026-09-18), achados só porque alguém
  lembrou de rodar o `grep` do passo 2 do ritual.
- **O check de links não enxerga código, e ignora `skills/setup/templates/**`.** Link de exemplo
  dentro de bloco cercado ou de crase é ilustração, não link — num repositório que existe para
  ensinar a escrever markdown com link relativo, conferi-lo deixaria o check vermelho por um
  não-defeito. Nos templates o link fala do projeto que vai receber a cópia: sem essa exclusão o
  check nasceria com 6 falsos positivos, e check que nasce vermelho não é lido. O ponto cego —
  link quebrado dentro de um template passa batido — encerra quando um chegar ao projeto de um
  usuário.
- **A entrada do `CHANGELOG.md` passa a subir junto com o bump da versão**, e não mais no commit de
  fechamento. O check as confere em par: separá-las deixaria o CI vermelho em todo commit de
  release, que é exatamente a hora em que o check é rodado. O commit de fechamento ainda ajusta o
  texto da entrada com o que descobriu.
- **A linha `Repositório, branch de trabalho e CI mínimo` sai do `ROADMAP.md`** — quem tem arquivo
  não tem linha. Ela nunca foi decidida: era o item de exemplo do template, copiado junto quando o
  roadmap nasceu (`git show a6276e7 -- docs/projeto/ROADMAP.md skills/setup/templates/roadmap.md`).

## 0.18.0 — 2026-09-18

- **O `README.md` se reorganiza por quem chega, e não por assunto.** O público do aicf é aluno,
  parceiro e indicado: entra pelo GitHub, lê o README e só entende de verdade rodando o
  `/aicf:setup`. O arquivo estava escrito para quem já sabe o que é isso — um quarto do texto era
  comparação com Superpowers e Matt Pocock, citando `brainstorming`, `grill-with-docs` e
  `to-tickets` como se fossem óbvios, antes de qualquer "como eu começo". Agora a abertura é o
  problema que o método resolve, vem um diagrama Mermaid do ciclo, e cada um dos três problemas
  termina na skill que o corrige. O que é para quem já usa **dobra em `<details>`, não muda de
  arquivo**. Texto visível: 105 linhas, contra 115 antes
  (`awk '/^<details/{d=1} /^<\/details>/{d=0;next} !d' README.md | wc -l`).
- **Não haverá `MANUAL.md`, e isso virou decisão escrita.** O manual em runtime já existe e se
  chama `/aicf:workflow-demanda`; um terceiro arquivo com o mesmo conteúdo seria a cópia que
  envelhece sem nada que a cutuque, que é o que este repositório já pagou para aprender duas vezes.
  O [ADR 0005](docs/adr/0005-a-documentacao-humana-e-um-arquivo-so.md) registra o porquê, o que
  fica de fora e o que reverter custaria. O desenho vem do repositório do Matt Pocock, que cabe num
  README de 231 linhas organizado por modo de falha do leitor; o `spec-kit` do GitHub é o
  contraexemplo, e separou em site inteiro porque tem dezenas de páginas. São seis skills aqui.
- **A tabela de skills troca de eixo: quem pode chamar.** Das seis, duas só existem quando você as
  digita (`setup`, `criar-prd`); as outras quatro você digita **ou** o agente alcança sozinho. O
  eixo antigo — invocável × não-invocável — tinha deixado de fechar na `0.17.0`, quando
  `/aicf:criar-spec #12` e `/aicf:fechar-demanda #12` ganharam forma digitável e passaram a estar
  dos dois lados. O eixo novo é o do repositório do Matt e acomoda as duas sem categoria nova,
  porque separa quem **pode** chamar, não quem costuma.
- **Duas afirmações erradas sobre ferramenta de terceiro, as duas na mesma seção.** (1) *"o Matt
  publica spec e tickets no issue tracker"* — o `setup-matt-pocock-skills` oferece GitHub Issues,
  Linear ou markdown local em `.scratch/<feature>/`, este recomendado por ele para projeto solo e
  repositório sem remote. A frase piorou na `0.17.0`: agora que o aicf também pergunta arquivo ou
  issue, ela anunciava uma diferença que não existe em nenhum dos dois lados. (2) *"o Superpowers
  apaga a pasta de trabalho"* — ele remove a **worktree**, e só quando foi ele quem a criou e em
  duas das quatro opções; plano e design doc ficam commitados em `docs/superpowers/`, com o
  `brainstorming` mandando "save ... and commit". Vale nas versões 5.0.0 e 6.1.1. O contraste real
  é outro e mais forte: `grep -rliE "diverge|what actually shipped|retrospective|final report"
  skills/*/SKILL.md` no Superpowers 6.1.1 não devolve arquivo nenhum — o registro deles é escrito
  **antes** de executar e nada pede que seja revisto contra o que saiu.
- **O substituto que o intent propunha também não passou no teste.** Ele sugeria *"o tracker dele é
  descartável por declaração dele"*; a declaração não existe —
  `grep -rniE "throwaway|disposable|ephemeral"` nas skills dele devolve só o `wizard` falando de si
  mesmo e o `ask-matt` falando do contexto da sessão. O nome `.scratch/` sugere descarte, nenhuma
  skill declara. Virou regra no `CLAUDE.md`: **afirmação sobre ferramenta de terceiro carrega o
  comando que a confere, no texto que a propõe.** Errar sobre o próprio repositório é barato;
  errar sobre a ferramenta do vizinho derruba o crédito da comparação inteira.
- **O `/aicf:setup` se apresenta antes da primeira pergunta.** Ele abria em "1. Nome do projeto", e
  quem rodava pela primeira vez respondia antes de saber o que estava sendo montado. Agora vêm três
  a cinco linhas — o que vai ser montado, que são cerca de seis perguntas, e que nada é criado
  antes de confirmar — e nada além disso, porque abrir com três parágrafos sobre governança seria o
  mesmo muro em lugar novo.
- **E se despede apresentando o método, não um ponteiro.** O fim tinha quatro passos, todos
  apontando para outras skills. Agora são cinco, e o segundo manda **carregar o
  `/aicf:workflow-demanda` e contar o que ele diz em linguagem comum**, com as quatro fases em uma
  frase cada e um exemplo concreto de primeira demanda usando o nome real do projeto e a mídia que
  o usuário acabou de escolher. O roteiro mora na skill; o texto se compõe na hora, da fonte da
  verdade — um mecanismo, não dois.
- **O `README.en.md` acompanha inteiro**, seção por seção (`grep -c '^## ' README.md README.en.md`
  devolve 6 nos dois). Encolher o inglês para um stub foi considerado e recusado na entrevista: o
  custo de manter os dois em dia é aceito.

## 0.17.0 — 2026-09-17

- **A mídia do registro vira escolha do projeto: arquivos ou issues do GitHub.** O aicf assumia
  arquivo em toda skill, e quem preferia issue tracker customizava por fora, sem suporte e sem
  documentação — o último trilho único de um método que já oferece três caminhos de entrevista e
  quatro de implementação. Agora a demanda pode nascer e morrer como issue, e a governança não muda:
  as quatro fases, o ritual de fechamento e a linha `Processo` são as mesmas nos dois modos. A
  configuração é **uma linha do `CLAUDE.md`**, ao lado da que já declara as coleções instaladas —
  nenhum mecanismo novo, porque o arquivo já carrega inteiro em toda sessão. O desenho vem do
  conjunto do Matt Pocock, que já provou em produção que a mídia cabe numa resposta de setup lida em
  runtime; o [ADR 0004](docs/adr/0004-midia-do-registro-e-config-propria.md) registra por que o aicf
  lê o `docs/agents/issue-tracker.md` dele, mas não depende.
- **Nada quebra em projeto que já usa o plugin: linha ausente significa arquivo.** Não há migração e
  não haverá skill de migração — trocar a mídia vale do ponto em diante, o que está em arquivo fica
  onde está, e demanda nova nasce na mídia nova. Código para um evento que acontece no máximo uma vez
  por projeto não se paga.
- **As cinco skills ficam neutras de mídia; o comando concreto mora num lugar só.**
  `skills/workflow-demanda/references/midia.md` (221 linhas,
  `wc -l < skills/workflow-demanda/references/midia.md`) traz as duas receitas lado a lado, operação
  por operação. Uma terceira mídia no futuro acrescenta coluna em vez de espalhar condicional por
  quatro arquivos. É a primeira pasta `references/` do plugin.
- **Seis gavetas viram quatro estados.** No modo issue, "Próximas" e `intents/` deixam de se
  distinguir — a diferença entre elas era o custo de criar arquivo, que a issue não tem. Sobram três
  labels exclusivos (`aicf:backlog`, `aicf:intent`, `aicf:spec`) mais a issue fechada, e **uma
  demanda é uma issue só, do nascimento ao fechamento**: o label troca, o número não. Por isso não
  existe `ROADMAP.md` no modo issue, e o critério *certeza, não urgência* que ele explicava passa a
  viver na descrição do label `aicf:backlog` — que tem limite de 100 caracteres.
- **O `/aicf:setup` cria os labels, e não deixa isso para a primeira demanda.** `gh issue create
  --label` com label inexistente falha em vez de criar; é a reclamação mais repetida sobre setups
  que só gravam o mapeamento. Criação idempotente, com `|| true`. O setup também confere
  `gh auth status` e o remote **antes** de oferecer issues: deixar o usuário escolher um caminho que
  falha no primeiro comando é pior que não oferecer.
- **`/aicf:criar-spec #12` e `/aicf:fechar-demanda #12` adotam uma issue que já existe**, em vez de
  abrir outra. Sem isso, quem entrevista pelo `to-spec` do Matt — que cria issue nova e não edita a
  existente — terminaria com duas issues para a mesma demanda, e a issue crua de um contribuidor
  viraria duplicata em vez de virar a spec no lugar onde nasceu.
- **Mídia issue com `gh` indisponível é parada, não fallback.** A skill mostra o erro e para. Gravar
  em `docs/projeto/` "só desta vez" é como um repositório acaba com governança em duas mídias sem
  ninguém ter escolhido isso.
- **Dois comportamentos do `gh` medidos antes de entrarem no doc.** (1) `--label` repetido filtra por
  **todos** os labels, não por qualquer um: com uma issue de cada label, os três flags juntos
  devolvem 0 e `--search "label:aicf:backlog,aicf:intent,aicf:spec"` devolve 3. Reproduz em
  repositório público, sem depender de nada nosso:
  `gh issue list --repo denoland/deno --state open --label node:http --label node:sqlite --json number -q length`
  devolve 0, e a forma `--search` equivalente devolve 6, que é 2 + 4. (2) **O índice de label atrasa
  depois de um `edit`** — 4 defasagens em 6 rodadas alternando o label da mesma issue. A consulta
  devolve o estado anterior à troca enquanto a coluna exibida mostra o atual, o que produz uma linha
  aparentemente impossível. Troca de estado se confirma com `gh issue view`, que lê a issue direto.
- **Oito achados de revisão de código, todos procedentes, corrigidos antes do release.** Os dois
  graves não eram erro de escrita, e sim de alcance — instrução certa, num lugar por onde não passa
  quem precisa dela. O template do `CLAUDE.md` trazia a linha de mídia com o valor do modo arquivo
  escrito por extenso e sem marcador de preenchimento, cem linhas depois da pergunta que decide o
  valor: setup em modo issue criaria os labels e copiaria a linha dizendo "arquivos". E o aviso de
  divergência com o tracker do Matt vivia só no `midia.md`, que no modo arquivo nenhuma skill tem
  motivo para abrir — era falha declarada da própria Verificação da spec. A lição virou regra em
  [`.claude/rules/templates.md`](.claude/rules/templates.md), que carrega só ao tocar
  `skills/setup/templates/**`.
- **O template de `README.md` ganhou um bloco por mídia.** O README gerado listava `ROADMAP.md`,
  `intents/` e `specs/` na tabela "Onde ficam as coisas" — três links mortos em todo projeto novo
  que escolhesse issues. Achado pela varredura de links do fechamento, depois da revisão.
- **`/aicf:criar-prd` ganhou um qualificador, embora a spec o pusesse fora de escopo.** O passo 2
  dele mandava tirar do PRD o primeiro `ROADMAP.md` — arquivo que não existe no modo issue. A skill
  não foi reestruturada; a redação fica para a demanda da entrada de quem chega.
- **Os READMEs registram que a escolha existe, e só.** A reestruturação dos dois é da demanda
  [a entrada de quem chega](docs/projeto/concluidas/a-entrada-de-quem-chega.md), que os toca inteiros.

## 0.16.0 — 2026-09-14

- **O índice derivado sai do método: um item, um lugar.** O `CHECKLIST.md` tinha três seções
  espelhando três pastas, e toda demanda existia duas vezes — arquivo na pasta, linha na seção. O
  método defendia a duplicação como detecção de erro, e o argumento estava invertido: o
  [ADR 0002](docs/adr/0002-conferencia-do-indice-por-inclusao.md) decidiu que a conferência corre
  **num sentido só**, o que não é partida dobrada — é a declaração formal de que a pasta é a fonte e
  o checklist uma cópia mantida à mão. Cópia manual não detecta erro na fonte; ela fabrica uma
  classe de erro nova e depois gasta ritual achando o erro que criou. A regra que muda cabe em três
  palavras: onde se lia *"a linha vira ponteiro"*, agora **a linha sai** — enquanto a demanda não
  tem arquivo ela é uma linha no roadmap; quando vira arquivo, a pasta é o registro inteiro, e
  nunca as duas coisas. O índice que se perde volta por
  `head -qn1 docs/projeto/intents/*.md docs/projeto/specs/*.md docs/projeto/specs/concluidas/*.md | sed 's/^# //'`, gerado e sempre
  correto, com os títulos de verdade em vez dos slugs.
- **`CHECKLIST.md` → `ROADMAP.md`, com as duas seções que nunca tiveram pasta.** `Próximas` (o que
  já foi decidido e ainda não tem arquivo, onde entram as linhas que eram `Fundação`) e `Backlog`
  (o que ainda não é certeza). `Decidido`, `Em andamento` e `Entregue` não têm substituto porque não
  precisavam existir. O nome mudou de propósito: num arquivo chamado `CHECKLIST` alguém
  eventualmente recria uma seção `Entregue`, porque é o que checklists fazem. Arquivo próprio e não
  seção do `PRD.md`, por ritmo de escrita oposto — nos 44 commits até
  `ddc7477`, o último antes desta demanda, o checklist mudou 6 vezes e o PRD mudou 1, a de criação.
  Os três números reproduzem com `git log --oneline ddc7477 [-- <arquivo>] | wc -l`.
- **O `fechar-demanda` perde um passo inteiro e encolhe 15 linhas** — de 130 para 115
  (`wc -l < skills/fechar-demanda/SKILL.md`). O passo 3 (`- [x]`, mover a linha entre seções) morre:
  sem ponteiro não há o que marcar. O passo 5 vira 4 e cai de 16 para 4 linhas
  (`awk '/^4\. \*\*Fechar o que este ritual abriu/,/^$/' skills/fechar-demanda/SKILL.md | grep -c .`)
  — sai a conferência
  dos três pares, ficam as duas partes que nunca foram sobre o checklist: o ADR recém-criado entra
  como link no relatório da própria demanda, e a pergunta sobre item novo passa a olhar o roadmap.
  São cinco passos que viram quatro, em todo projeto que usa o plugin.
- **A demanda "a conferência do índice vira script" foi cancelada, não implementada.** Ela existia
  para transformar aquela comparação em código; sem duas fontes não há comparação, nem em prosa nem
  em script. O diagnóstico dela continua valendo em geral — *prosa que descreve operação sem
  julgamento é código disfarçado* —, mas aqui a resposta certa era remover a operação. Fica
  arquivada em `docs/projeto/specs/concluidas/` com o relatório do cancelamento.
- **Migração de projeto que já usa o plugin**, à mão e em três passos, porque uma skill de migração
  seria código novo para uma operação única por projeto: (1) conferir uma última vez que todo
  arquivo de `intents/`, `specs/` e `specs/concluidas/` tem linha no `CHECKLIST.md` — o que faltar
  não existe em lugar nenhum e precisa ser criado como arquivo; (2) copiar `Fundação` e `Backlog`
  para um `ROADMAP.md` novo, `Fundação` virando linhas de `Próximas`; (3) apagar o `CHECKLIST.md`.
  As seções `Decidido`, `Em andamento` e `Entregue` não migram — a pasta já as contém, e o histórico
  de entregas vive em `specs/concluidas/` e no `CHANGELOG.md` do projeto.

## 0.15.0 — 2026-09-09

- **ADR passa a ser artefato do `/domain-modeling` (Matt Pocock); a governança fica só com o gatilho.** O aicf tinha herdado o conceito de ADR por assimilação — os três critérios da tabela do passo 4 são cópia literal dos dele — e depois desenvolveu um formato próprio muito mais pesado: os dois ADRs deste repositório têm quatro seções e ~57 linhas cada (`wc -l docs/adr/*.md`), enquanto o `ADR-FORMAT.md` do Matt prescreve "an ADR can be a single paragraph" com Considered Options e Consequences como seções **opcionais**, usadas só quando a rejeição vale ser lembrada. A frase "podem sair de `/domain-modeling`, quando instalado" prometia uma delegação que nunca aconteceu na prática. Agora formato e numeração são dele, e sem ele instalado o mínimo basta — um parágrafo, imutável. O que a governança fornece é o momento de perguntar "esta demanda produziu decisão difícil de reverter?", que é barato e é o que o `domain-modeling` não cobre: ele é invocado ao modelar domínio, não a cada fechamento.
- **A pasta de conhecimento operacional ganha nome: `docs/referencias/`.** O `workflow-demanda` já dizia que doc descrevendo o mundo — configuração, ID externo, número de negócio, aprendizado — não entra em `docs/projeto/`, e parava em "a raiz de `docs/` basta até haver arquivo suficiente para uma pasta de domínio", deixando o destino por conta de cada projeto. Sem nome, o material acaba no `CLAUDE.md`, que carrega inteiro em toda sessão — foi o que aconteceu num projeto que consome estas skills, onde IDs de agregador e regras de variável de ambiente moram no arquivo mais caro do repositório. O nome casa com a palavra que a tabela do passo 4 já usava ("doc de referência"), então destino e pasta deixam de precisar de tradução. Criada preguiçosamente, como `docs/adr/` e `CONTEXT.md`.
- Nenhuma das duas mudanças cresce as skills: `fechar-demanda` e `workflow-demanda` seguem em 130 e 132 linhas (`wc -l skills/fechar-demanda/SKILL.md skills/workflow-demanda/SKILL.md`). A linha do ADR na tabela encolheu, e a justificativa que sobrava na delegação pagou o texto novo.

## 0.14.0 — 2026-09-09

- **O passo 5 do fechamento deixa de pedir julgamento e passa a enumerar.** Num projeto que consome estas skills, o checklist ficou desatualizado em três lugares e o agente não achou nenhum sozinho — nem no ritual, nem nas duas vezes em que o titular mandou conferir. A causa não era desatenção: *"está atualizado?"* devolve ao conferente a escolha do que conferir, e ele inventa uma lista de suspeitas nova a cada passada. Agora o passo nomeia três pares — `Decidido`↔`intents/`, `Em andamento`↔`specs/`, `Entregue`↔`specs/concluidas/` — e a conferência corre num sentido só: **todo arquivo da pasta tem linha na seção**. Cai junto a falta em que um item entregue foi **apagado** em vez de movido. O sentido importa: linha sem arquivo é legítima e comum — o primeiro checklist sai do PRD quase todo em linhas sem arquivo —, então o passo diz explicitamente para nunca apagar linha por não achar arquivo, e deixa `Fundação` e `Backlog` fora da enumeração por não terem pasta.
- **O passo 5 passa a olhar para o passo 4, que é quem cria o que o índice precisa listar.** A falta original era um ADR novo ausente do índice, e a raiz era textual: o passo 5 mandava conferir se "a execução" criou item, e "a execução" foi lida como a implementação — o código recém-escrito —, nunca como o passo que tinha acabado de rodar. Os dois passos não se falavam, embora o 4 exista justamente para produzir ADR, regra e doc de referência. Agora a saída dos passos 1 a 4 entra na conferência, e o ADR criado aparece como link no item de `Entregue` da demanda: um par a conferir no arquivo que o ritual já está editando, em vez de um segundo índice para sincronizar.
- **O `CHECKLIST.md` ganha a seção `Decidido`, o par que faltava existir.** `intents/` não era espelhado por seção nenhuma — `Em andamento` espelha `specs/`, e intent não-entrevistada não é "demanda ativa" pela definição escrita. Não era item esquecido: nada no índice apontava para a pasta, e demanda decidida ficava invisível para quem abria o checklist. Instrução que manda enumerar não tem o que enumerar se o par nunca foi declarado. As notas das três seções passam a dizer qual pasta cada uma espelha, e o `criar-spec` move a linha de `Decidido` para `Em andamento` junto com o `git mv` do arquivo.
- **Afirmação verificável passa a carregar o teste que a refuta.** A falta mais grave do episódio foi um item de backlog que descrevia como pendente uma decisão já tomada e aplicada havia commits — e nenhum número estava errado, só o veredito. Uma regra de "número vem com o comando que o reproduz" não a pegaria: remedir devolveria o mesmo número e a frase passaria. O objeto da regra é a afirmação, não o número: número traz o comando que o remede (`919 linhas` (`wc -l < arquivo`, 2026-09-08)), afirmação de estado traz a condição que a encerra (`— encerra quando houver workflow em .github/workflows/`). Entra no passo 4, no formato do relatório e no `criar-spec`, para valer quando a frase nasce e não só quando o ritual passa por ela.
- **Mover a demanda para `specs/concluidas/` passa a incluir os links que apontavam para ela.** Achado da própria implementação: o `git mv` do intent quebrou cinco links relativos em outras demandas de uma vez. É a mesma classe de deriva num par que ninguém tinha nomeado, e todo fechamento a reproduzia. O passo 2 agora traz o `grep` que acha as referências.
- Fora de escopo, com motivo registrado na spec: skill de auditoria do registro e hook para a classe A (redundantes com o acima, e o hook exigiria o plugin gerar script no projeto consumidor); índice de ADRs no checklist (o link no item de `Entregue` já dá o par, e um índice a menos é um índice a menos para derivar); espelho para `intents/backlog/`; e a regra da classe B no `CLAUDE.md`, que daria a maior cobertura e custa linhas no arquivo lido inteiro em toda sessão.

## 0.13.5 — 2026-09-08

- **Integração e fechamento deixam de ser a mesma palavra.** Numa execução com três coleções no mesmo projeto, o agente concluiu a demanda sem rodar o `finishing-a-development-branch` que o `subagent-driven-development` encadeia: leu "o fechamento continua sendo `/aicf:fechar-demanda`" — uma garantia de que o registro sobrevive a qualquer caminho — como exclusão, "só o aicf fecha". O código ficou parado numa branch 40 commits atrás da base, com a decisão de destino nunca tomada, e o registro dizendo "concluído". A raiz era textual: uma palavra nomeava fechar o *branch* e fechar a *demanda*. Agora _integração_ é o destino do código e o último passo da **implementação**, que pertence ao método escolhido; _fechamento_ é só o registro da demanda. A frase que resolve a leitura errada — **o método fecha o código, a governança fecha a demanda** — sobe para as quatro regras do `CLAUDE.md`, porque o caso real foi um agente que não abriu a skill certa.
- **A borda entre governança e framework ganha critério: fronteira de fase.** A governança escolhe o caminho de cada fase; dentro da fase, o encadeamento do framework roda inteiro, automático, sem pedir licença — interferir ali degrada a qualidade de um processo que não é nosso. Na passagem entre fases quem decide é a governança, mesmo quando o framework recomenda continuar nele: o `brainstorming` declara `writing-plans` como estado terminal, e parar na fronteira continua legítimo. Sem esse critério, "não interferir" não tinha borda — e a tabela de implementação passa a dizer, por caminho, quem faz a integração.
- **Branch e worktree passam a ser avaliados, não herdados.** O default continua o mesmo (commitar direto na branch de trabalho, PR pelo que o risco justificar), mas o agente decide com critério escrito e conta em uma linha, em vez de aplicar o default em silêncio e chamar de decisão. O critério que faltava: **contra worktree quando a verificação depende de estado local não versionado** — banco, `.env`, pasta gitignored —, porque a worktree nasce sem eles.
- **Exigência já satisfeita pelo caminho escolhido não se repete.** O `fechar-demanda` pede revisão por subagente fresco e o `subagent-driven-development` já revisa o branch inteiro no fim; sem ressalva, a regra literal manda rodar duas revisões de tudo. O relatório passa a declarar, em uma linha na Validação, qual passo cobriu qual exigência.
- Correções menores no `fechar-demanda`: a linha que dizia que ADR e glossário "saem de `/domain-modeling`, que o agente invoca em qualquer processo — não depende das skills do Matt" errava o fato (a skill **é** da coleção do Matt) e descrevia um comportamento que não acontece; afrouxa para "quando instalado, e escrever direto pela tabela também serve". E o `workflow-demanda` registra a armadilha do `scripts/task-brief` do Superpowers, que procura `^#+ Task N` e não acha "Tarefa N": os headings de tarefa do plano ficam em inglês, com o corpo em português.

## 0.13.4 — 2026-09-06

- O `## Idioma` do template de preferências ganha **a exceção para domínio regulado brasileiro**. A regra dizia "código em inglês" sem ressalva, o que é o padrão certo para a maioria dos projetos — mas o público do plugin é dev brasileiro, e em domínio fiscal, contábil, jurídico ou bancário os termos não têm equivalente honesto em inglês: "competência" não é _accrual basis_, "estorno" cobre o que em inglês são três coisas. Nomear em inglês ali cria uma camada de tradução entre a conversa e o código, exatamente o que o glossário em português existe para evitar; sem regra escrita, quem enfrentava isso decidia por gosto, projeto a projeto, e decidia de novo no seguinte. O parágrafo dá **o teste, não a permissão** — a maioria dos projetos continua em inglês depois de aplicá-lo —, delimita o que fica em inglês sempre (convenção de ecossistema: `feat`/`fix`, scripts, env vars, `src`/`dist`), proíbe acento e cedilha em identificador (`transacao`, nunca `transação`: acento em nome de coluna estraga `grep`) e manda a decisão para um ADR do projeto. A regra fica só no `preferencias.md`, que é onde o usuário escolhe entre global e projeto — repetir no template do `CLAUDE.md` criaria duas fontes para a mesma regra.

## 0.13.3 — 2026-09-05

- O `workflow-demanda` passa a dizer o que **não** entra em `docs/projeto/`. A árvore de pastas listava o que mora lá e parava aí, e o nome da pasta não carrega a exclusão: doc que descreve o mundo em vez de um trabalho a fazer — configuração, ID externo, decisão de marca, número de negócio, aprendizado — ia parar na pasta de governança porque era "do projeto" e porque o agente já estava com ela aberta. A regra não pede que ninguém crie pasta de domínio: a raiz de `docs/` basta até haver arquivo suficiente para uma.

## 0.13.2 — 2026-09-02

- Corrige o exemplo da linha `Processo` no `fechar-demanda`: `entrevista: to-spec` vira `entrevista: grill-with-docs`. Na coleção do Matt Pocock quem entrevista é `grill-with-docs`; `to-spec` só sintetiza a conversa e publica ("no interview, just synthesis"), e o exemplo contradizia o de duas linhas acima.

## 0.13.1 — 2026-09-01

- **Poda das quatro skills que carregam a cada demanda**, sem regra nova nem regra removida. O que saiu foi justificativa depois da instrução já dada (por que a sugestão fica na spec, por que não reler o próprio diff, por que a issue vai no fim da linha), duplicata (`/clear` estava em três lugares e fica nos dois em que se aplica) e conhecimento sobre as outras coleções que envelhece com a versão delas. Os passos 3 e 4 do `implementar-spec`, que usavam o mesmo critério duas vezes, viraram um; o passo 4 do `fechar-demanda` virou tabela — destino por gatilho — em vez de um item de vinte linhas.
- A premissa de tamanho das skills ("dizem o que o agente não teria como inferir e param aí") sai do `workflow-demanda` e vai para o README: é critério para quem mantém o plugin, não instrução para o agente.
- Sai a linha do `Shift+Tab` e `Ctrl+G` do `workflow-demanda` — detalhe de interface que o agente não executa, e que ficou pela metade desde que o `implementar-spec` entra no plan mode quando o usuário escolhe `aicf-plan`. A tabela de implementação diz isso agora.
- As descriptions de `criar-spec` e `implementar-spec` perdem o "par do …", que era para leitor humano e custava contexto em toda sessão.

## 0.13.0 — 2026-09-01

- **`criar-spec` e `implementar-spec` passam a ser invocáveis pelo agente.** Sai o `disable-model-invocation: true` das duas. Com a flag, "me entreviste sobre X" e "pode implementar a spec" não carregavam a skill: a documentação diz que o Claude Code bloqueia a chamada e o agente deveria pedir que o usuário digitasse o comando, mas na prática ele fazia o trabalho como tarefa comum, sem a skill. A flag existia pelo critério "side effect ou timing", e o pedido explícito do usuário já resolve o timing — o `fechar-demanda`, que também escreve e commita, nunca a teve. Deixar cada projeto escolher não era opção: `skillOverrides` não afeta skill de plugin. Como a description agora conta para a auto-ativação, as duas passam a dizer **quando não** invocar — pergunta pontual, implementação em curso, tarefa sem spec. `criar-prd` e `setup` mantêm a flag: rodam uma vez ou raramente, e o comando digitado basta.
- **A decisão do caminho de implementação ganha dono e momento.** A regra de que o caminho era sempre pergunta ao usuário morava em três lugares e nenhuma skill estava carregada na hora em que se aplica — entre a spec pronta e a primeira skill de implementação —, então o agente deduzia e ninguém notava, porque a linha `Processo` só era completada no fechamento. Agora o `criar-spec` grava a sugestão ao lado de `a definir` (`sugestão: aicf-direto (motivo)`), porque a entrevista é quando o agente mais sabe sobre a demanda e o usuário a vê ao revisar a spec; o `implementar-spec` ganha o passo de decisão, depois de ler a spec e o código: segue a sugestão quando o caso é óbvio (caminho aicf direto e diff que cabe numa frase), pergunta com `AskUserQuestion` nos demais, para e passa o bastão se a resposta for outra coleção, e entra no plan mode se for `aicf-plan` — plano em sessão com plan mode desligado continua `aicf-direto`. O template do `CLAUDE.md` ganha a linha "Coleções de skills de workflow instaladas", de onde a pergunta tira as opções; e o `fechar-demanda` substitui `a definir · sugestão: ...` pelo caminho seguido, registrando no relatório se divergiu. A regra reescrita — entrevista é pergunta; implementação segue a sugestão no caso óbvio e é pergunta com opções nos demais — vale igual no `workflow-demanda`, no template do `CLAUDE.md` e nos READMEs.
- **"Nativo" vira "aicf".** A palavra queria dizer duas coisas: o caminho próprio do plugin (`nativo-direto`, `nativo-plan`) e ferramenta do Claude Code (plan mode, `/code-review`), às vezes a quatro linhas de distância. "Nativo" fica reservado ao que é do Claude Code; o caminho do plugin passa a ser **caminho aicf**, com os valores `aicf-direto` e `aicf-plan` na linha `Processo`. Demandas já arquivadas não são reescritas.
- **O template do `CLAUDE.md` ganha `## Verificação`**, no formato que o playbook da Anthropic publica: comando por comando, com o que conta como saída saudável, e "se um teste falha, corrigir o código, não o teste". O `fechar-demanda` lia "do `CLAUDE.md`" qual era o comando de check, mas o template não tinha seção para isso; agora o fechamento procura essa seção pelo nome, e o fallback (scripts do projeto, ou registrar a ausência) continua igual. A seção fica no `claude-md.md`, não no `preferencias.md`: o comando é do projeto, e o `preferencias.md` pode ir para o global.
- **O passo 4 do `fechar-demanda` fica completo.** A página `memory` lista quatro gatilhos para escrever no `CLAUDE.md`; a skill conhecia um (o erro pela segunda vez) e submetia o achado de revisão de código ao mesmo limiar, que a documentação não exige. Entram os dois que faltavam — achado de revisão que o agente deveria saber sobre este código, sem esperar a segunda vez, e contexto que um colega novo precisaria — e o destino que não existia em skill nenhuma: regra que só vale para uma parte do código vai para `.claude/rules/<tema>.md` com `paths:`, e carrega só quando o agente toca arquivo daquele padrão. O contrapeso ganha número: o alvo publicado é abaixo de 200 linhas por arquivo `CLAUDE.md`, e o template repete o alvo na seção "Registro".
- **O `implementar-spec` nomeia o subagente no passo 2.** "Ler o que já existe de parecido no repositório" é o ponto do plugin onde o padrão de falha _infinite exploration_ morde; a documentação tem gatilho nomeado para ele — investigação sai do contexto principal — e a skill passa a dizê-lo ali, e só ali. Nas demais fases vale a escolha livre do `workflow-demanda`.
- **O `setup` prova e aponta.** Ao terminar, pede que o usuário rode `/context` na próxima sessão e confira o `CLAUDE.md` em **Memory files** — o arquivo carrega no início da sessão, e a lista é a prova em vez da suposição. Em projeto que já tem código, sugere `/init` com `CLAUDE_CODE_NEW_INIT=1` para a parte do `CLAUDE.md` que se deduz do código (comandos, layout, convenções); o setup segue dono da governança. E o caso Windows sem Developer Mode deixa de "seguir sem `AGENTS.md`": a documentação indica o import `@AGENTS.md` no lugar do link, que preserva o objetivo de um arquivo com dois nomes.

## 0.12.0 — 2026-09-01

- **`intents/` e `specs/` substituem `demandas/`.** A pasta passa a dizer a maturidade do documento, não a certeza de fazer: `intents/<nome>.md` é a demanda decidida e ainda não entrevistada, `intents/backlog/` é o que ainda não se sabe se será feito, `specs/<nome>.md` é a spec pronta para implementar, `specs/concluidas/` é o arquivo morto. Antes, `demandas/<nome>.md` podia ser um parágrafo cru ou uma spec entrevistada, e só abrindo o arquivo dava para saber. A spec é o intent movido com `git mv` — mesmo nome, histórico junto —, e tudo termina em `specs/concluidas/`, inclusive o que a entrevista concluiu não fazer. "Demanda" continua sendo a unidade de trabalho; por isso `workflow-demanda` e `fechar-demanda` mantêm o nome. **Migração:** `git mv demandas/backlog intents/backlog`, `git mv demandas/concluidas specs/concluidas`, o que estava ativo em `demandas/` vai para `specs/`, e `intents/` nasce vazia.
- **A linha `Processo` ganha rótulos** — `Processo — entrevista: <skill> · implementação: <skill>` — e o valor é sempre escrito: `nenhuma` quando não houve entrevista, nome da skill nos outros casos (`criar-spec`, `nativo-direto`, `nativo-plan`, `brainstorming`, `to-spec`…). O formato antigo tinha duas leituras para a mesma forma: `Processo: nativo-direto` significava "sem entrevista" e `Processo: mattpocock` significava "pipeline completo", ambos sem seta. As demandas já arquivadas não são reescritas.
- **`implementar-spec` ganha as duas decisões que se tomam com o código à vista.** Planejar ou ir direto, com o critério que a documentação da Anthropic publica — se dá para descrever o diff em uma frase, não planeje; e, indo direto, dizer a frase antes de editar, que é o gate mais barato que existe. E avaliar se a mudança merece teste e se merece começar pelo teste que falha: correção de bug é o caso claro dos dois; texto e configuração não pedem nenhum; no meio, onde o projeto já testa, a mudança entra testada. Nenhuma das seis skills mencionava teste.
- **O check do `fechar-demanda` passa a incluir a suíte de testes**, quando existe. Só lint, format e typecheck deixavam o teste novo protegendo só a sessão em que nasceu.
- **`criar-spec` ganha o passo zero**: ler o que a demanda toca no repositório, se ainda não tiver lido nesta sessão — a cláusula que evita reler quando a sessão emendou de outra fase. A instrução existia, mas dentro do parágrafo sobre como formular perguntas.
- **Sai o `PLANO-<titulo>.md`.** Ele dizia quais demandas andam juntas, e o `CHECKLIST.md` já diz isso com um título de seção. Demanda grande demais para uma sessão é uma spec só, com as entregas em checkboxes no corpo e fechamento parcial entre sessões; demandas independentes que andam juntas são specs separadas agrupadas no checklist.
- **Sai a recomendação de escrever as diferenças do projeto num `CLAUDE.md` dentro de `docs/projeto/`.** `CLAUDE.md` de subpasta só entra no contexto quando o agente lê um arquivo daquela pasta, e registrar uma demanda nova não exige isso — a recomendação apontava para um lugar que carrega tarde demais, e a frase no `workflow-demanda` mandando procurar esse arquivo existia para compensar. O README passa a dizer o contrário: diferença vai no `CLAUDE.md` da raiz ou em `.claude/rules/`. **Se você seguiu a recomendação antiga, mova o conteúdo de `docs/projeto/CLAUDE.md` para a raiz.**
- A tabela de entrevista do `workflow-demanda` registra que o `brainstorming` do Superpowers só grava arquivo no caminho _architectural_ e que o projeto pode mandá-lo gravar direto em `specs/<nome>.md`; a linha do Matt Pocock ganha a mesma opção via tracker configurado no setup.

## 0.11.0 — 2026-08-30

- O passo 4 do `fechar-demanda` ganha **fonte, limiar e contrapeso**. Fonte: além do relatório, o agente relê os achados da revisão de código — o material com maior chance de virar regra útil (o caso de borda que faltou, a suposição que não se sustentava) vivia na sessão ou nos comentários do PR e evaporava no `/clear`. Limiar: a rota `CLAUDE.md` deixa de aceitar qualquer regra e passa a exigir que o erro tenha aparecido duas vezes, porque uma vez é caso isolado. Contrapeso: promover para o `CLAUDE.md` obriga a olhar o que de lá saiu de validade. Sem esses dois últimos, a skill produzia exatamente o padrão de falha que a documentação da Anthropic nomeia — o `CLAUDE.md` sobre-especificado, longo o bastante para o agente ignorar metade dele. Não havia limiar de entrada, teto de tamanho, nem saída.
- `workflow-demanda` ganha a outra metade da regra de trabalho recorrente. A seção dizia que procedimento repetido vira skill ou command e parava aí. Faltava a distinção: skill é conselho que o modelo pode não seguir, **hook** é script que roda sempre. Regra que precisa valer sem exceção — formatar após editar, barrar escrita em pasta protegida — escrita como linha de skill é regra que vai falhar em silêncio algum dia, e o critério é justamente esse, se a falha passaria despercebida.
- O passo 2 do `criar-spec` para de gravar o que ainda não aconteceu. Ele mandava perguntar o caminho de implementação e fechar a linha `Processo:` inteira, enquanto o passo 3 logo abaixo recomendava `/clear` — e dava o argumento que derruba o 2: se a spec deve bastar sozinha, a escolha do caminho pertence a quem vai lê-la, não a quem a escreveu. Agora a linha nasce como `<entrevista> → a definir` e o fechamento a completa, que é onde ela já mora. Perguntar continua certo no outro ramo do passo 3, quando a implementação emenda na mesma sessão.

## 0.10.1 — 2026-08-29

- O check do fechamento ganha default: o `CLAUDE.md` continua sendo a fonte de qual é o comando, mas na ausência dele o agente usa os scripts que o projeto expõe, e não havendo nenhum registra o fato no relatório. Antes a instrução era só "rodar o script de check do projeto" — sem `CLAUDE.md`, o agente adivinhava ou pulava calado. Skill precisa funcionar sozinha; o `CLAUDE.md` refina, não habilita.

## 0.10.0 — 2026-08-29

- Sai do `fechar-demanda` a instrução **"prompt para a próxima sessão"**. Ela mandava montar um bloco autocontido com contexto, escopo, fora de escopo, DoD, skills, checks e branch — e todos esses campos já moram no arquivo da demanda e no `CLAUDE.md` do projeto. O prompt era uma cópia manual dos dois, criando uma terceira fonte que diverge das outras: uma skill que existe para tirar o porquê da conversa terminava mandando exportar o repositório de volta para a conversa. Com o registro em dia, a retomada é `implementa a próxima demanda do checklist` numa sessão limpa; se isso não basta, o defeito está no checklist ou na demanda, e é lá que se corrige. Some junto a regra de cercar o bloco com `---`, que só existia para proteger o formato dele.
- Entra no lugar a seção **"Sessão que acaba antes da demanda"**, o caso que faltava: os cinco passos assumiam demanda concluída (mover para `concluidas/`, marcar `- [x]`) e não havia caminho para "parei no meio". Agora contexto no fim com demanda aberta também é fechamento, só que parcial — o arquivo fica em `demandas/`, o checklist não é marcado, e o que a sessão descobriu vai para `## Estado em andamento` no próprio doc. O critério do que entra ali: se a frase serve para qualquer demanda, ela é do `CLAUDE.md`.
- Dois disparos, com donos diferentes: quando o usuário sinaliza a parada, o agente registra sem perguntar — é execução de ritual, igual ao fechamento normal, e é o caso que hoje falha em silêncio (dá-se `/clear` e o estado evapora); quando é o agente que percebe o aperto, ele avisa e a decisão de continuar, compactar ou cortar é do usuário. Encerrar o trabalho por conta própria para registrar continua fora.
- `workflow-demanda` ganha a premissa de tamanho: **estas skills dizem o que o agente não teria como inferir e param aí**. Ausência de instrução é liberdade, não lacuna — o que a ferramenta nativa já faz bem e o que se decide melhor no caso concreto ficam com o agente. Serve como critério de edição: quanto mais a skill descreve, mais ela precisa ser reescrita a cada evolução do modelo.
- O gatilho do caso novo mora na **description** do `fechar-demanda`, não num template de `CLAUDE.md`. Regra de "quando invocar" colocada no template só chega a quem rodou o `/aicf:setup` nesta versão, e não acompanha upgrade do plugin — a description viaja com a skill. Dependência do `CLAUDE.md` continua legítima para o que só o projeto sabe (qual é o comando de check, qual é a branch); para gatilho, não.

## 0.9.2 — 2026-08-25

- O fim do `setup` e o template do PRD passam a apontar para `/aicf:criar-prd` em vez de mandar "preencher o `PRD.md`" na mão — texto anterior à skill, nunca atualizado. Como ela é manual (`disable-model-invocation`), só é descoberta se alguém apontar, e o setup é o lugar natural desse ponteiro.

## 0.9.1 — 2026-08-24

- A sugestão de `/clear` ao fim do `criar-spec` vira condicional: entrevista curta e demanda pequena podem emendar a implementação na mesma sessão; entrevista longa mantém a sugestão, porque a spec deve bastar sozinha — implementar pela memória da conversa esconde spec incompleta.

## 0.9.0 — 2026-08-24

- Nova arquitetura de carregamento: o corte agora é **por fase, não por tema**. A poda por escrita tinha esgotado o ganho — o custo restante era material de fim de sessão (fechamento, relatório, prompt da próxima sessão) viajando desde o turno 1, porque o `implementar-spec` mandava carregar o `workflow-demanda` inteiro logo no passo 2.
- Nasce **`fechar-demanda`** (model-invoked): os cinco passos, o relatório, a linha `Processo:` e o prompt para a próxima sessão saem do `workflow-demanda` para cá. Por ter description própria, o agente a dispara proativamente ao concluir qualquer demanda — inclusive nos caminhos Superpowers e Matt Pocock, que não passam pelo `implementar-spec`.
- `workflow-demanda` vira só o mapa (−41%): ciclo, tabelas de caminho, governança, trabalho recorrente e PLANOs — material de início e triagem, carregado quando é a hora dele. `implementar-spec` deixa de invocá-lo e passa a invocar `/aicf:fechar-demanda` ao final: a sessão de implementação começa com ~250 palavras e só recebe as ~700 do fechamento quando chega lá.
- Custo novo: uma description a mais sempre em contexto (a do `fechar-demanda`). Duplicações deliberadas de 1 linha: a regra do desvio de roteiro ecoa no `implementar-spec`, e o formato `Processo: <entrevista> → <implementação>` fica inline no `criar-spec` — carregar uma skill inteira para recuperar uma linha custa mais do que a repetição.

## 0.8.1 — 2026-08-24

- Segunda rodada de poda nas quatro skills de workflow (−6%, 18.216 → 17.141 chars), desta vez **entre arquivos**: cada regra passou a ter um dono único, e quem precisa dela aponta em vez de reexplicar. O `workflow-demanda` é dono da governança (estrutura, linha `Processo:`, fechamento, "o `CLAUDE.md` do projeto manda"); `criar-spec` e `implementar-spec` ficam só com a técnica da sua fase. O `implementar-spec` encolheu 22% — apontava para o ritual duas vezes no mesmo arquivo e reexplicava a forma do `Processo:` que já morava no `workflow-demanda`.
- Regra de 1 linha repetida ficou repetida de propósito ("rodar fora do plan mode", "perguntar onde gravar"): obrigar o agente a carregar outra skill inteira para recuperar duas linhas custa mais contexto do que economiza. Ponteiro é para bloco, não para frase.
- Os `description` do frontmatter — os únicos caracteres carregados em toda sessão — também encolheram, preservando os substantivos que disparam a auto-invocação do `workflow-demanda`.
- Verificação por inventário: 77 regras normativas extraídas antes da edição e conferidas uma a uma depois. Nenhuma removida.

## 0.8.0 — 2026-08-17

- `workflow-demanda` ganha a seção **O que esta skill não decide**: a governança é obrigatória, o resto é roteiro. Ferramenta do agente (subagente, plan mode, worktree, code review) é escolha livre em qualquer ponto, e sair do roteiro só exige dizer numa linha o que vai fazer e por quê. Existia o risco oposto — um conjunto de skills chamado "workflow" ser lido como trilho, e o agente perder a iniciativa que teria num prompt natural.
- O ritual de fechamento passa a **nomear as opções de revisão de código** (`/code-review`, subagente fresco, code review do harness) em vez de só "propor revisão": instrução sem alternativa nomeada cai na opção mais fraca, que é o agente reler o próprio diff na mesma sessão.
- As quatro skills encolhem 17% no total, sem perder regra. O maior ganho veio de duplicação: o `implementar-spec` mandava não presumir o ritual "pela memória desta skill" e em seguida repetia o ritual inteiro — agora aponta para o `workflow-demanda` e para. O check do projeto também morava em dois lugares e ficou só onde é executado.

## 0.7.1 — 2026-08-17

- Corrige duplicação entre os templates do `setup`: `## Validação` estava no `claude-md.md` **e** no `preferencias.md`, então o `CLAUDE.md` nascia com ela mesmo quando o usuário respondia que o global já cobre os padrões. Achado rodando o `setup` num projeto de verdade.
- O `CLAUDE.md` gerado passa a citar `CONTEXT.md` e `docs/adr/`, que o passo 4 do ritual de fechamento já mandava alimentar.

## 0.7.0 — 2026-08-17

- `setup` passa a criar um `README.md` simples (o que é, status, onde ficam as coisas) e o link simbólico `AGENTS.md -> CLAUDE.md`, para que agentes que leem `AGENTS.md` vejam o mesmo arquivo em vez de uma cópia que envelhece sozinha.

## 0.6.0 — 2026-08-17

- `criar-prd` — entrevista sobre o produto (problema, público, escopo, sucesso, riscos) e escreve o `PRD.md`. Roda de novo em modo revisão, porque o PRD é vivo. Fecha a lacuna que o kit tinha: ele cobria da demanda em diante, não do produto em diante.

## 0.5.0 — 2026-08-17

- A entrevista de ferramentas do `setup` cai de nove categorias para três — gerenciador de senhas, fonte de documentação de biblioteca, coleções de skills de workflow —, as únicas que mudam o comportamento do agente. O catálogo em `references/` sai, e as respostas passam a ser registradas onde já havia lugar, sem seção nova no `CLAUDE.md`.

## 0.4.0 — 2026-08-17

- `setup` passa a levantar **as ferramentas que o projeto usa** — gerenciador de senhas, hospedagem, banco, CI, e as demais conforme o caso — explicando para que cada categoria serve a quem ainda não usa nenhuma. O resultado vira a seção `## Stack e serviços` do `CLAUDE.md`, com o nome da variável de ambiente e nunca o valor. Catálogo em `skills/setup/references/ferramentas.md`.

## 0.3.0 — 2026-08-17

- `setup` passa a oferecer os **padrões de engenharia** (idioma, KISS/YAGNI, validação antes do commit, testes, acessibilidade, tratamento de credencial), perguntando se vão para o `CLAUDE.md` global da máquina ou o do projeto. O global nunca é sobrescrito: quando já existe, a skill mostra o que falta e propõe.

## 0.2.0 — 2026-08-17

- `setup` — cria a base de um projeto novo: `docs/projeto/` com PRD e checklist, as pastas de demandas e o `CLAUDE.md` raiz. Só invocável pelo usuário.
- README reposicionado: o plugin é a **camada de governança** que falta às coleções focadas na demanda individual, e funciona sozinho ou por cima delas.
- README em inglês.

## 0.1.0 — 2026-08-17

Primeira versão pública.

- `workflow-demanda` — o ciclo de uma demanda: quatro fases, os caminhos de cada uma (nativo, Superpowers, Matt Pocock), nomenclatura, formato do relatório e ritual de fechamento.
- `criar-spec` — a fase de entrevista no caminho nativo: interroga até não sobrar decisão em aberto e escreve a spec no repositório.
- `implementar-spec` — a fase de implementação no caminho nativo: lê a spec, implementa, verifica no projeto inteiro e conduz o fechamento.
