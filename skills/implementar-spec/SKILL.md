---
name: implementar-spec
description: Implementa uma demanda a partir da spec e conduz o fechamento até o registro. Invocar quando o usuário pede para implementar uma spec pronta — arquivo em specs/, ou issue com o label aicf:spec; não invocar durante entrevista, nem para tarefa que não tem spec. Caminho aicf da fase de implementação.
---

# Implementar a partir da spec

## Antes de escrever código

**Autonomia.** Liga-se no pedido ("autônomo até o deploy") ou pela linha
`**Autonomia:** até a produção`, no `CLAUDE.md` do projeto ou, se ele não tem a linha, no global do
harness. Ligada: ler [`autonomia.md`](autonomia.md) antes de seguir; ele responde às perguntas deste
roteiro (caminho, workspace, integração) e diz quando parar. Desligada: esta skill vale como está
escrita.

1. **Ler a spec inteira.** A linha `**Mídia do registro:**` do `CLAUDE.md` diz qual arquivo de
   [`midia/`](../midia/) seguir — `arquivo.md` ou `issues.md`; sem linha, arquivo. Se `docs/agents/issue-tracker.md` discordar da linha,
   avisar uma vez e seguir a linha; a divergência também tira o Matt das opções do passo 3. A
   spec também pode vir de fora do registro de demandas do aicf, de `docs/superpowers/specs/`. Se o usuário não disse qual, **listar as specs abertas pela receita
   da mídia** e perguntar, em vez de adivinhar. Alvo que ainda é intent — arquivo em `intents/`,
   linha do `ROADMAP.md`, ou issue `aicf:intent` — que o usuário mandou implementar sem entrevista:
   virar spec pela receita da mídia, com `entrevista: nenhuma` na linha `Processo`, e seguir.
   **`depois de` na linha `Processo`:** conferir, pela receita da mídia, se a demanda apontada já está
   concluída. Se não está, esta não se publica antes dela. Com a autonomia ligada, adiantar o código
   numa branch própria e aguardar pelo "Esperar a vez" do `autonomia.md`; se as duas specs mexem no mesmo
   arquivo de código ou no esquema do banco, aguardar antes de escrever código. Sem a autonomia, avisar e perguntar
   com opções: adiantar o código e parar antes de integrar, ou deixar para depois da outra. Isso limita
   também o passo de integração das coleções: enquanto pendente, o destino do código é ficar na branch.
2. **Ler os arquivos que a spec nomeia**, e o que já existe de parecido no repositório. A
   segunda parte vai para subagente: procurar o que já existe é leitura ampla, e feita no
   contexto principal ela gasta o que a implementação vai precisar. **Ao ler, perguntar se o
   trecho que a demanda vai mudar ficou complexo demais para recebê-la** — a mudança copiaria uma
   duplicação que já existe, ou poria mais um ramo numa condicional que já não se lê. Se ficou,
   simplificá-lo é parte da demanda: refatorar sem mudar comportamento, num commit próprio antes
   do commit da mudança, para a revisão separar o que só reorganiza do que muda o que o código faz.
3. **Decidir o caminho, com a spec e o código à vista.** Com a autonomia ligada, o caminho sai do
   tamanho, pelo [`caminhos.md`](caminhos.md), e nada neste passo é pergunta. Com ou sem ela, antes
   de escolher: se a spec já tem
   tickets do Matt, o caminho já foi escolhido — ler [`matt.md`](matt.md) e seguir, sem perguntar
   o caminho nem entregar o `/to-tickets` de novo. No modo arquivo, são os arquivos que
   `grep -rlF '**Spec:** docs/projeto/specs/<nome>.md' .scratch/*/issues/` acha; no modo issue, as
   issues com `## Parent` apontando a da spec:
   `gh issue list --state all --limit 500 --json number,body --jq '.[] | select(.body | test("## Parent[^#]*#<n>\\b")) | .number'`.
   A linha `Processo` da spec pode trazer
   `sugestão: <caminho> (motivo)`. Se a sugestão é `aicf-direto` e o diff cabe numa frase, dizer
   a frase e ir — o caso é óbvio e a decisão é do agente. Em qualquer outro caso — sugestão de
   plano ou de uma das coleções, spec sem sugestão, demanda que toca vários arquivos ou código
   desconhecido —, perguntar com opções (`AskUserQuestion` no Claude Code), oferecendo só os
   caminhos instalados (a linha "Coleções de skills de workflow instaladas" do `CLAUDE.md` diz
   quais). Conforme a resposta:
   uma das coleções, esta skill para aqui e o caminho escolhido assume **até o fim, inclusive a
   integração que ele encadeia** — o aicf não interrompe nem substitui passo interno de método; no
   Matt, cujas skills de caminho só o usuário invoca, o agente entrega os comandos e espera; ao
   terminar, `/aicf:fechar-demanda` registra a demanda. `aicf-plan`, entrar no plan mode, montar o
   plano, esperar aprovação antes de tocar o disco, e seguir por esta skill; `aicf-direto`,
   planejar em sessão antes de editar — o plano não vai para arquivo, e na linha `Processo` o
   valor continua `aicf-direto`, porque `aicf-plan` é só com o
   plan mode ligado.

   | Caminho | Como | Plano de implementação | Integração |
   | --- | --- | --- | --- |
   | **Aicf direto** | esta skill | depende do agente | esta skill, que pergunta |
   | **Aicf plan mode** | plan mode ligado antes, ou escolhido aqui | depende do agente | esta skill, que pergunta |
   | **Superpowers** | `writing-plans`, depois `subagent-driven-development` ou `executing-plans` | `docs/superpowers/plans/YYYY-MM-DD-<topico>.md` | `finishing-a-development-branch`, encadeada e automática |
   | **Matt Pocock** | o usuário digita `/to-tickets`, depois `/implement` por ticket ou `/implement-spec` para o grafo inteiro | tickets, com bloqueio declarado entre eles | no `implement`, `/code-review` e commit na branch atual; no `implement-spec`, branch de integração, `/code-review` final e tickets resolvidos no tracker — ou, quando o tracker fecha trabalho por PR, ou quando o usuário pede, um PR em rascunho marcado como pronto no fim |

   O critério para sugerir está em [`caminhos.md`](caminhos.md): ler antes de sugerir.

   Descer a tabela troca velocidade por rastro: nos caminhos aicf o plano vive na sessão e morre
   com ela. As skills do Matt (`to-tickets`, `implement-spec`, `triage`, `wayfinder`, `code-review`)
   exigem `/setup-matt-pocock-skills` rodado no repositório. No Superpowers, os headings de tarefa
   do plano ficam em inglês (`## Task 3`) mesmo com o corpo em português: `scripts/task-brief`
   procura `^#+ Task N` e responde `task N not found` para "Tarefa N".

   **O Matt só entra entre as opções com o tracker dele alinhado à mídia:** arquivos ↔ markdown
   local (`.scratch/`); issues ↔ GitHub, no mesmo repositório. Alinhar é o tipo, não a pasta: a
   demanda segue em `docs/projeto/`, e os tickets ficam no `.scratch/`. Com
   `docs/agents/issue-tracker.md` apontando para outro tracker, ou ausente, dizer em uma linha que o
   caminho do Matt exige o alinhamento — rodar `/setup-matt-pocock-skills`, ou editar aquele
   arquivo, escolhendo o tracker que casa com a mídia — e oferecer os outros. Escolhido o Matt,
   rodar a operação "Alinhar o tracker do Matt" da receita da mídia antes de entregar o comando:
   no modo arquivo, é ela que faz cada ticket abrir com a linha `**Spec:**`, e uma sessão nova
   chegar à spec pelo ticket; nos dois modos, ela escreve as regras que o `/implement-spec` lê. O
   comando (com a autonomia ligada, a primeira abertura do `matt.md`):
   `/to-tickets docs/projeto/specs/<nome>.md`, ou `/to-tickets #<n>` no modo issue — o
   ticket remoto já nasce com `## Parent` apontando a issue da spec.
   Terminar um ticket não conclui a demanda: o `/aicf:fechar-demanda` roda quando o último
   termina, ou parcial ao fim de uma sessão que deixa tickets abertos.

   **De volta do `/to-tickets`:** ler [`matt.md`](matt.md) e seguir. É lá que se escolhe entre
   `/implement` e `/implement-spec`.

   **Junto do caminho, decidir o workspace.** O default é o da seção `## Git` do `CLAUDE.md`; sem
   ela, a branch atual. Sair dele é pergunta ao usuário (com a autonomia ligada, decisão do agente),
   e o agente propõe quando couber:
   **branch própria** quando vale poder descartar em bloco ou revisar antes de entrar — mais de um
   commit de código, ou área onde erro custa dinheiro ou dado (migration, auth, pagamento);
   **worktree** — outra pasta, com a própria branch — só quando o checkout atual precisa continuar
   em uso (outra sessão, servidor rodando), e nunca quando a verificação depende de estado não
   versionado (`.env`, banco, pasta gitignored): a worktree nasce sem ele. **No Matt, o workspace
   se decide no `matt.md`, depois da forma:** com `/implement-spec`, não escolher workspace —
   branch e worktrees são do método; a restrição acima vale para a escolha do aicf, e o estado não
   versionado segue o tratamento de `matt.md`. Várias demandas ao mesmo tempo, cada uma na sua sessão:
   o critério de paralelo e a ordem de publicar estão no [`central.md`](central.md). Dizer numa linha o que
   decidiu e por quê — seja qual for o caminho, inclusive o de uma coleção, antes de passar a vez.

Se a spec não diz o suficiente para implementar, dizer isso e propor uma rodada de
`/aicf:criar-spec` — não preencher a lacuna por conta própria. Com a autonomia ligada, a lacuna segue
o "Decidir" do `autonomia.md`: a técnica se decide, a de comportamento recebe o mínimo e vira
anotação.

## Implementar

A spec é roteiro, não trilho: ao sair dela (pular etapa, trocar de abordagem, ferramenta que
ela não cita), dizer em uma linha o que vai fazer e por quê, antes de fazer.

**Avaliar se a mudança merece teste, e se merece começar pelo teste.** Correção de bug é o caso
claro dos dois: escrever primeiro o teste que falha, confirmar que falha pelo motivo certo, e
corrigir o código sem tocar no teste. Mudança de texto ou de configuração não pede nenhum dos
dois. No meio, a régua do vizinho: onde o projeto já testa, a mudança entra testada.

Código que merece teste entra no ponto que o item Testes da spec nomeia. **Com o Matt Pocock
instalado** (linha "Coleções de skills de workflow instaladas" do `CLAUDE.md`), escreve-se pelo
`/tdd`; sem ele, pelas regras acima. Testar em outro ponto, ou não testar o que a spec previu,
se diz em uma linha antes de fazer.

Código novo se parece com o código vizinho. Não ampliar o escopo: o que a spec pôs fora de
escopo fica fora. Simplificar o trecho que a demanda toca é parte dela; refatorar um trecho vizinho
que ela não toca é ideia nova, e ideia nova que aparecer no caminho vira registro para depois, não
código agora.

## Verificar e fechar

Rodar o passo de verificação ponta a ponta que a spec descreve — **só afirmar que funciona
depois de ver a saída do comando** — e daí invocar `/aicf:fechar-demanda`, que conduz o ritual
até o registro. **Não presumir o ritual pela memória desta skill.**

**Em branch própria ou worktree, integrar antes do relatório:** checks e revisão do fechamento
rodam na branch; depois, pergunta com opções — merge na branch de origem, PR, ou deixar a branch. O
commit de fechamento vai onde o código ficou. Com `depois de` ainda pendente, o merge na branch de
origem não entra nas opções, e o fechamento é parcial.

**Com a autonomia ligada**, integrar e publicar sem perguntar, em qualquer workspace, pelo "Publicar"
do `autonomia.md`: depois dos checks e da revisão, antes do relatório.
