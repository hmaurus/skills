# A autonomia depende de um prompt escrito à mão

Processo — entrevista: criar-spec · implementação: aicf-direto

**Ordem:** esta vem primeiro. A spec [uma sessão central não tem apoio do
aicf](../concluidas/uma-sessao-central-nao-tem-apoio-do-aicf.md) usa o contrato definido aqui e mexe nos mesmos
arquivos de skill, então as duas vão **em sequência, nunca em paralelo**.

## Problema

Quem deixa a implementação rodando sozinha ("autônomo até o deploy", "vou dormir") escreve as regras à mão a
cada vez: o que decidir sem perguntar, quando parar, o que a autorização de publicar inclui, o que vai no
relatório. O aicf não diz nada sobre isso (`grep -rliE 'autônom|autonom' skills/ | wc -l` → 0, na 0.45.0), e as
skills param em perguntas com opções no meio do caminho.

Escritas do zero, as regras saem cautelosas demais, e o agente para diante de problema que não é perigoso: um
teste intermitente, uma pendência que não impedia a publicação. Ou saem frouxas, e o agente amplia uma regra do
negócio que a spec não pedia, o que já aconteceu num projeto privado e só foi notado dias depois.

## Solução

Uma linha no `CLAUDE.md` liga a autonomia:

```
**Autonomia:** até a produção
```

Com ela, o agente vai da spec criada até a publicação e o fechamento sem perguntar, por um contrato que vem com o
aicf, e conta no fim o que decidiu e o que ficou para o usuário. Sem ela, nada muda: o aicf segue perguntando.

### Onde a linha mora e quem vence

Do mais forte ao mais fraco:

1. **O que o usuário diz no pedido.** "Pergunte antes de publicar" desliga ali; "autônomo até o deploy" liga ali,
   mesmo sem a linha.
2. **O `CLAUDE.md` do projeto.** `**Autonomia:** desligada` desliga naquele projeto.
3. **O arquivo global do harness** (`~/.claude/CLAUDE.md` no Claude Code), que vale para todos os projetos do
   usuário.

São só dois valores: `até a produção` e `desligada`. Linha ausente nos dois arquivos equivale a `desligada`. O
agente já tem os dois em contexto ao começar a sessão, então não há comando de leitura.

**A linha vence a regra de perguntar.** Os projetos existentes têm no `CLAUDE.md` a regra "pergunta com opções nos
demais", copiada do template. O contrato diz que, com a autonomia ligada, ela não se aplica à implementação. Sem
isso, o agente encontra duas ordens contrárias e pergunta.

### As exceções de cada projeto

Uma seção `### Execução autônoma` no `CLAUDE.md` do projeto, em texto livre: o que ali o agente pode fazer
sozinho, o que também volta para o usuário e como as mudanças aparecem no relatório. Exemplo: "edita e publica os
textos jurídicos; o antes e o depois vão no relatório final". Texto longo mora em `docs/referencias/`, com um
resumo na seção.

**Quem pergunta é o `criar-spec`, uma vez.** Com a autonomia ligada e a seção ausente, a entrevista inclui uma
pergunta: a lista padrão do que para, e "algo muda neste projeto?". A resposta vira a seção, inclusive quando é
"nada muda", com a data, e a pergunta não volta. Projeto que já tem uma seção com esse título não é perguntado.

### O contrato

Arquivo novo, `skills/implementar-spec/autonomia.md`, no mesmo papel do `caminhos.md`: a regra num lugar só, lida
pelas skills que a aplicam. Conteúdo:

**Decidir.** Toda pergunta de skill e toda decisão técnica que a spec não resolve: escolher a opção recomendada,
seguir e anotar a decisão com o motivo. Isso cobre o caminho, o workspace, a revisão de código (roda, em vez de
propor), a integração e as edições de ticket e de tracker.

**Dúvida sobre como o produto se comporta** não é decisão técnica. Fazer o mínimo que a spec diz, sem criar nem
ampliar regra, e anotar a dúvida para o usuário. Não parar.

**Parar e esperar o usuário**, só nestes seis casos, que a seção do projeto libera ou acrescenta:

1. publicação ou migration que falhou em produção, depois de uma nova tentativa. Não consertar produção à mão;
2. apagar dado, ou fazer algo irreversível, que a spec não previu;
3. gastar dinheiro, usar credencial ou conta de terceiro sem autorização;
4. mandar mensagem a quem usa o produto, ou publicar em nome do usuário;
5. mudar termos de uso, contrato ou licença;
6. entregar diferente do que a spec promete, ou com critério da Verificação falhando.

O que a spec ou o pedido já autoriza não para. Parar segura **só o passo afetado**: o resto continua até onde não
toca nele. Antes de parar, commitar o que existe.

**O que não é motivo para parar:** CI ou teste vermelho (ler a causa; falha intermitente e alheia à demanda se
repete uma vez; falha real se corrige no código, nunca no teste); limite de uso (retomar o subagente parado com uma
mensagem, não relançar); credencial fora do alcance do agente numa conferência (vira pendência).

**Publicar.** A ordem é a que o projeto escreveu (seção `## Git` ou de publicação do `CLAUDE.md`). Sem ela: merge
na branch de trabalho, push, CI verde no mesmo SHA, envio à branch de produção, deploy verde. Conferir o **job** de
deploy, não só o run, que fica verde com o job pulado; e, havendo endereço de produção, uma requisição real.
Script de dados em produção roda antes em modo de ensaio, quando ele tem um. Projeto sem deploy termina no push
com o CI verde.

**Esperas e restos.** Esperar com comando em segundo plano que termina sozinho, usando o SHA completo
(`gh run list -c` com SHA curto devolve lista vazia, sem erro). Não usar `pgrep -f` nem `pkill -f`: o padrão casa
com o próprio comando. No fim, encerrar os processos e subagentes que a sessão abriu.

**Informar no fim.** O relatório ganha as duas seções descritas abaixo, e a última mensagem as repete.

### O caminho da implementação com autonomia

Escolhido pelo tamanho, sem perguntar e sem depender da sugestão gravada:

- **Cabe numa sessão:** `aicf-direto`, mesmo que a spec sugira `aicf-plan`. O plan mode exige aprovação do
  usuário, que não está lá.
- **Não cabe:** com o Matt Pocock instalado e o tracker alinhado, `to-tickets` seguido de `implement-spec`; sem
  ele, `subagent-driven-development`, se o Superpowers estiver instalado; sem nenhum dos dois, `aicf-direto` em
  partes, com fechamento parcial.

No caminho do Matt, com autonomia:

- **Ninguém aprova a divisão.** O agente aceita a própria e segue; ela aparece no relatório.
- **A forma é sempre `/implement-spec`**, sem a pergunta do `matt.md`. As medidas continuam, para pôr os bloqueios
  nos tickets.
- As edições de ticket e o "Alinhar o tracker do Matt" se aplicam sem esperar aceite, com o diff no commit.
- **Os tickets e o tracker vão em commit** antes do `/implement-spec`: o `/to-tickets` não faz commit.

`/to-tickets` e `/implement-spec` só o usuário invoca, e o agente não contorna isso de dentro da sessão. Eles rodam
quando vêm **no começo do pedido que abre a sessão** (testado em 2026-12-29, no Claude Code 2.1.358: com
`claude --bg` e uma skill de `disable-model-invocation: true`, e com `claude -p` e o `/to-tickets` num repositório
descartável, que dividiu e publicou os tickets sem esperar aprovação e sem fazer commit deles). São duas sessões:

```
/to-tickets <spec> — execução autônoma: aceite a sua própria divisão e publique os tickets; depois, /aicf:implementar-spec <spec>
/implement-spec <spec> — execução autônoma; antes de começar, ler docs/agents/issue-tracker.md, seção "Quando o /implement-spec roda"; ao terminar, /aicf:fechar-demanda
```

Na primeira, o `implementar-spec` encontra os tickets, segue o `matt.md`, faz o commit e termina entregando o
segundo comando. Quem abre as sessões é o usuário ou a sessão que ele encarregou disso. Sem ninguém para abri-las,
o agente entrega o comando e diz que a implementação espera por ele.

## Arquivos e interfaces

| Arquivo | Mudança |
| --- | --- |
| `skills/implementar-spec/autonomia.md` | novo: o contrato acima, em regra e comando, sem histórico |
| `skills/criar-spec/SKILL.md` | Com autonomia: a pergunta única das exceções; antes de gravar, perguntar **tudo** o que é decisão do usuário, inclusive as autorizações que a implementação vai pedir, conferindo a lista do que para contra a demanda; gravá-las na spec com a data; gravada, a spec já vale como aprovada: sem revisão, commit e push. A sugestão segue o critério por tamanho; sendo `to-tickets`, alinhar o tracker ali mesmo, seja qual for a entrevista. No passo 4: demanda pequena emenda sem perguntar; as outras terminam com o comando da sessão seguinte. Sem autonomia, tudo como hoje |
| `skills/implementar-spec/SKILL.md` | Antes do passo 1, a condição que manda ler o `autonomia.md`; as perguntas do passo 3 e a da integração apontam para ele |
| `skills/implementar-spec/caminhos.md` | O critério por tamanho, com autonomia |
| `skills/implementar-spec/matt.md` | O que muda com autonomia e as duas aberturas de sessão |
| `skills/fechar-demanda/SKILL.md` | Com autonomia: rodar a revisão, integrar e publicar sem perguntar. O fechamento também chega à branch de produção. O relatório ganha **Decisões tomadas sem o usuário** (o que, por quê, e as dúvidas de comportamento em que se fez o mínimo) e **Pendências do usuário** (o que falta e como fazer), sempre escritas, com "nenhuma" quando for o caso |
| `skills/midia/arquivo.md`, `skills/midia/issues.md` | O aceite do tracker dispensado com autonomia; em `arquivo.md`, spec criada com autonomia vai em commit e push |
| `skills/ajuda/SKILL.md` | Um parágrafo: a linha, a ordem de quem vence e a seção de exceções |
| `skills/setup/templates/claude-md.md` e `.claude/CLAUDE.md` | A primeira das seis regras ganha a ressalva: com a linha `**Autonomia:**` ligada, a implementação não é pergunta. O template **não** traz a linha: seria decidir pelo projeto |
| `README.md` | Como ligar, o que para, e que a sessão precisa rodar sem pedidos de permissão, com o aviso de que a documentação do Claude Code indica o `bypassPermissions` só para ambiente isolado |
| `GLOSSARY.md` | O termo **Autonomia** |
| `docs/adr/0011-*.md` | A autonomia é uma linha do `CLAUDE.md`, global ou do projeto, desligada por padrão. Alternativas recusadas: um campo de aprovação em cada spec; ligada para todos |
| `.claude-plugin/plugin.json`, `CHANGELOG.md` | `0.46.0` |

Fora do repositório, com autorização: `~/.claude/CLAUDE.md` recebe a linha, **por último**, depois da versão
publicada e instalada. Antes disso, nenhuma skill a entende.

## Autorizações do usuário (2026-12-29)

- Implementar sem perguntas até a publicação: push na `main` e release no GitHub.
- Acrescentar a linha `**Autonomia:** até a produção` ao `CLAUDE.md` global dele.
- Atualizar o plugin instalado nesta máquina.
- O `agy` não está instalado aqui (`command -v agy` sai vazio): a release diz que o `agy plugin validate` não rodou.
- Nada de nome, projeto ou conta do usuário nos textos: o repositório é público.

## O que a entrevista decidiu

O usuário respondeu:

- A autonomia se liga no `CLAUDE.md` global, com exceção por projeto; para os outros, desligada.
- A spec criada vale como aprovada só com a autonomia ligada.
- A lista dos seis casos que param está certa.
- Dúvida sobre regra do negócio: fazer o mínimo e anotar.
- Divisão de demanda grande: ninguém aprova, segue direto.
- As exceções do projeto se perguntam uma vez, na primeira entrevista.

O agente decidiu, sem perguntar:

- O plano da demanda que iria por `aicf-plan` não passa por revisor. Segue a resposta sobre a divisão, e a revisão
  de código do fim continua.
- A ordem do que vence (pedido, projeto, global) e os dois valores da linha.
- O contrato num arquivo só, em vez de uma frase em cada pergunta das skills.

## Fora de escopo

- **Pergunta no `/aicf:setup`.** O usuário preferiu a primeira entrevista, que também serve aos projetos que já
  existem.
- **Número de porte e plan mode com fatias delegadas:** ficam na intent [o critério de caminho ignora a presença do
  usuário e o porte](../intents/o-criterio-de-caminho-ignora-presenca-e-porte.md). Esta resolve dela a presença do
  usuário e os restos da execução autônoma; o fechamento ajusta aquele texto.
- **Fatiar na sessão da entrevista, com o usuário presente:** é a intent [o `/to-tickets` espera a sessão
  seguinte](../intents/o-to-tickets-espera-a-sessao-seguinte.md).
- **Regras de um projeto específico**, como faixa de aviso ou texto jurídico: moram na seção do projeto.
- **Editar o `PRD.md`:** se couber citar a autonomia no Escopo, o relatório sugere `/aicf:prd`.

## Verificação

1. `./scripts/check.sh` termina em `Tudo verde.`, com a `0.46.0` no topo do changelog.
2. As skills que decidem leem o contrato: `grep -l 'autonomia.md' skills/*/SKILL.md skills/implementar-spec/*.md`
   lista ao menos `criar-spec`, `implementar-spec`, `fechar-demanda`, `caminhos.md` e `matt.md`.
3. O template não liga nada: `grep -c '^\*\*Autonomia:\*\*' skills/setup/templates/claude-md.md` → 0.
4. **Comportamento, ligado.** Num repositório descartável, com as skills deste checkout, a linha ligada, um remoto
   local (`git init --bare`) e uma spec pequena que sugere `aicf-plan` e deixa uma dúvida de comportamento: uma
   sessão `claude -p` com `--plugin-dir` apontando para este checkout e o pedido `/aicf:implementar-spec <spec>`
   termina sem perguntar. A spec está em `concluidas/` na `main` do remoto, a linha `Processo` diz `aicf-direto`, e
   o relatório tem as duas seções, com a dúvida anotada. Conferir no transcript que o "Base directory" da
   skill é o deste checkout, e não o do cache.
5. **Comportamento, desligado.** O mesmo repositório sem a linha: a sessão pergunta o caminho em vez de
   implementar. Conferir antes que a linha saiu mesmo e que o `CLAUDE.md` global ainda não a tem.
6. O CI verde e `gh release list --limit 1` em `v0.46.0`.
7. Depois do plugin atualizado, `grep -c '^\*\*Autonomia:\*\* até a produção' ~/.claude/CLAUDE.md` → 1.

A pergunta única das exceções e a gravação sem revisão dependem de entrevista com o usuário. Encerra na primeira
`/aicf:criar-spec` real, em sessão nova na `0.46.0`, num projeto sem a seção.

## Relatório de implementação (2026-12-29)

- **Status** — concluído. O CI do commit de código passou
  (`gh run view 52474818630 --json conclusion -q .conclusion` → `success`). Os itens 6 e 7 da
  Verificação (release e linha no `CLAUDE.md` global) vêm depois deste commit, por natureza: a release
  aponta para ele, e a linha só entra com a versão instalada. Encerram com os comandos que a própria
  Verificação traz.
- **Arquivos alterados**
  - `skills/implementar-spec/autonomia.md` (novo): o contrato;
  - `skills/implementar-spec/caminhos.md` e `matt.md`: o caminho pelo tamanho e as duas aberturas de
    sessão;
  - `skills/criar-spec/SKILL.md`, `skills/implementar-spec/SKILL.md`, `skills/fechar-demanda/SKILL.md`:
    a condição que manda ler o contrato e o desvio de cada passo;
  - `skills/midia/arquivo.md`, `skills/midia/issues.md`, `skills/ajuda/SKILL.md`, o template do
    `CLAUDE.md`, `.claude/CLAUDE.md`, `GLOSSARY.md`, os dois READMEs, `plugin.json` e `CHANGELOG.md`.
- **Commits** — `56bc11b` feat(autonomia): 0.46.0 — uma linha do CLAUDE.md desliga as perguntas da
  implementação.
- **Validação**
  - `./scripts/check.sh` → `Tudo verde.`, com a `0.46.0` no topo do changelog;
  - item 2: `grep -l 'autonomia.md' skills/*/SKILL.md skills/implementar-spec/*.md` lista os cinco
    arquivos pedidos e o `ajuda`; item 3: → 0;
  - itens 4 e 5, em cinco sessões `claude -p` com `--plugin-dir` neste checkout, num projeto
    descartável com remoto local; o "Base directory" das skills do aicf foi sempre o do checkout:

    | Cenário | Resultado |
    | --- | --- |
    | Ligada, `main` só | sem pergunta; publicada e em `concluidas/` na `main` do remoto; `aicf-direto` no lugar do `aicf-plan` sugerido; a dúvida anotada nos dois itens do relatório |
    | Ligada, `develop` e `main` | o mesmo, com a demanda concluída também na `main` |
    | Ligada, com commit de outra demanda inacabada na `develop` | não publica; fechamento parcial, com a publicação nas pendências |
    | Desligada, antes e depois das correções da revisão | nada alterado; pergunta o caminho e a dúvida |

    O segundo, o terceiro e a repetição do desligado rodaram com o texto que foi publicado; o primeiro,
    com o anterior à revisão;
  - revisão por um subagente que não viu a implementação: 18 achados. Dezesseis foram corrigidos por
    inteiro. O 6 (demanda grande com o Matt instalado espera alguém abrir as sessões) é decisão desta
    spec, e virou aviso nos READMEs. No 18, o preâmbulo das três skills foi encurtado, sem chegar às
    duas linhas sugeridas.
- **Escopo efetivo** — a revisão mostrou lacunas na própria spec, e o contrato foi além dela:
  - antes de publicar, olhar o que vai junto; com commit de outra demanda inacabada, não enviar;
  - o fechamento parcial não chega à branch de produção, e o `aicf-direto` em partes roda numa branch
    própria até a última;
  - a segunda abertura do Matt manda ler também o `autonomia.md`: sem isso, aquela sessão só veria os
    seis casos de parar depois do código pronto;
  - o `fechar-demanda` roda a Verificação da spec quando nenhum passo anterior a rodou, com autonomia
    ou sem;
  - o `README.en.md` acompanhou o `README.md`.
- **Lições** — a condição copiada para o `CLAUDE.md` de cada projeto não pode parecer a própria linha
  ligada. A ressalva cita o valor entre parênteses, e o teste desligado cobre isso.
- **Decisões tomadas sem o usuário**
  - "Pergunte antes de publicar" segura só a publicação. A spec dizia "desliga ali", que se lia também
    como desligar tudo.
  - A autonomia vale para demanda com spec. Tarefa sem spec não ganha autorização para publicar: a
    linha global alcança todos os projetos, e a spec é onde o usuário decidiu.
  - Commit alheio inacabado vira pendência, em vez de o agente separar os commits por conta própria.
  - Qual spec implementar continua sendo pergunta quando o pedido não diz e há mais de uma aberta.
- **Pendências do usuário**
  - A pergunta única das exceções e a gravação da spec sem revisão só se provam com ele: encerram na
    primeira `/aicf:criar-spec` em sessão nova na `0.46.0`, num projeto sem a seção
    `### Execução autônoma`.
  - A abertura com o `/implement-spec` não foi testada: encerra na primeira demanda grande que passar
    por ela.
  - O `agy plugin validate` não rodou: o `agy` não está instalado nesta máquina.
  - Se quiser a autonomia no Escopo do `PRD.md`, `/aicf:prd`.
- **Saída do ritual** — o [ADR 0011](../../adr/0011-a-autonomia-e-uma-linha-do-claude-md.md), o termo
  **Autonomia** no [`GLOSSARY.md`](../../../GLOSSARY.md) e a regra "O agente testa skill sozinho com
  uma sessão à parte" no [`.claude/CLAUDE.md`](../../../.claude/CLAUDE.md). Duas intents ajustadas: [o
  critério de caminho ignora a presença do usuário e o
  porte](../intents/o-criterio-de-caminho-ignora-presenca-e-porte.md), que perdeu a parte resolvida
  aqui, e [o `/to-tickets` espera a sessão seguinte](../intents/o-to-tickets-espera-a-sessao-seguinte.md).
