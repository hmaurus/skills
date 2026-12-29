# AGENT — Projeto \<NOME\>

## O que é

> A preencher.

## Lema

**Simplicidade e manutenibilidade acima de tudo.** Havendo trade-off entre a solução mais completa e a mais direta, escolher a direta — desde que entregue o resultado. Sinais de que complicou: dois mecanismos para a mesma coisa, estado duplicado que precisa ficar sincronizado, abstração para um futuro que ninguém pediu. Na dúvida sobre como fazer, o padrão oficial do framework, não um próprio: padrão oficial não é over-engineering; camada opcional é.

## Registro

**Memory é atalho do agente — quem precisa saber é o repositório.** Decisões, IDs, gotchas e lições vivem em `docs/`, no `CLAUDE.md` e no código. Memory pode sumir ou ficar desatualizada; validar contra o repositório antes de confiar.

**Exceção:** credenciais ficam em `.env` (não commitado) ou no gerenciador de senhas. Nunca no repositório, nunca em memory.

**Glossário do domínio** (`GLOSSARY.md`) e **decisões difíceis de reverter** (ADR em `docs/adr/`, numerado e imutável) nascem quando houver o primeiro termo ambíguo ou a primeira decisão a registrar — o passo 3 do ritual de fechamento manda escrever nos dois.

**Este arquivo é lido inteiro em toda sessão.** O alvo que a documentação do Claude Code publica é abaixo de 200 linhas, e o Antigravity carrega só os primeiros 24.000 bytes (`wc -lc CLAUDE.md` mede os dois); regra que só vale para uma parte do código vai para `.claude/rules/<tema>.md` com `paths:` no frontmatter (no Antigravity, `.agents/rules/<tema>.md` com `trigger: glob` e `globs:`), e procedimento de vários passos vira skill. `/doctor` propõe cortes do que o agente já deduz do código.

## Processos de desenvolvimento

Duas camadas: a **gestão de produto** registra o que será feito e o que foi feito, e é sempre a mesma; a **engenharia de software** é como o código sai, por um caminho em cada fase: o caminho aicf, o Superpowers ou o Matt Pocock, as duas coleções que o aicf integra. Uma demanda passa por quatro fases: registro → entrevista → implementação → fechamento.

**O mapa do método está em `/aicf:ajuda`, que só o usuário invoca** — ciclo, o que cada fase produz e as convenções do registro de demandas. **O fechamento — relatório e ritual — está em `/aicf:fechar-demanda`**, que o agente aplica ao concluir qualquer demanda, seja qual for o caminho.

**Coleções de skills de workflow instaladas:** \<nenhuma | os nomes que o setup detectou\>. _(São os caminhos de entrevista e implementação que o aicf pode oferecer além do dele. As skills de caminho do Matt Pocock — `grill-with-docs`, `to-spec`, `to-tickets`, `implement` e `implement-spec` — só o usuário invoca, e não aparecem na lista de skills do agente: instalado é o que esta linha diz.)_

**Mídia do registro:** \<arquivos em `docs/projeto/` | issues (GitHub) — o valor que o setup perguntou\>

Seis regras valem antes de abrir qualquer doc:

- **Na entrevista, o caminho é pergunta ao usuário; na implementação, o agente segue a sugestão gravada na spec quando o caso é óbvio — caminho aicf direto e diff que cabe numa frase — e pergunta com opções nos demais.** Com a autonomia ligada (linha `**Autonomia:**` com o valor `até a produção`, neste arquivo ou no global do harness), a implementação não é pergunta, nem aqui nem na passagem entre fases: vale o `autonomia.md` do `/aicf:implementar-spec`. O agente sugere pelo ponto forte que couber ao caso; a decisão é do usuário quando há escolha real. A entrevista entra por `/aicf:criar-spec`, ou, se instalados, por `brainstorming` (Superpowers) ou `grill-with-docs` (Matt Pocock). O critério para sugerir: `/aicf:criar-spec` quando faltam decisões pontuais; `brainstorming` quando o desenho está aberto, com alternativas a comparar; `grill-with-docs` quando a demanda cria termo ou decisão de domínio, que ele grava no `GLOSSARY.md` e em ADR.
- **Ideia que surge no meio de outra demanda** → registrar pela receita da mídia (`skills/midia/` do plugin aicf, a mesma que o `/aicf:criar-spec` segue), com o estado decidido por **certeza, não urgência** (decidido é o que já se resolveu fazer, mesmo que não agora; incerto é o que ainda não se sustenta), e voltar ao que estava sendo feito.
- **O método escolhido fecha o código; o aicf fecha a demanda.** Rodar o processo de implementação inteiro — inclusive o passo de integração que ele encadeia — e só então `/aicf:fechar-demanda`.
- **A passagem entre fases é do aicf.** Terminada a conversa do `brainstorming` (Superpowers) ou do `grill-with-docs` (Matt Pocock), o agente invoca o `/aicf:criar-spec`, que parte do que a conversa decidiu e grava a spec com `entrevista: brainstorming` ou `entrevista: grill-with-docs` na linha `Processo`; então o agente para e pergunta o caminho da implementação. Pelo `brainstorming`, a spec parte do design aprovado — o arquivo do caminho _architectural_ ou o design curto do _bounded_ —, e o `writing-plans` que ele chama é passagem de fase, não encadeamento. Pelo Matt, o agente conduz a entrevista invocando `grilling` e `domain-modeling`, que é o que o `grill-with-docs` faz. **Spec mora só onde a mídia do registro manda** (`docs/projeto/specs/`, ou issue `aicf:spec`), qualquer que seja a skill que a escreva — nunca em `docs/superpowers/specs/` nem em `.scratch/`.
- **Bug de causa desconhecida** → depurar de forma sistemática antes de propor correção; se `systematic-debugging` (Superpowers) ou `/diagnosing-bugs` (Matt Pocock) estiverem instalados, usar.
- Operação que se repete vira **skill** em `.claude/skills/` (no Antigravity, `.agents/skills/`), não improviso na hora.

## Verificação

> A preencher quando houver código. Comando por comando, e o que conta como saída saudável.

- Build: `<comando>` (termina com "...")
- Testes: `<comando>` (tudo verde; nunca pular nem apagar teste que falha)
- Lint, formatação e tipos: `<comando>` (zero avisos)

Rodar tudo antes de dar qualquer tarefa por concluída, e colar a saída. Se um teste falha, corrigir o código, não o teste.

## Git

- **`develop`** — branch de trabalho. **`main`** — produção. O setup deixou as duas, e você em `develop`. Quem prefere uma branch só apaga a outra (`git branch -d develop`) e ajusta esta linha.
- Commitar direto na branch de trabalho por padrão; branch + PR só para mudança grande ou a pedido.
- O fechamento de uma demanda vai em commit próprio, separado do commit de código.
