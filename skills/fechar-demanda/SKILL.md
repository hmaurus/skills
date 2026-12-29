---
name: fechar-demanda
description: Ritual de fechamento de uma demanda — checks, revisão, relatório, arquivamento e promoção de conhecimento. Aplicar proativamente ao concluir qualquer demanda, seja qual for o caminho de implementação, e também ao interromper uma demanda por falta de contexto, para registrar o estado parcial antes de a sessão acabar.
---

# Fechar uma demanda

Não importa por onde a demanda começou, ela termina aqui — e o agente aplica o fechamento
proativamente, sem esperar pedido.

**Onde a demanda mora, e os comandos:** a linha `**Mídia do registro:**` do `CLAUDE.md` diz qual
arquivo de [`midia/`](../midia/) seguir — `arquivo.md` ou `issues.md`; sem linha, arquivo. Se `docs/agents/issue-tracker.md`
discordar da linha, avisar uma vez e seguir a linha. No modo issue, `/aicf:fechar-demanda #12` fecha
aquela issue; sem alvo, a demanda é a que a sessão trabalhou.

**Autonomia.** Liga-se no pedido ("autônomo até o deploy") ou pela linha
`**Autonomia:** até a produção`, no `CLAUDE.md` do projeto ou, se ele não tem a linha, no global do
harness. Ligada: ler [`autonomia.md`](../implementar-spec/autonomia.md) antes de seguir; a
revisão roda sem ser proposta, a integração e a publicação seguem a ordem dele sem pergunta, e o
relatório ganha dois itens. Desligada: esta skill vale como está escrita.

**Antes de qualquer coisa: a implementação terminou inteira?** Caminho de uma das coleções termina no
passo que ele encadeia — no Superpowers, `finishing-a-development-branch`, que decide o destino do
código. Sem essa decisão, o registro diz "concluído" e o código fica parado numa branch. Se o
método tem passo de integração e ele não rodou, rodar antes — nos caminhos aicf, depois dos checks
e da revisão abaixo, como manda o `implementar-spec`.

No Matt, o `/implement-spec` termina numa branch de integração, e o fechamento roda uma vez,
sobre ela. A integração termina quando o destino do código está decidido, não só com o merge: depois
dos checks abaixo, rodados na branch de integração, o destino é pergunta com opções — merge na branch de origem, PR, ou deixar a branch. Se o
`implement-spec` já abriu o PR, as opções são fazer o merge dele agora ou deixá-lo aberto para
revisão. Qualquer escolha fecha a demanda; o commit de fechamento vai onde o código ficou, e no PR
aberto ele entra no PR.

**`depois de` pendente na linha `Processo`** (a demanda apontada ainda não está concluída; a receita da
mídia confere) → nenhum merge na branch de trabalho nem na de produção, seja qual for o caminho. O
fechamento é parcial, e o campo fica na linha até a demanda ser publicada.

## Antes do relatório

Rodar o script de check do projeto (lint + format + typecheck) e a suíte de testes, quando
existe, **no projeto inteiro, nunca só nos arquivos tocados**. Qual é o comando, a seção
`## Verificação` do `CLAUDE.md` diz — é a que o `/aicf:setup` gera; quando não existe, vale o que
os scripts do projeto expõem, e não havendo nenhum o relatório registra isso — o passo não some
em silêncio. Se nenhum passo anterior rodou a **Verificação** da spec, rodá-la aqui: o
`/implement-spec` do Matt termina sem ela. Propor revisão de código quando a mudança for além de ajuste de texto —
`/code-review` (só no Claude Code), subagente fresco que não viu a implementação, ou o code review
do harness; não reler o próprio diff na mesma sessão. **Exigência já satisfeita por um passo do caminho escolhido
não se repete** — o `subagent-driven-development` termina com revisão do branch inteiro, e o
`implement-spec` do Matt com um `/code-review` final da branch de integração; pedir
outra é pagar duas vezes pela mesma leitura; o relatório declara em uma linha, na Validação, qual
passo cobriu qual exigência.

## Os quatro passos

1. **Relatório** na demanda — no fim do arquivo, ou em comentário na issue. Se a demanda ainda
   não tinha registro próprio (era linha do roadmap, ou nunca foi registrada), criar agora, pela
   receita da mídia.
2. **Concluir** a demanda. No modo arquivo, `git mv` para `concluidas/` e corrigir os links
   relativos que apontavam para o arquivo, pela receita da mídia. **Essa correção é só do modo
   arquivo**: `#12` não muda de lugar e não quebra. No modo issue, fechar a issue; se o merge de
   um PR já a fechou, a receita da mídia diz como adotá-la sem reabrir.
3. **Reler o próprio relatório e os achados da revisão de código procurando o que vale além
   desta demanda** — decisão que outra sessão vai reencontrar, armadilha que vai morder de novo,
   ID externo — e promover, porque ninguém abre demanda concluída procurando informação:

   | O que é | Vai para |
   | --- | --- |
   | Conhecimento operacional — manual, ID, gotcha | doc em `docs/referencias/` |
   | Regra que muda como o agente age: erro que já apareceu duas vezes; achado da revisão que o agente deveria saber sobre este código (esse não espera a segunda vez); contexto que um colega novo precisaria | `CLAUDE.md` |
   | Regra que só vale para uma parte do código | `.claude/rules/<tema>.md` com `paths:` no frontmatter, no Claude Code; `.agents/rules/<tema>.md` com `trigger: glob` e `globs:`, no Antigravity — carrega só ao tocar arquivo daquele padrão |
   | Procedimento que apareceu pela terceira vez | skill em `.claude/skills/` no Claude Code, `.agents/skills/` no Antigravity |
   | Regra que precisa valer sem exceção — a que pode falhar sem ninguém perceber | hook em `.claude/settings.json` no Claude Code, `.agents/hooks.json` no Antigravity: roda sempre, enquanto skill é conselho que o modelo pode não seguir |
   | Decisão difícil de reverter, surpreendente e com trade-off real | ADR em `docs/adr/` |
   | Termo ambíguo do domínio | glossário em `GLOSSARY.md` |

   O caminho é o do harness em que o agente está rodando. Em outro harness (Codex, opencode),
   skill vai para `.agents/skills/`, que os dois leem; regra por caminho e hook viram regra no
   `AGENTS.md`, o mesmo arquivo do `CLAUDE.md` pelo link que o setup cria.

   **Afirmação verificável carrega o teste que a refuta.** Número vem com o comando que o
   remede — `<N> linhas` (`wc -l < <arquivo>`, `<AAAA-MM-DD>`); afirmação de estado — item de
   backlog, "bloqueado por", "ainda não existe" — vem com a condição que a encerra. Sem isso
   conferir vira julgar em vez de executar. **E o comando se roda antes de a frase ir para o
   arquivo:** condição de aceite que ninguém executou é palpite com aparência de teste.

   ADR e glossário são do `/domain-modeling` (Matt Pocock) — formato e numeração são dele; sem
   ele, um parágrafo em `docs/adr/0001-slug.md`, imutável, basta. Escrever no `CLAUDE.md` obriga
   a olhar o que de lá saiu de validade e o tamanho: ele é lido inteiro em toda sessão, o alvo que
   a documentação do Claude Code publica é abaixo de 200 linhas por arquivo, e o Antigravity, que o
   lê pelo `AGENTS.md`, carrega só os primeiros 24.000 bytes e descarta o resto sem avisar
   (`wc -lc CLAUDE.md` mede os dois). `/doctor` propõe cortes do que o agente já deduz do próprio
   código.
4. **Fechar o que este ritual abriu.** A saída dos passos 1 a 3 — ADR, regra, skill ou doc de
   referência que o passo 3 acabou de criar — entra como link no relatório desta demanda; não
   tendo gerado nada, o relatório diz isso. E o que esta demanda escreveu criou demanda nova, ou
   tornou alguma obsoleta? Ajustar inline — no modo arquivo, no `ROADMAP.md` ou no arquivo da
   outra demanda; no modo issue, na issue dela. Se ela contraria o `PRD.md` — entrou no que ele
   diz Fora, mudou Escopo, Público ou Modelo, resolveu ou criou um Risco —, sugerir ao usuário
   `/aicf:prd`, que só ele invoca; o fechamento não edita o PRD.

**Com a autonomia ligada, o fechamento definitivo também chega à branch de produção**, pelo mesmo
caminho do código: concluída que só existe na branch de trabalho não terminou. O parcial, não: vai em
push só na branch onde o trabalho está.

O fechamento vai num commit próprio, separado do commit de código; quando o processo escolhido já
commitou por conta própria, cobre só o registro. Tarefa pequena (fix trivial, copy, renomeação)
cabe num commit, e a demanda pode nascer já no fechamento: o relatório registra o que foi feito
e a demanda nasce concluída, pela receita da mídia.

**A última mensagem diz se a sessão pode acabar.** Nada pendente — trabalho commitado, enviado e
com o CI conferido, quando o projeto tem —: dizer que já dá para fechar a sessão ou limpá-la
(`/clear` no Claude Code). Algo pendente: listar o que falta e quem faz. Com a autonomia ligada, ela
repete as decisões tomadas sem o usuário e as pendências dele.

## Sessão que acaba antes da demanda

Contexto no fim com a demanda aberta também é fechamento, parcial: a demanda continua no estado
spec e o que a sessão descobriu vai para o corpo dela sob
`## Estado em andamento` — decisão tomada, caminho descartado com o motivo, onde parou e o
próximo passo. **Se a frase serve para qualquer demanda, ela é do `CLAUDE.md`, não da demanda.**
O teste é a retomada caber em `continue a demanda <alvo>`. Commit próprio no modo arquivo; no modo
issue, a edição do corpo da issue. No fechamento definitivo o bloco some, absorvido pelo relatório.

Quando o usuário sinaliza a parada, o agente registra sem perguntar. Quando é o agente que
percebe o aperto, ele avisa e a decisão é do usuário — encerrar o trabalho por conta própria
para registrar, não. Com a autonomia ligada não há a quem perguntar: registrar, com as decisões
tomadas sem o usuário e as pendências dele no mesmo bloco, commitar, dar push na branch atual e
terminar com o comando de retomada.

## O relatório

`## Relatório de implementação (YYYY-MM-DD)` no fim do arquivo, ou como comentário na issue —
o mesmo heading nos dois casos. Documenta como a demanda foi
resolvida **de fato**, não como foi planejada — registrar divergências plano×entrega. É para quem
**não viveu a implementação**: sem narrativa cronológica nem detalhes de conversa.

- **Status** — concluído / parcial / bloqueado, com o CI run ou PR que valida
- **Causa raiz** (se bug) — o que estava errado de fato, e o que a execução revelou
- **Arquivos alterados** — os principais, uma linha cada
- **Commits** — hashes e mensagens, incluindo fixes parciais e revertidos
- **Validação** — comandos executados, runs de CI, testes manuais
- **Escopo efetivo** — se o fix afetou mais coisas que a demanda previa
- **O que ficou fora do alcance da sessão** (só em worktree) — atualizar o checkout principal
  (`git pull --ff-only`) e remover a própria worktree, com o caminho dela. A última mensagem
  repete a lista
- **Lições** (opcional) — armadilhas, hipóteses erradas, diffs dev/prod
- **Decisões tomadas sem o usuário** (só com a autonomia ligada, e aí sempre; "nenhuma" quando for o
  caso) — o que, por quê, e as dúvidas de comportamento em que se fez o mínimo
- **Pendências do usuário** (a mesma regra) — o que falta e como fazer

Vale aqui a regra do passo 3: número e afirmação de estado entram com o teste que os refuta — é
neste bloco que a medição congelada em prosa costuma nascer.

## A linha `Processo`

Logo abaixo do título da demanda: dois campos nomeados, valor sempre escrito — nada é
sinalizado por ausência. O valor é o nome da skill usada, ou `nenhuma`; no caminho aicf,
`criar-spec`, `aicf-direto` ou `aicf-plan`. Enquanto a implementação está `a definir`, a linha
pode trazer um terceiro campo, `sugestão: <valor> (motivo)`, gravado pelo `criar-spec`; ao
fechar, o caminho seguido substitui `a definir · sugestão: ...` inteiro, e a sugestão some. Se o
caminho seguido divergiu da sugestão, o relatório diz por quê em "Escopo efetivo" ou "Lições";
seguir a sugestão no caso óbvio, sem perguntar, é o comportamento certo e não recebe marca.
**`depois de: <outra demanda>`** é o último campo, só quando existe dependência: esta demanda não se
publica antes de a outra estar concluída na branch de produção. Quem o escreve é o `criar-spec`, ou
quem decide a ordem depois; a forma do valor é a da receita da mídia. No fechamento definitivo ele sai junto com
a sugestão.
Referências externas (issues, tickets, PRs) entram no fim da mesma linha. **No modo issue, o
número da própria issue não entra** — a demanda *é* a issue, e repeti-lo dentro dela é um segundo
lugar guardando o mesmo estado.

```
Processo — entrevista: criar-spec · implementação: a definir · sugestão: aicf-direto (toca dois arquivos, sem decisão de abordagem)
Processo — entrevista: criar-spec · implementação: a definir · sugestão: aicf-direto (um arquivo) · depois de: [título](../specs/<nome>.md)
Processo — entrevista: nenhuma · implementação: aicf-direto
Processo — entrevista: grill-with-docs · implementação: aicf-plan
Processo — entrevista: brainstorming · implementação: subagent-driven-development
Processo — entrevista: grill-with-docs · implementação: implement · issues #12, #13
```
