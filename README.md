![AI Coding Flow — Skills em português para engenharia de software com IA](docs/assets/banner.png)

# AI Coding Flow Skills

_[English version](README.en.md)_

**Você não precisa escolher entre Superpowers e Matt Pocock: escolha os dois, com o aicf.**

O aicf é um plugin de skills para Claude Code e Antigravity que integra gestão de produto e engenharia de software, conduzindo o ciclo de vida de cada demanda, do registro ao fechamento. O [Superpowers](https://github.com/obra/superpowers) e as [skills do Matt Pocock](https://github.com/mattpocock/skills) são duas das coleções de skills de engenharia mais populares do GitHub: 302 mil e 298 mil estrelas em 2026-10-20[^estrelas]. O aicf une as duas, e dá para entrevistar a demanda por uma e implementar pela outra. Por cima delas, acrescenta o PRD, o roadmap, o registro de demandas e o relatório do que foi entregue. Sem nenhuma das duas instalada, o caminho aicf, que vem com o plugin, faz a entrevista e a implementação, por skills de instruções mínimas, baseadas em recomendações oficiais da Anthropic: o [AI-Native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook), que registra a ideia num `intent.md` antes da spec, e as [boas práticas do Claude Code](https://code.claude.com/docs/en/best-practices#let-claude-interview-you), que mandam entrevistar, escrever a spec e implementar a partir dela. São sete skills.

As duas coleções cobrem bem uma demanda por vez. Três perguntas ficam sem resposta:

- **Onde o projeto está?** As specs descrevem cada mudança, uma por uma. Nenhuma delas diz o que o produto é, para quem serve e o que ficou de fora por decisão.
- **Por que decidimos não fazer aquilo?** O motivo de descartar um caminho ficou na conversa com o agente, e a conversa não é salva. Semanas depois a mesma discussão volta.
- **O que saiu de fato?** A spec e o plano foram escritos antes de executar. Nenhum dos dois é atualizado com o que mudou durante a implementação.

## Instalação

O aicf roda em quatro harnesses, os agentes que carregam e rodam as skills. **Claude Code e Antigravity são alvos**: cada versão é testada neles. **Codex e opencode são compatíveis**: o aicf evita quebrar neles, mas não os testa a cada versão.

### Claude Code (alvo)

```
/plugin marketplace add hmaurus/skills
/plugin install aicf@aicodingflow
```

Para atualizar: `claude plugin update aicf@aicodingflow`.

### Antigravity (alvo)

O `agy` instala o plugin do Claude Code a partir de uma pasta, convertendo-o:

```bash
git clone https://github.com/hmaurus/skills ~/aicf
agy plugin install ~/aicf
```

Para atualizar: `git -C ~/aicf pull && agy plugin install ~/aicf`, que instala por cima.

O `~/aicf` é só sugestão, aqui e no opencode: qualquer pasta serve, contanto que a atualização — e, no opencode, a config — aponte para ela.

### Codex (compatível)

```bash
codex plugin marketplace add hmaurus/skills
codex plugin add aicf@aicodingflow
```

Para atualizar: `codex plugin marketplace upgrade aicodingflow`.

### opencode (compatível)

O opencode lê as skills direto do clone, pela chave `skills` da config:

```bash
git clone https://github.com/hmaurus/skills ~/aicf
```

No `~/.config/opencode/opencode.json` (ou `.jsonc`), que vale em todos os projetos, ou no `opencode.json` de um projeto:

```json
"skills": { "paths": ["~/aicf/skills"] }
```

Use a forma com `paths`. A lista direta, `"skills": ["~/aicf/skills"]`, aparece no schema publicado, mas o opencode 1.17 recusa a config com ela.

Para atualizar: `git -C ~/aicf pull`. **O opencode não esconde `setup`, `prd` e `ajuda` do agente.** Nos outros harnesses só você as invoca; no opencode o agente pode chamá-las sozinho.

### Depois de instalar

Abra uma sessão nova: as skills carregam no início da sessão e não trocam a quente. Em projeto novo, comece pelo `setup`. Em projeto que já existe, pela `ajuda`, que explica o ciclo.

| Harness | Como invocar uma skill |
| --- | --- |
| Claude Code | `/aicf:setup` |
| Antigravity | `/aicf:setup` |
| Codex | `$aicf:setup` |
| opencode | pedir pelo nome, sem prefixo: "use a skill setup" |

As skills escrevem `/aicf:nome` quando citam umas às outras. No Codex e no opencode, traduza pela tabela.

## O ciclo

Toda demanda passa pelas mesmas quatro fases. Cada uma a deixa num estado, que é a pasta onde o arquivo mora ou o label da issue.

```mermaid
flowchart LR
  R[Registro<br/>backlog ou intent]
  E[Entrevista<br/>spec]
  I[Implementação<br/>o código, e continua spec]
  F[Fechamento<br/>concluída]
  R --> E --> I --> F
  F -.-> R
```

- **Registro** — a ideia gravada, mesmo antes de madura. Fica em backlog se ainda é incerta, em intent se já está decidida.
- **Entrevista** — perguntas até não sobrar decisão em aberto. A demanda vira spec.
- **Implementação** — alguém executa a spec, pelo caminho aicf, pelo Superpowers ou pelo Matt. O estado não muda.
- **Fechamento** — o relatório do que foi feito, com o que saiu diferente do planejado. A demanda vai para concluída.

Cada demanda é um arquivo versionado no repositório, ou uma issue do GitHub. Você escolhe qual no setup.

## O problema que isso resolve

![O aicf: gestão de produto em cima; Superpowers, Matt Pocock e o caminho aicf embaixo](docs/assets/hero.svg)

### Onde o projeto está?

`/aicf:prd` entrevista você e escreve o `PRD.md`. Ele tem uma seção "fora de escopo, por decisão", que guarda o que você resolveu não fazer e o motivo.

### Por que decidimos não fazer aquilo?

`/aicf:criar-spec` conduz a entrevista de uma demanda e grava o resultado num arquivo do repositório, incluindo o que foi decidido **não** fazer.

### O que saiu de fato?

`/aicf:fechar-demanda` pede um relatório do que foi entregue e o guarda junto da demanda. Ele roda seja qual for o caminho de implementação: o do aicf, o do Superpowers ou o do Matt.

## Começando um projeto novo

**1. `/aicf:setup`.** Monta a base: o `PRD.md`, o lugar onde as demandas vão morar e o `CLAUDE.md` da raiz, que é o arquivo que o agente lê no início de toda sessão.

Ele pergunta o nome do projeto, uma ou duas frases sobre ele, se a demanda vive em arquivo ou em issue e o que fazer com os padrões de engenharia. As ferramentas que você já usa (gerenciador de senhas, documentação de bibliotecas, coleções de skills) ele procura na máquina e só pergunta pelo que não encontrar. Se o diretório ainda não for um repositório git, ele oferece o `git init` antes da pergunta sobre onde as demandas moram. No fim, deixa o que criou no primeiro commit em `main` e te entrega em `develop`, a branch de trabalho.

**2. Preencher o `PRD.md`.** Ele nasce com as seções e uma pergunta em cada uma. `/aicf:prd` entrevista seção por seção e escreve o arquivo, começando pelo problema em vez da solução.

<details>
<summary>Por que o PRD não passa pelo ciclo da demanda</summary>

Uma spec descreve uma mudança, com escopo e um estado "pronto". O PRD descreve o produto, e é revisado toda vez que uma decisão o contraria. Se o PRD virasse uma demanda, a entrevista dela discutiria como escrever o arquivo, e as perguntas que importam (público, fora de escopo) continuariam sem resposta. Depois viria um fechamento pedindo relatório, arquivamento e check de lint num `.md`.

</details>

**3. Listar o que o produto precisa ter.** Cada item vira uma linha do `ROADMAP.md`, ou uma issue de backlog. Quando um item ganha registro próprio, a linha dele sai do roadmap, para não haver dois lugares guardando o mesmo item.

**4. Primeira demanda.** `/aicf:criar-spec` para amadurecer, `/aicf:implementar-spec` para executar e fechar. Daí em diante o ciclo se repete.

As fases de entrevista e de implementação aceitam o Superpowers e as skills do Matt Pocock, se estiverem instalados, e dá para entrevistar por um e implementar pelo outro. O registro de demandas não muda, e a demanda anota qual caminho foi usado.

## As skills

São sete. A diferença entre elas é quem pode chamar cada uma.

**Você digita.** Só existem quando você as chama; as duas primeiras conduzem uma sessão inteira.

| Skill | Quando | O que faz |
| --- | --- | --- |
| `/aicf:setup` | uma vez, no projeto novo | Inicializa o repositório git se faltar, pergunta se a demanda mora em arquivo ou em issue e monta o que a escolha pedir: `docs/projeto/` com PRD, roadmap e as pastas de demanda, ou o repositório no GitHub e os três labels `aicf:*`. Nos dois casos cria o `CLAUDE.md` (com `AGENTS.md` apontando para ele), um `README.md`, os padrões de engenharia se você quiser, o primeiro commit em `main` e a branch `develop` |
| `/aicf:prd` | começo do projeto, e quando o PRD envelhece | Entrevista sobre o produto e escreve o `PRD.md`. Na revisão, confere o PRD contra as demandas, os ADRs e o glossário antes de perguntar, e entrevista só o que o projeto não responde |
| `/aicf:ajuda` | quando quiser reler o método | O mapa: o ciclo, o que cada fase produz e as convenções do registro de demandas |

**Você digita, ou o agente alcança sozinho.** Respondem a pedidos em linguagem natural, como "me entreviste sobre X" ou "implementa a spec Y", e o agente as carrega quando reconhece a intenção.

| Skill | Quando | O que faz |
| --- | --- | --- |
| `/aicf:criar-spec` | fase de entrevista | Interroga até não sobrar decisão em aberto, depois escreve a spec, com a sugestão de caminho de implementação. `/aicf:criar-spec #12` adota uma issue que já existe |
| `/aicf:implementar-spec` | fase de implementação | Decide o caminho pela sugestão da spec, implementa e verifica. Ao final chama o fechamento |
| `/aicf:fechar-demanda` | fase de fechamento | Checks, relatório, arquivamento e promoção de conhecimento, seja qual for o caminho de implementação |
| `/aicf:proxima-demanda` | entre uma demanda e outra | Lê o corpo de tudo o que está aberto, no registro e fora dele (branch não integrada, ticket, plano), e sugere a próxima, com as alternativas e o comando de entrada |

As skills são pequenas de propósito. Elas dizem o que o agente não teria como inferir: onde gravar, o que registrar e quando fechar. O que a ferramenta já faz bem, e o que se decide melhor no caso concreto, fica com o agente.

<details>
<summary><strong>Deixar rodando sozinho</strong> — a linha que desliga as perguntas da implementação</summary>

Por padrão, o aicf pergunta: qual caminho seguir, se roda a revisão de código, o que fazer com a branch. Para o agente ir da spec pronta até a publicação e o fechamento sem perguntar, escreva esta linha no `CLAUDE.md`:

```
**Autonomia:** até a produção
```

No `~/.claude/CLAUDE.md` ela vale para todos os seus projetos no Claude Code; no `CLAUDE.md` de um projeto, só para ele. `**Autonomia:** desligada` desliga num projeto. O que você diz no pedido vence as duas: "autônomo até o deploy" liga ali, "pergunte antes de publicar" segura só a publicação.

A entrevista continua com você, e é nela que o agente pede as autorizações que a implementação vai precisar. Com a linha ligada, a spec criada já vale como aprovada. Depois disso, ele só para e espera você em seis casos:

1. a publicação ou a migration falhou em produção, mesmo depois de uma nova tentativa;
2. é preciso apagar dado, ou fazer algo irreversível, que a spec não previu;
3. é preciso gastar dinheiro, ou usar credencial ou conta de terceiro, sem autorização;
4. é preciso mandar mensagem a quem usa o produto, ou publicar em seu nome;
5. é preciso mudar termos de uso, contrato ou licença;
6. o resultado sairia diferente do que a spec promete, ou reprovado na verificação dela.

Na primeira entrevista de cada projeto, o agente pergunta se essa lista muda ali e grava a resposta na seção `### Execução autônoma` do `CLAUDE.md`. No fim de cada demanda, o relatório diz o que ele decidiu sem você e o que ficou para você fazer.

Demanda grande demais para uma sessão, com as skills do Matt Pocock instaladas, ainda precisa de alguém para abrir as sessões: o `/to-tickets` e o `/implement-spec` só rodam digitados por você, e o agente termina entregando o comando pronto.

**A sessão precisa rodar sem pedidos de permissão**, senão ela para no primeiro. Isso é configuração do Claude Code, não do aicf. O modo `auto` executa sem pedir, com verificações de segurança em segundo plano. O `bypassPermissions` dispensa quase todas as conferências, e a documentação o indica [só para ambiente isolado](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode), como container ou máquina virtual.

</details>

<details>
<summary><strong>Várias demandas ao mesmo tempo</strong> — uma conversa que abre e acompanha as outras</summary>

Você pode falar com uma sessão só, a **central**, e deixar que ela abra as outras: a que entrevista você e as que implementam, uma por spec. O aicf traz o método, em [`central.md`](skills/implementar-spec/central.md): quando duas specs podem andar juntas, quem publica primeiro, como conferir que uma demanda terminou e o que limpar depois. Serve também para quem abre as sessões à mão. Para usar, peça à sessão que leia esse arquivo e conduza as demandas por ele. Não há comando para isso, e o método depende do Claude Code.

Quando uma spec não pode ser publicada antes de outra, isso fica escrito nela, no campo `depois de` da linha `Processo`. Com a autonomia ligada, o `/aicf:implementar-spec` adianta o código numa branch, espera a outra chegar à produção e só então publica. O `/aicf:proxima-demanda` lê o mesmo campo: recomenda primeiro a que as outras esperam, não sugere o que já está em andamento noutra sessão e diz se há um par que pode andar junto.

</details>

<details>
<summary><strong>Onde as coisas ficam</strong> — a estrutura de pastas, ou os labels</summary>

No modo arquivo, a pasta diz a maturidade do documento:

```
docs/projeto/
├── PRD.md             # o porquê do produto: visão, público, modelo
├── ROADMAP.md         # o que ainda não tem arquivo: Próximas e Backlog
├── backlog/           # ainda não está claro que será feita
├── intents/           # decidida, ainda não entrevistada
├── specs/             # pronta para implementar
└── concluidas/        # arquivadas, com relatório
```

Uma demanda é a unidade de trabalho. O arquivo que a descreve nasce como **intent**, vira **spec** quando está pronta para implementar (o mesmo arquivo, movido) e termina em `concluidas/` com o relatório. As quatro pastas ficam no mesmo nível, para que mover o arquivo não quebre os links relativos que saem dele.

No modo issue, a maturidade fica num label (`aicf:backlog`, `aicf:intent`, `aicf:spec`). A demanda é uma issue só, do nascimento ao fechamento: o label troca, o número não. Concluída é a issue fechada, com o relatório num comentário. Nesse modo `docs/projeto/` guarda só o `PRD.md`. O PRD, os ADRs e o glossário ficam em arquivo nos dois modos.

Você troca de modo editando uma linha do `CLAUDE.md`. A linha ausente significa arquivo, então projeto criado antes desta opção segue funcionando sem tocar em nada. A escolha vale do ponto em diante: não há migração, o que está em arquivo fica onde está, e demanda nova nasce na mídia nova.

| | Arquivo | Issue |
| --- | --- | --- |
| Setup | nenhum | precisa de `gh`, login e remote |
| Offline | sobrevive ao `git clone` sem rede | não |
| Busca | entra no `grep` do repositório | busca do GitHub |
| Conversa | não tem | comentário e notificação |
| Contribuição de fora | issue como entrada, triada para arquivo | dois cliques |
| Referência | caminho do arquivo | `#12`, e `Fixes #12` fecha pelo merge |

O default é arquivo, porque funciona sem `gh`, sem login e sem remote.

Se o seu projeto precisar de outra estrutura, escreva a diferença no `CLAUDE.md` da raiz ou em `.claude/rules/`, nunca num `CLAUDE.md` dentro de `docs/projeto/`. Um `CLAUDE.md` de subpasta só entra no contexto quando o agente lê um arquivo daquela pasta, e registrar uma demanda nova não exige isso.

</details>

<details>
<summary><strong>Comandos vizinhos que valem conhecer</strong> — e para que serve cada um</summary>

Nenhum deles vem com o aicf. São das coleções [Superpowers](https://github.com/obra/superpowers) e [Matt Pocock](https://github.com/mattpocock/skills), as duas que o aicf integra, e valem se você as tem instaladas.

**Antes de escrever a demanda**

- `grill-me` (Matt) — contesta a ideia com perguntas, até cada ramo da decisão estar resolvido. Não grava nada; o resultado entra na entrevista.
- `grill-with-docs` (Matt) — o mesmo interrogatório, gravando no caminho: o termo resolvido vai para o `GLOSSARY.md`, e a decisão difícil de reverter vira ADR ([`SKILL.md` dele na v1.3.1](https://github.com/mattpocock/skills/blob/v1.3.1/skills/engineering/grill-with-docs/SKILL.md), que chama `grilling` e `domain-modeling`).
- `wayfinder` (Matt) — mapeia um pedido grande demais para uma sessão como tickets de decisão no seu tracker, e resolve um por vez. O mapa vale para aquele pedido.
- `domain-modeling` (Matt) — grava o vocabulário do projeto num `GLOSSARY.md`.

**Na fase de entrevista, no lugar de `/aicf:criar-spec`**

- `brainstorming` (Superpowers) — entrevista até um design aprovado; a spec sai dele pelo `/aicf:criar-spec`.
- `grill-with-docs` (Matt) — entrevista por interrogatório; a spec sai da conversa pelo `/aicf:criar-spec`, que o agente invoca ao terminar.

**Na fase de implementação, no lugar de `/aicf:implementar-spec`**

- `writing-plans` + `subagent-driven-development` (Superpowers) — o plano vai para arquivo, e subagentes executam tarefa por tarefa.
- `to-tickets` + `implement` ou `implement-spec` (Matt) — a spec vira tickets com dependência declarada entre eles, executados um por vez pelo `implement`, ou em paralelo pelo `implement-spec`, que põe cada ticket numa worktree e junta tudo numa branch de integração.
- `code-review` (Matt) — revisa o diff em dois eixos, padrões do repositório e fidelidade à spec, em subagentes paralelos.

Dá para entrevistar por um caminho e implementar por outro. Esses fluxos gravam quantidades diferentes de documentação: nos caminhos do próprio aicf o plano de implementação não é persistido no repositório.

</details>

<details>
<summary><strong>Por que este, e não o Superpowers, o Matt Pocock, o GSD ou o BMAD</strong></summary>

O Superpowers e as skills do Matt Pocock cobrem uma demanda por vez: entrevistam a ideia, produzem uma spec, quebram em tarefas e executam. Os dois gravam arquivos. O Superpowers grava spec e plano no caminho _architectural_. O Matt publica spec e tickets no tracker escolhido no setup dele (GitHub, GitLab, markdown local, ou outro descrito em prosa) e mantém glossário e ADRs.

Esses arquivos descrevem uma demanda e são escritos antes da execução. Três coisas não aparecem em nenhum dos dois:

- **Documento de produto.** Nenhum deles cria um arquivo dizendo o que o produto é, para quem serve e o que ficou fora por decisão. O Matt guarda pedidos recusados em `.out-of-scope/<conceito>.md`, com o motivo. Isso cobre um pedido de cada vez.
- **Planejamento entre demandas.** O `brainstorming` do Superpowers decompõe um pedido grande em subprojetos e trabalha o primeiro; os outros ficam na conversa. O `wayfinder` do Matt monta um mapa de tickets para um pedido grande, com `Not yet specified` para o que ainda não dá para detalhar, e esse mapa termina junto com aquele trabalho. Nenhum dos dois mantém uma lista que atravesse várias demandas.
- **Registro depois da execução.** O `implement` do Matt termina no commit sem fechar o ticket; o `implement-spec` resolve os tickets ao terminar, ou pelo merge do PR que abre; nenhum dos dois marca critérios de aceite. O Superpowers revisa o código contra o plano a cada tarefa, mas não atualiza o plano nem a spec com o que mudou. No aicf o `fechar-demanda` pede um relatório na própria demanda, e é ali que ficam as diferenças entre o que foi planejado e o que saiu.

Se você já usa uma dessas coleções, pode continuar com ela e somar a outra. O aicf acrescenta a gestão de produto e faz a passagem entre as fases; dentro de cada fase, quem manda é o caminho escolhido.

**GSD e BMAD já têm essa parte.** O `PROJECT.md` do GSD Core tem "What This Is", "Core Value", "Out of Scope" com o motivo e "Key Decisions"; `complete-milestone` e `extract-learnings` fazem o que o `fechar-demanda` faz aqui. A diferença é que nos dois a gestão de produto vem junto com um motor de execução próprio: 72 comandos `/gsd-*` no GSD Core, 30 skills e `uv` obrigatório no BMAD. O aicf deixa esse motor de fora por decisão ([ADR 0001](docs/adr/0001-fronteira-de-fase.md)): dentro da fase de implementação quem manda é o método que você escolheu. O GSD entrega mais coisas que o aicf. A escolha é entre adotar o motor de execução dele ou usar o Superpowers e o Matt Pocock com o aicf.

</details>

## Sobre

Feito para o curso [Claude Code: Criador de Apps](https://aicodingflow.com/curso), do [AI Coding Flow](https://aicodingflow.com). Use à vontade, com ou sem o curso.

Sugestões e problemas entram por [issue](https://github.com/hmaurus/skills/issues/new/choose). Cada uma é triada para `docs/projeto/`, e a issue fecha com o link do arquivo que ela gerou, ou com o motivo da recusa.

MIT.

[^estrelas]: `gh api repos/obra/superpowers --jq .stargazers_count` e `gh api repos/mattpocock/skills --jq .stargazers_count`.
