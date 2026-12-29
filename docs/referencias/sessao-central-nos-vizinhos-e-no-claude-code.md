# Sessão central nos vizinhos e no Claude Code — pesquisa de 2026-12-29

O que já existe para trabalhar com uma **sessão central**: uma conversa que fica aberta com o
usuário, abre outras sessões para entrevistar e implementar, acompanha e relata. Lido em fonte
primária: código e skills dos repositórios, e a documentação e o changelog do Claude Code. Serve à
spec [uma sessão central não tem apoio do aicf](../projeto/concluidas/uma-sessao-central-nao-tem-apoio-do-aicf.md).

Nenhuma ferramenta dos vizinhos foi instalada nem executada: o que está aqui é o que as skills, os
prompts e a documentação deles dizem. O que foi testado no Claude Code está marcado como testado.

## Conclusão

1. **Nenhum dos onze repositórios lidos cobre a cadeia inteira**: central → entrevista em outra
   sessão, com a spec aprovada lá → aviso → implementação autônoma até a produção → relato. Cada um
   cobre um trecho.
2. **O Claude Code já traz as peças para abrir, listar, avisar e encerrar sessões.** Falta o
   método: onde a aprovação fica gravada, como decidir o que anda em paralelo, quem publica
   primeiro e o que para no usuário.
3. **Várias specs ao mesmo tempo é o ponto menos resolvido.** Quase tudo o que existe trata do
   paralelo dentro de uma spec.
4. **Quase todos param no humano antes da `main`.** Autonomia até a produção é uma escolha mais
   solta que a dos vizinhos, e pede freios próprios.

## Como reproduzir

Os comandos usam `$R` como diretório dos clones, nos shas da tabela, e `$D` como diretório da
documentação baixada. A documentação do Claude Code não tem sha: as frases são as de 2026-12-29.

```bash
R=/tmp/central; D=/tmp/central-docs; mkdir -p $R $D
while read repo sha; do
  git clone -q https://github.com/$repo $R/${repo#*/} && git -C $R/${repo#*/} checkout -q $sha
done <<'FIM'
obra/superpowers 522986dabe61efd8bee711a6ffe30df679cf6195
obra/claude-session-driver 319bb0fe2960ba8f3a7eff2f786f9c57e284eecc
mattpocock/skills 558baad362af1352fb24c7998d758ba15ed8d581
open-gsd/gsd-core f48ee5f7460ccc18d72351e42f45197dbf390c5f
open-gsd/gsd-pi 8bf9fd435b6cdd557c77d918c23e099011f82e9f
bmad-code-org/BMAD-METHOD 2047f07bc848a1f92fa28790237092cf3d260427
github/spec-kit 571736d35db0f0611f2faf90bc0703f2eb632670
Fission-AI/OpenSpec 7c853de78c51fc31a2728296f38eae754b9798d5
OrchestratorInc/agent-orchestrator 36c1dfdb9e3929ce84eec5313b26641f6c1542ff
asheshgoplani/agent-deck caec56d721bf9941056e0127588be74439c1fe57
gastownhall/gastown c781c1204077a55db0f0a5413293d518ca69ee43
FIM
for p in agent-view cross-session-messaging sessions agent-teams settings-reference permission-modes worktrees; do
  curl -sL https://code.claude.com/docs/en/$p.md -o $D/$p.md
done
curl -sL https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md -o $D/CHANGELOG.md
```

## O que o Claude Code já traz

Versão instalada na pesquisa: 2.1.358.

| Necessidade | O que atende | Limite | Conferir |
| --- | --- | --- | --- |
| Abrir uma sessão que trabalha sozinha | `claude --bg --name <nome>` ([doc](https://code.claude.com/docs/en/agent-view)) | é _research preview_ | `grep -ci 'research preview' $D/agent-view.md` → ≥ 1 |
| Saber o que está em andamento | `claude agents --json --all`, a forma suportada de ler o estado de fora | não diz de que demanda é a sessão: isso depende do nome | `grep -c 'is the supported way to read session state' $D/agent-view.md` → 1 |
| Uma sessão mandar mensagem a outra | `SendMessage`, desde a 2.1.224 ([doc](https://code.claude.com/docs/en/cross-session-messaging)). Sessão ociosa acorda com a mensagem | só alcança sessão com processo rodando | `grep -c 'starts a new turn with the message' $D/cross-session-messaging.md` → 1 |
| Ser avisado de que a outra terminou | `SendMessage` com `notify_when_idle`, desde a 2.1.236. Não há consulta repetida | um aviso só; cai depois de 12 horas; "ociosa" é ter terminado um turno, não a tarefa | `grep -c 'no notice arrives within 12 hours' $D/cross-session-messaging.md` → 1 |
| Isolar duas sessões no mesmo repositório | `claude --worktree`, ou a worktree que a sessão `--bg` cria ([doc](https://code.claude.com/docs/en/worktrees)) | apagar a sessão apaga a worktree criada pelo Claude Code: commitar antes | `grep -c 'worktrees are deleted with the session' $D/agent-view.md` → 1 |
| Um time com líder | agent teams ([doc](https://code.claude.com/docs/en/agent-teams)) | experimental, desligado por padrão, e o time vive dentro da sessão do líder | `grep -c 'Agent teams are experimental and disabled by default' $D/agent-teams.md` → 1 |

O que esses limites mudam no processo:

- **Mensagem de outra sessão nunca vale como aprovação do usuário**
  (`grep -c 'never counts as your consent' $D/cross-session-messaging.md` → 1). A aprovação tem de ser
  dada na sessão que perguntou, ou estar gravada num lugar que a outra sessão leia.
- **Sessões em modos de permissão diferentes não se falam por padrão.** As que pulam os pedidos de
  permissão (`bypassPermissions`) formam uma classe e todas as outras, inclusive `auto` e `dontAsk`,
  formam a outra; entre classes, a mensagem fica retida até alguém aprovar
  (`grep -c 'count as prompting' $D/cross-session-messaging.md` → 1). A configuração
  `crossSessionInbound: "accept"`, no `settings.json` do usuário, entrega sempre
  (`grep -c 'crossSessionInbound' $D/settings-reference.md` → ≥ 1). A alternativa é abrir todas no
  mesmo modo.
- **Sessão ociosa pode ser desligada depois de uma hora** sem ninguém dentro
  (`grep -c 'unattached for an hour or more' $D/agent-view.md` → 1). A conversa fica salva e volta
  quando alguém entra nela. Laço, monitor ou subagente rodando conta como trabalho e evita o
  desligamento.
- **Só alguns trabalhos em segundo plano contam como ocupada:** subagente, workflow, monitor e laço. O
  comando comum de shell não está na lista
  (`grep -c 'A running subagent, workflow, monitor' $D/agent-view.md` → 1), e tem limite de tempo em sessão
  desassistida: 2 horas no máximo, 10 minutos por padrão no `claude -p`. Espera longa se faz com o
  `Monitor`, em rodadas de 30 minutos. No `claude -p` é o contrário: o monitor é que é cortado em 10
  minutos.
- **O `/clear` conserva o nome só quando ele foi dado** com `--name` ou `/rename`
  (`grep -c 'but not an AI-generated session title' $D/sessions.md` → 1). Uma central sem nome
  próprio perde o endereço ao ser limpa.
- **Notificações usam o mesmo filtro.** Com `hold` de um dos lados, o aviso de ociosa chega ao
  usuário e não ao agente (`grep -c 'the notice arrives with less' $D/cross-session-messaging.md` → 1).
- **`bypassPermissions` é indicado só para ambiente isolado**
  (`grep -ci 'isolated containers and VMs only' $D/permission-modes.md` → ≥ 1). Um plugin público
  não deveria exigi-lo.

**Testado em 2026-12-29, na 2.1.358**, com uma sessão descartável:

- A inscrição por `notify_when_idle` numa sessão ocupada gerou um aviso, com a hora e uma linha de
  resumo do que ela respondeu, e abriu um turno novo em quem pediu.
- Parada com `claude stop`, a sessão não recebeu a mensagem seguinte, e quem mandou viu o erro
  (`HTTP 409`, "is not active"). A mensagem não fica guardada para depois.

- Um comando que só o usuário digita (`disable-model-invocation: true`), passado como texto inicial do
  `claude --bg`, roda: `claude --bg --name teste -- "/aicf:ajuda"`. O mesmo vale para o `claude -p`, em que o
  `/to-tickets` do Matt, com a ordem de aceitar a própria divisão, publicou os tickets sem esperar aprovação e
  sem fazer commit deles.

- `claude rm` logo depois do `claude stop` pode ser recusado pela trava da worktree, porque o processo
  ainda está terminando; segundos depois, funciona, e apaga também a worktree e a branch dela.

**Não testado:** se a inscrição sobrevive ao `/clear` de quem pediu (a documentação não diz).

## O que os vizinhos fazem

| Repositório | O que resolve | O que não resolve | Usar em vez de construir? |
| --- | --- | --- | --- |
| **Superpowers** | implementação longa sem perguntas: quatro motivos de parada, e o resto se decide e se anota | não tem central; proíbe implementadores em paralelo; o destino do código é pergunta ao usuário | sim, como caminho de uma spec, que o aicf já oferece |
| **Matt Pocock**, `ea` | uma central que só conversa, delega a subagentes e guarda o que aprende em arquivos | a entrevista fica na própria central; nada sobre várias specs nem publicação; está em `in-progress`, fora do plugin | não ainda: foi criada em outubro como `chief-of-staff` e mudou de nome em 2026-12-15 |
| **Matt Pocock**, `implement-spec` | paralelo dentro de uma spec, por bloqueio entre tickets | termina na branch de integração | sim, como caminho de uma spec, que o aicf já oferece |
| **claude-session-driver** (do autor do Superpowers) | uma sessão abre, comanda e lê outras | nenhuma regra de paralelo nem de integração | não: o `claude --bg` cobre |
| **gsd-core** | antes de abrir agentes, compara os arquivos de cada plano; os que dividem arquivo vão em sequência. Relê o disco a cada passo | sessões separadas que se avisam | não: exige a estrutura `.planning/` inteira |
| **gsd-pi** | várias frentes, cada uma com processo e worktree | sobreposição de arquivos só gera aviso | não: roda no agente Pi |
| **BMAD** | a spec pronta é um `status` gravado no arquivo, e a sessão para ali | várias specs em sessões diferentes | não: copiar a ideia do status |
| **spec-kit** | portões de aprovação na spec e no plano | central e várias specs, fora extensões da comunidade | não |
| **OpenSpec** | várias mudanças abertas são caso normal | o conflito só aparece ao arquivar | não |
| **agent-orchestrator** | central, worker em worktree e aviso em três formas: terminou, bloqueado, esperando | entrevista; ordem entre trabalhos prontos; o acompanhamento é por PR | possível, com um aplicativo e um banco a mais |
| **agent-deck** | central que acorda quando a filha termina; estado em arquivo legível | entrevista e ordem; deploy sempre sobe ao humano | o primeiro a testar, se o `claude --bg` não bastar |
| **Gas Town** | fila que testa e integra na `main` sem pedir | muitos papéis permanentes para quem trabalha sozinho | não |

As frases que sustentam a tabela:

```bash
grep -n 'Four things stop you, and only these' $R/superpowers/skills/subagent-driven-development/SKILL.md
grep -n 'Never dispatch multiple implementation subagents in parallel' $R/superpowers/skills/subagent-driven-development/SKILL.md
grep -n 'run interviews and check in with them from this session' $R/skills/skills/in-progress/ea/SKILL.md
git -C $R/skills show -s --format='%cs %s' 4cf254e                                  # 2026-12-15, chief-of-staff vira ea
grep -c 'in-progress' $R/skills/.claude-plugin/plugin.json                          # 0: fora do plugin
grep -n 'they postpone them to merge time' $R/skills/docs/engineering/implement-spec.md
grep -n 'Intra-wave files_modified overlap check' $R/gsd-core/gsd-core/workflows/execute-phase.md
grep -n 'never completion order' $R/gsd-core/docs/FEATURES.md
grep -n 'File overlaps are warnings, not blockers' $R/gsd-pi/docs/user-docs/parallel-orchestration.md
grep -n 'Spec checkpoint' $R/BMAD-METHOD/skills/method/bmad-agent-dev/references/factory-contract.md
grep -n 'The one place conflicts show up' $R/OpenSpec/docs/team-workflow.md
grep -n 'There are no progress or milestone reports' $R/agent-orchestrator/backend/pkg/orchestratorv2/worker.go
grep -n 'Do not merge unless explicitly asked' $R/agent-orchestrator/backend/internal/session_manager/prompt.go
grep -n 'Should I deploy to production' $R/agent-deck/conductor/conductor-claude.md
grep -n 'Per-rig merge queue processor' $R/gastown/README.md
```

Duas issues abertas que valem acompanhar:

- [obra/superpowers#2599](https://github.com/obra/superpowers/issues/2599) (2026-10-22), do autor:
  paralelo com o pacote de base feito antes, sozinho, e um integrador por vez.
- [mattpocock/skills#1370](https://github.com/mattpocock/skills/issues/1370) (2026-11-01): subagente
  que abre outro subagente em segundo plano não recebe o resultado do filho. É um motivo para a
  central abrir sessões, e não subagentes de subagentes.

## Ideias que a proposta aproveita

- **A aprovação é um campo gravado na spec, não uma mensagem** (BMAD). Se o aviso se perde, a spec
  aprovada continua no disco.
- **O aviso é curto e só tem casos que pedem ação**: terminou ou bloqueou (agent-orchestrator).
- **A central relê o disco e confere no repositório**, sem confiar no relato da outra sessão nem na
  própria conversa (gsd-core).
- **Comparar os arquivos antes de pôr em paralelo; na dúvida, em sequência** (gsd-core).
- **Lista fechada do que para; o resto se decide e se registra** (Superpowers).
