---
name: criar-spec
description: Entrevista o usuário até a demanda estar madura e escreve a spec no repositório. Invocar quando o usuário pede entrevista, spec ou amadurecimento de uma demanda ou intent, ou ao terminar a conversa do brainstorming ou do grill-with-docs; não invocar para pergunta pontual, nem no meio de uma implementação sem o usuário pedir a volta à entrevista. Caminho aicf da fase de entrevista.
---

# Criar spec por entrevista

Transforma uma ideia ainda vaga na spec que a implementação vai consumir.

Rodar **fora do plan mode**: o passo final grava a demanda.

**Alvo opcional `#<n>`, no modo issue.** `/aicf:criar-spec #12` **adota** a issue 12 em vez de
abrir uma nova: reescreve o corpo dela e ajusta o label — **olhando antes o que ela já tem**, para
trocar em vez de acrescentar quando já houver um `aicf:*`. É assim que uma issue de fora do
registro de demandas entra nele, e é o que evita duas issues para a mesma demanda quando alguém rodou por
conta própria o `/to-spec` do Matt Pocock, que cria issue nova em vez de editar a existente. No modo arquivo
não há alvo a adotar.

## Antes de perguntar

**Autonomia.** Liga-se no pedido ("autônomo até o deploy") ou pela linha
`**Autonomia:** até a produção`, no `CLAUDE.md` do projeto ou, se ele não tem a linha, no global do
harness. Ligada: ler [`autonomia.md`](../implementar-spec/autonomia.md) antes de seguir; a
entrevista passa a ser a última consulta ao usuário, e a spec criada já vale como aprovada.
Desligada: esta skill vale como está escrita.

Ler o que a demanda toca no repositório — o intent, se existe, e o código, os docs, os ADRs
(`docs/adr/`) e os commits recentes da área —, **se ainda não tiver lido nesta sessão**. O que se descobre lendo não é
pergunta: fato do repositório é trabalho do agente; decisão é do usuário. Ler também as outras specs
abertas, pela receita da mídia: se esta só fica correta depois de uma delas, a dependência vai para o
campo `depois de` da linha `Processo`.

**Invocado sem conversa anterior, conferir o caminho da entrevista.** Lido o que a demanda toca, se
o critério da regra da entrevista no `CLAUDE.md` apontar com clareza para `brainstorming` ou
`grill-with-docs`, e a coleção dele estiver na linha "Coleções de skills de workflow instaladas",
dizer qual e por quê numa frase e perguntar se troca. Caso que não é claro, ou sem a coleção:
seguir sem comentar — quem digitou o comando já escolheu o caminho aicf.

## Como entrevistar

pergunta com opções (`AskUserQuestion` no Claude Code) para o que é **escolha** (escopo,
prioridade, trade-off entre abordagens — o "Other" protege contra enquadramento errado); pergunta
aberta para o que é **descritivo** (o que incomoda hoje, como imagina usando). **Começar aberto** — menu ancora quem ainda não formou
opinião sobre o próprio problema.

Cobrir implementação técnica, UX, casos de borda e o que pode dar errado. **Não gastar rodada
com pergunta óbvia** — ir nas partes difíceis que o usuário talvez não tenha considerado.

Continuar até não sobrar decisão em aberto, e só então escrever.

**Com a autonomia ligada, duas coisas a mais antes de escrever:**

- **As exceções do projeto, uma vez só.** Se o `CLAUDE.md` do projeto não tem a seção
  `### Execução autônoma`, mostrar os seis casos em que o agente para, da lista do `autonomia.md`, e
  perguntar se algo muda neste projeto: o que ali se pode fazer sozinho, o que também volta para o
  usuário e como as mudanças aparecem no relatório. A resposta vira a seção, com a data, inclusive
  quando é "nada muda" — é ela que impede a pergunta de voltar. Texto longo vai para
  `docs/referencias/`, com um resumo na seção.
- **Tudo o que é decisão do usuário, agora.** Passar a demanda pela lista do que para e perguntar as
  autorizações que a implementação vai pedir: gasto, credencial, dado apagado, mensagem a quem usa o
  produto, texto jurídico. Gravá-las na spec, em `## Autorizações do usuário (AAAA-MM-DD)`.

**Entrevista que já aconteceu** — pelo `brainstorming` (Superpowers) ou pelo `grill-with-docs`
(Matt Pocock) — não se repete: partir do que a conversa decidiu, perguntar só o que falta
(tipicamente o ponto de teste) e gravar com `entrevista: brainstorming` ou
`entrevista: grill-with-docs` na linha `Processo`.

## A spec

- **Problema** — o que está errado hoje, do ponto de vista de quem usa
- **Solução** — o que passa a existir, na mesma linguagem
- **Arquivos e interfaces** envolvidos, nomeados
- **Testes** — só quando a demanda toca código: em que ponto a mudança é testada (o mais alto que
  a pega, de preferência um que já existe, idealmente um só) e qual teste parecido já existe no
  repositório. O ponto se confere com o usuário na entrevista
- **Histórias** e **Decisões de implementação** — só quando a entrevista foi pelo
  `grill-with-docs` (Matt), porque é o que o `to-tickets` usa para fatiar:
  - Histórias: lista numerada "Como <papel>, quero <x>, para <y>", extensa, cobrindo todo o
    comportamento, inclusive o que cada papel *não* pode e o efeito que *não* acontece
  - Decisões: o que a entrevista decidiu e o código não mostra (arquitetura, schema, contrato de
    API, interação entre módulos)
- **Fora de escopo** — o que foi levantado e decidido não fazer, com o motivo
- **Verificação** — um passo ponta a ponta que prova que funcionou

Usar o vocabulário do domínio do projeto (`GLOSSARY.md`, se existir). E **afirmação verificável
carrega o teste que a refuta** — número traz o comando que o remede, afirmação de estado traz a
condição que a encerra; a forma está no passo 3 do `/aicf:fechar-demanda`.

### Onde ela mora

A linha `**Mídia do registro:**` do `CLAUDE.md` diz qual arquivo de
[`midia/`](../midia/) seguir — `arquivo.md` ou `issues.md`; sem linha, arquivo. Se `docs/agents/issue-tracker.md` discordar da linha, avisar
uma vez e seguir a linha.

A demanda **muda de estado** para **spec**. Três casos, e só o terceiro cria
registro novo:

- **Já tem registro próprio** (arquivo em `intents/`, ou issue com label `aicf:*`) — é esse mesmo
  que vira a spec, nunca um segundo. No **modo arquivo**, `git mv` de `intents/` para `specs/` e o
  conteúdo reescrito: o nome fica, o histórico acompanha, nada sobra em `intents/`. O caminho muda,
  então **corrigir quem apontava para o arquivo**, pela receita da mídia. No **modo issue**, o corpo
  é reescrito e o label **troca** para `aicf:spec` — mesma issue, mesmo número, e o label anterior
  sai junto.
- **Era uma linha do `ROADMAP.md`** (só existe no modo arquivo) — vira arquivo em `specs/`, e **a
  linha sai**: quem tem arquivo não tem linha.
- **Nunca foi registrada** — a demanda nasce já no estado spec, numa escrita
  só: arquivo direto em `specs/`, ou `gh issue create --label aicf:spec`.

Sem mídia declarada e sem `docs/projeto/`, perguntar onde gravar em vez de inventar pasta.

## Ao terminar

1. Mostrar a spec e pedir revisão antes de considerar fechada. Com a autonomia ligada, não pedir:
   resumir a spec e, feitos os passos 2 e 3, fazer commit e push do que esta sessão gravou.
2. Registrar logo abaixo do título — no modo issue, na primeira linha do corpo — o que já é fato,
   mais a sugestão de caminho: um dos instalados (`aicf-direto`, `aicf-plan`, ou a skill de outra
   coleção), com o motivo numa frase:
   `Processo — entrevista: criar-spec · implementação: a definir · sugestão: aicf-direto (toca dois arquivos, sem decisão de abordagem)`.
   Se esta demanda não pode ser publicada antes de outra que está aberta, a linha termina com
   `· depois de: <a outra>`, na forma da receita da mídia; sem dependência, o campo não existe.
   O critério para sugerir está em
   [`../implementar-spec/caminhos.md`](../implementar-spec/caminhos.md): ler antes de gravar a
   sugestão. Quem decide é o `/aicf:implementar-spec`, inclusive quando a implementação emenda
   nesta sessão (passo 4). Com a sugestão `to-tickets` e sem a autonomia, dizer ao usuário que a
   implementação começa por `/aicf:implementar-spec <spec>`, que alinha o tracker, entrega o `/to-tickets` e, de
   volta dele ou numa sessão nova, ajuda a escolher entre `/implement` por ticket e
   `/implement-spec`. Com a autonomia ligada, a sugestão segue o critério por tamanho do mesmo
   `caminhos.md`.
3. Entrevista pelo `grill-with-docs`, ou, com a autonomia ligada, sugestão `to-tickets` depois de
   qualquer entrevista → rodar a operação "Alinhar o tracker do Matt" da receita da mídia ([`arquivo.md`](../midia/arquivo.md) ou [`issues.md`](../midia/issues.md)) antes de o
   usuário ir embora. Quem limpa a sessão e digita `/to-tickets` direto não passa pelo
   `/aicf:implementar-spec`, e sem a operação, no modo arquivo, os tickets nascem sem a linha que leva à spec, e o
   `/implement-spec` sem as regras que ele lê no tracker.
4. Entrevista curta e demanda pequena → seguir na mesma sessão, se o usuário quiser emendar a
   implementação. Entrevista longa → sugerir limpar a sessão (`/clear` no Claude Code) ou abrir
   outra: a spec deve bastar sozinha, e o resíduo da conversa ancora a implementação na memória em vez do texto.
   Com a autonomia ligada, a demanda pequena emenda sem perguntar, pelo `/aicf:implementar-spec`; as
   outras terminam com o comando da sessão seguinte: `/aicf:implementar-spec <spec>`, ou, com a
   sugestão `to-tickets`, a primeira abertura do [`matt.md`](../implementar-spec/matt.md).
5. **O pedido que abriu a sessão diz a quem avisar** (uma sessão central, por exemplo) → fazer commit e
   push do que esta sessão gravou, sem a autonomia só depois da revisão do usuário, e mandar **uma**
   mensagem com o caminho da spec, ou o número da issue (`SendMessage` no Claude Code). Se falhar, dizer
   e não insistir: a spec está no repositório. A sessão termina aí, sem emendar a implementação do passo
   4, porque quem foi avisado é que a abre.
