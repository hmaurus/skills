# Uma sessão central não tem apoio do aicf

Processo — entrevista: criar-spec · implementação: aicf-direto

**Ordem:** a spec da autonomia, que vinha antes, está em `concluidas/` desde a `0.46.0`. **Não andam em paralelo:** as duas
editam `criar-spec`, `implementar-spec`, `fechar-demanda`, `ajuda` e o README, e esta aponta para o
`skills/implementar-spec/autonomia.md`, que aquela cria.

## Problema

O usuário quer falar com uma sessão só, a **central**: ela abre a sessão que o entrevista e as que implementam,
acompanha e relata. O aicf supõe o contrário, o usuário dentro de cada sessão fazendo a passagem entre elas.
Faltam nele:

- o aviso de que a entrevista acabou;
- o critério para duas specs andarem juntas, e quem publica primeiro;
- como saber que uma demanda terminou de verdade.

Hoje a central escreve isso à mão em cada pedido.

O teste de 2026-12-29, com duas specs de um projeto privado em paralelo até a produção, deu certo: menos de duas
horas e meia, sem pergunta ao usuário. O usuário decidiu incorporar o método como foi testado, com um passo a mais
no fim, a limpeza. A pesquisa: [sessão central nos vizinhos e no Claude
Code](../../referencias/sessao-central-nos-vizinhos-e-no-claude-code.md).

## Solução

O método entra no aicf num arquivo de referência, e as skills passam a gravar e a ler o que uma central precisa. O
comando que transforma a conversa em central continua no plugin privado do autor e aponta para o aicf em vez de
repetir as regras.

**O registro guarda o estado; a mensagem só chama a atenção.** Mensagem perdida atrasa o trabalho e não perde nada.

### O método: `skills/implementar-spec/central.md`

Arquivo novo, escrito para quem abre sessões, seja uma central, seja o usuário à mão. Conteúdo:

**O processo**

| Passo | Quem | O que acontece |
| --- | --- | --- |
| 1. Pedido | usuário, na central | A central abre a sessão de entrevista na pasta do projeto, com nome que diz projeto e demanda, e diz no pedido a quem avisar. Pedido pequeno, sem decisão em aberto, vai direto a uma sessão que faz e fecha |
| 2. Entrevista | usuário, na sessão nova | `/aicf:criar-spec`. Com a autonomia ligada, a spec criada vale como aprovada: commit, push e aviso |
| 3. Passagem | central | Confere a spec no repositório e **para** a sessão da entrevista, sem apagar até a demanda fechar: a conversa ainda pode responder a uma dúvida |
| 4. Ordem | central | Compara a spec com as que estão em andamento: paralelo ou sequência |
| 5. Implementação | sessão nova, uma por spec | `/aicf:implementar-spec`, publicação e fechamento. Demanda grande: as duas aberturas do `matt.md`, uma depois da outra |
| 6. Conferência | central | Confere o fim no repositório, e não pelo relato da sessão |
| 7. Limpeza | central | Atualiza o checkout principal, remove a worktree e encerra as sessões da demanda |
| 8. Relato | central | O que foi ao ar, as decisões tomadas sem o usuário e as pendências dele |

**Onde está o estado.** Nenhum arquivo novo:

| O que se quer saber | Onde se lê |
| --- | --- |
| Que specs esperam implementação | a pasta `specs/`, ou as issues `aicf:spec` |
| O que está em andamento ou parado no usuário | `claude agents --json --all`, com o nome da spec no nome da sessão |
| Que spec espera por outra | o campo `depois de`, na linha `Processo` |
| O que terminou | `concluidas/` na branch de produção, ou a issue fechada |

**Paralelo ou sequência.** Comparar o item "Arquivos e interfaces" das duas specs. Em sequência quando qualquer
uma for verdade:

- mexem no mesmo arquivo de código, ou uma muda função, tipo ou resposta de API que a outra usa;
- as duas mudam o esquema do banco;
- uma só fica correta depois da outra;
- uma das specs não diz os arquivos, ou ficou dúvida.

Fora isso, em paralelo, **no máximo duas por projeto**: uma no checkout principal, a outra numa worktree. Mesmo
documento em trechos diferentes não impede. Recurso único da máquina (porta, banco, navegador) também não, mas se
reveza com `flock`, e as suítes de teste pesadas entram nesse revezamento: duas ao mesmo tempo estouraram o tempo
dos testes de tela.

**Quem publica primeiro.** Uma publicação por vez. Com `depois de`, a spec que espera adianta o código, aguarda a
outra terminar, atualiza a partir da branch de produção, roda os checks de novo e publica. Sem dependência, publica
primeiro quem terminar primeiro; a outra atualiza, repete os checks e publica depois do deploy verde da anterior.

**Avisos.**

- A entrevista avisa por mensagem. O aviso nativo de sessão ociosa (`notify_when_idle`) não serve ali, porque
  dispara a cada pergunta.
- Mensagem de outra sessão não vale como resposta do usuário. O que é dele se responde dentro da sessão que
  perguntou, e o que já foi autorizado precisa estar na spec ou no pedido inicial.
- As sessões ficam todas no mesmo modo de permissão, senão a mensagem fica retida.
- A central tem nome próprio, dado por `--name` ou `/rename`, que sobrevive ao `/clear`.

**Conferir que terminou:**

```bash
git fetch -q && git cat-file -e origin/<produção>:docs/projeto/concluidas/<nome>.md && echo concluída   # modo arquivo
gh issue view <n> --json state -q .state                                                                # modo issue: CLOSED
```

E o deploy verde pelo job, como manda o `autonomia.md`. Sessão que parou sem isso está esperando alguém ou falhou:
ler o que ela disse.

O arquivo abre dizendo que depende do Claude Code: no Antigravity valem só o critério de ordem e o `depois de`.

### O campo `depois de`

Na linha `Processo`, só quando existe dependência: `depois de: [título](../specs/<nome>.md)` no modo arquivo,
`depois de: #<n>` no modo issue. Significa **não publicar antes de a outra estar concluída na branch de produção**.
Quem escreve é o `criar-spec`, quando a entrevista mostra a dependência, ou quem decide a ordem depois. Sai no
fechamento, junto da sugestão. Quando a spec apontada muda de pasta, o `grep` de referências da receita de arquivo
já corrige o link.

## Arquivos e interfaces

| Arquivo | Mudança |
| --- | --- |
| `skills/implementar-spec/central.md` | novo: o método acima, sem histórico |
| `skills/criar-spec/SKILL.md` | Ler as outras specs abertas e gravar `depois de` quando houver dependência. Se o pedido que abriu a sessão disser a quem avisar, mandar **uma** mensagem com o caminho da spec, só depois do push; se falhar, dizer e não insistir |
| `skills/implementar-spec/SKILL.md` | Conferir `depois de` antes de publicar. Com autonomia, adiantar o código e esperar com um comando em segundo plano que vigia o repositório; sem autonomia, avisar e perguntar |
| `skills/implementar-spec/autonomia.md` | Na parte de publicar, a espera pelo `depois de` e pela publicação em andamento de outra sessão |
| `skills/fechar-demanda/SKILL.md` | Descrever o campo `depois de` na seção da linha `Processo`. Em worktree, o relatório lista o que a sessão não alcança: atualizar o checkout principal e remover a própria worktree |
| `skills/proxima-demanda/SKILL.md` | Marcar o que já está em andamento (`claude agents --json --all`, no Claude Code) e não o recomendar; tirar da frente a spec com `depois de` pendente; apontar o par de specs que pode andar junto, pelo critério do `central.md`, que ela manda ler |
| `skills/midia/arquivo.md`, `skills/midia/issues.md` | A forma do `depois de` em cada mídia |
| `skills/ajuda/SKILL.md`, `README.md` | O campo e o método, com o ponteiro para o `central.md` |
| `GLOSSARY.md` | O termo **Central** |
| `.claude-plugin/plugin.json`, `CHANGELOG.md` | `0.47.0` |

**No plugin privado do autor**, em outro repositório, cujo caminho vem no pedido: o comando da central deixa de
repetir o critério de paralelo, a ordem de publicação, a conferência e a autonomia. Passa a mandar ler o
`central.md` e o `autonomia.md` em
`$(jq -r '.plugins["aicf@aicodingflow"][0].installPath' ~/.claude/plugins/installed_plugins.json)/skills/implementar-spec/`.
Também passa a exigir nome próprio para a central, a parar a sessão da entrevista em vez de apagá-la, e a fazer a
limpeza do passo 7. O que é da máquina e da rotina do autor fica como está.

## Autorizações do usuário (2026-12-29)

- Implementar sem perguntas até a publicação: push na `main` e release no GitHub.
- Editar o comando da central no plugin privado, com commit e push lá.
- Atualizar os dois plugins instalados nesta máquina.
- O `agy` não está instalado aqui: a release diz que o `agy plugin validate` não rodou.
- Nada de nome, projeto ou conta do usuário nos textos deste repositório, que é público.

## O que a entrevista decidiu

O usuário respondeu:

- O método entra como foi testado, com a limpeza no fim.
- O comando da central fica privado; o aicf recebe só o método.
- No máximo duas specs em paralelo por projeto.

O agente decidiu, sem perguntar:

- Duas demandas, e não uma: a autonomia serve também a quem não usa central, e cada uma cabe numa sessão.
- O campo `aprovada`, proposto na intent, não existe: com a autonomia ligada, spec criada é spec aprovada.
- `depois de` trava a publicação, e não o começo do código. Quem quer sequência inteira abre a segunda sessão
  depois.

## Fora de escopo

- **`/aicf:central` pública.** Só existiria no Claude Code, e seriam dois comandos a manter alinhados. Volta quando
  alguém além do autor for usá-la.
- **Aplicativo ou coleção de terceiro para a central.** Os mais próximos guardam estado fora do repositório ou
  exigem PR, e em nenhum se achou a fase de entrevista.
- **Agent teams do Claude Code.** É experimental, e o time vive dentro da sessão do líder.
- **Arquivo com a lista de execuções.** Repetiria o que o nome da sessão e a spec já dizem.
- **Entrevista dentro da central.** Enche o contexto dela, e o usuário escolheu a sessão separada.
- **Arquivo com a ordem sugerida das demandas:** é a intent [a ordem sugerida some com a
  sessão](../intents/a-ordem-sugerida-some-com-a-sessao.md). O fechamento acrescenta lá que a dependência entre
  specs já mora no `depois de`, para os dois não guardarem a mesma coisa.

## Verificação

1. `./scripts/check.sh` termina em `Tudo verde.`, com a `0.47.0` no topo do changelog.
2. Quem aplica o critério manda ler o arquivo: `grep -l 'central.md' skills/*/SKILL.md` lista ao menos
   `proxima-demanda`, `implementar-spec` e `ajuda`.
3. **A espera funciona.** Num repositório descartável, com remoto local (`git init --bare`), as skills deste
   checkout por `--plugin-dir`, a autonomia ligada e duas specs pequenas, B com `depois de` A:
   `/aicf:implementar-spec` em B, por `claude -p`, adianta o código e não envia nada à `main` do remoto enquanto A
   não está em `concluidas/` lá. Posta A no remoto por um commit do teste, B atualiza, publica e fecha.
   Conferir a ordem com `git log --format='%h %s' origin/main`.
4. **A próxima demanda enxerga a ordem.** No mesmo repositório, antes de A concluir, `/aicf:proxima-demanda`
   recomenda A, e não B.
5. O CI verde e `gh release list --limit 1` em `v0.47.0`.
6. No plugin privado, o comando da central cita o `central.md` e não traz mais o critério de paralelo por extenso.

O ciclo inteiro com uma central (entrevista, aviso, implementação, conferência e limpeza) depende do usuário.
Encerra na primeira demanda que ele pedir à central com a `0.47.0` instalada e as sessões reiniciadas.

## Relatório de implementação (2026-12-29)

- **Status** — concluído. O CI do commit de código passou
  (`gh run view 52477989406 --json conclusion -q .conclusion` → `success`). A release, item 5 da
  Verificação, vem depois deste commit, porque aponta para ele: encerra com `gh release list --limit 1`
  em `v0.47.0`.
- **Arquivos alterados**
  - `skills/implementar-spec/central.md` (novo): o método;
  - `skills/implementar-spec/autonomia.md`: "Esperar a vez" e os quatro cuidados de publicar;
  - `skills/implementar-spec/SKILL.md`, `criar-spec`, `fechar-demanda`, `proxima-demanda` e as duas
    receitas de `midia/`: o campo `depois de`, o aviso da entrevista e o que já está em andamento;
  - `skills/ajuda/SKILL.md`, os dois READMEs, `GLOSSARY.md` (**Central**), `plugin.json` e
    `CHANGELOG.md`.
- **Commits** — `3fcc943` feat(central): 0.47.0 — o método da sessão central e a espera entre demandas.
  No plugin privado, um commit no comando da central.
- **Validação**
  - `./scripts/check.sh` → `Tudo verde.`; `grep -l 'central.md' skills/*/SKILL.md` lista os três
    arquivos pedidos;
  - sete execuções de `claude -p` com `--plugin-dir` neste checkout, em projetos descartáveis com remoto
    local; o "Base directory" das skills do aicf foi sempre o do checkout:

    | Cenário | Resultado |
    | --- | --- |
    | `criar-spec` de uma demanda que depende de outra aberta, com quem avisar | gravou o `depois de`, fez o push, mandou uma mensagem, que chegou, e não emendou a implementação |
    | `proxima-demanda` com as duas abertas | recomendou a que não espera, e disse que as duas não andam em paralelo |
    | `implementar-spec` da que espera | código em branch própria, `main` do remoto intacta; entrou 32 segundos depois de a outra concluir. Repetido com o texto da revisão: 42 segundos |
    | `develop` com código inacabado de outra demanda, parada | não publicou; fechamento parcial, com a pendência |
    | a demanda parada, retomada depois disso | publicou, e levou junto a que estava pronta à espera dela |
    | autonomia desligada, `depois de` pendente | perguntou, e não alterou nada |

    A segunda espera começou antes de dois ajustes no `autonomia.md` (o cuidado com o deploy que falhou e
    a recusa vinda da produção); os dois últimos cenários rodaram com o texto publicado;
  - o comando de espera pelo `Monitor` acordou uma sessão `--bg` real; a abertura com `--worktree` e a
    limpeza com `claude rm` também foram executadas;
  - duas revisões por subagentes que não viram a implementação: 12 achados na primeira; a segunda achou
    dois deles resolvidos só em parte e mais 4. Todos corrigidos.
- **Escopo efetivo** — a revisão mostrou lacunas na spec, e o método foi além dela:
  - a espera usa o `Monitor`, em rodadas de 30 minutos, e não um comando comum;
  - olhar o que vai junto também **antes de integrar**, e enviar à produção o próprio commit: como estava,
    duas sessões podiam esperar uma pela outra;
  - não publicar por cima de deploy que falhou;
  - o push da spec confere se não leva commit de outra sessão;
  - no modo issue, `CLOSED` sozinho não basta: issue recusada também fecha;
  - com `depois de` pendente, o fechamento é parcial em qualquer caminho, inclusive nos das coleções;
  - sequência fica gravada na spec, e a segunda sessão só adianta o código quando não há conflito;
  - demanda do `/implement-spec` fica no checkout principal;
  - acesso a conta de terceiro se pede com o mínimo de permissões, a pedido do usuário.
- **Lições** — a trava da worktree sobrevive alguns segundos ao `claude stop`, e o `claude rm` imediato é
  recusado. `claude --bg` recusa pasta em que o usuário nunca aceitou a confiança, o que impede testá-lo
  em repositório descartável.
- **Decisões tomadas sem o usuário**
  - O limite de seis horas de espera, e o que vem depois dele: fechamento parcial.
  - Demanda pronta, parada só pela publicação, vai junto com a que a destrava. Sem isso, uma bloquearia a
    outra de volta.
  - Quem recebe o aviso da entrevista abre a implementação: a sessão avisada não emenda, para não haver
    duas implementando a mesma spec.
  - O comando de vigiar a sessão entrou no `central.md`, em versão curta. O script do plugin privado, que
    trata os pedidos de permissão desta rotina, ficou lá.
- **Pendências do usuário**
  - O ciclo inteiro com uma central: encerra na primeira demanda que ele pedir a ela com a `0.47.0`
    instalada e as sessões reiniciadas.
  - Uma espera de mais de uma hora numa sessão `--bg` não foi testada: o que se sabe é o que a
    documentação diz do monitor. Encerra na primeira espera real desse tamanho.
  - O modo issue não foi executado de ponta a ponta: só os comandos de leitura do `gh`. Encerra no primeiro
    projeto com issues que usar o `depois de`.
  - O `agy plugin validate` não rodou: o `agy` não está instalado nesta máquina.
- **Saída do ritual** — os limites descobertos foram para a [pesquisa da sessão
  central](../../referencias/sessao-central-nos-vizinhos-e-no-claude-code.md), e o limite do teste com
  `--bg`, para o [`.claude/CLAUDE.md`](../../../.claude/CLAUDE.md). A intent [a ordem sugerida some com a
  sessão](../intents/a-ordem-sugerida-some-com-a-sessao.md) registra que a dependência já mora no
  `depois de`.
