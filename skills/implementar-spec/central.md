# Conduzir demandas a partir de uma sessão central

Lido por quem abre sessões para outras demandas andarem: uma **central**, a conversa única em que o
usuário pede tudo, ou o próprio usuário, à mão. O `/aicf:proxima-demanda` lê daqui o critério de
ordem.

Depende do Claude Code, que abre, lista e encerra sessões pela linha de comando. No Antigravity valem
só a seção "Paralelo ou sequência" e o campo `depois de`.

**O registro guarda o estado; a mensagem só chama a atenção.** Mensagem perdida atrasa o trabalho e
não perde nada: a resposta está sempre no repositório.

## O processo

| Passo | Quem | O que acontece |
| --- | --- | --- |
| 1. Pedido | usuário, na central | A central abre a sessão de entrevista na pasta do projeto e diz no pedido a quem avisar. Pedido pequeno, sem decisão em aberto, vai direto a uma sessão que faz e fecha |
| 2. Entrevista | usuário, na sessão nova | `/aicf:criar-spec`. Com a autonomia ligada, a spec criada vale como aprovada: commit, push e aviso |
| 3. Passagem | central | Confere a spec no repositório e **para** a sessão da entrevista (`claude stop <id>`), sem apagar até a demanda fechar: a conversa ainda pode responder a uma dúvida |
| 4. Ordem | central | Compara a spec com as que estão em andamento: paralelo ou sequência. Em sequência, grava o `depois de` na segunda, com commit e push |
| 5. Implementação | sessão nova, uma por spec | `/aicf:implementar-spec`, publicação e fechamento. Demanda grande: as duas aberturas do [`matt.md`](matt.md), uma depois da outra |
| 6. Conferência | central | Confere o fim no repositório, e não pelo relato da sessão |
| 7. Limpeza | central | Atualiza o checkout principal, remove a worktree e encerra as sessões da demanda |
| 8. Relato | central | O que foi ao ar, as decisões tomadas sem o usuário e as pendências dele |

## Onde está o estado

Nenhum arquivo novo:

| O que se quer saber | Onde se lê |
| --- | --- |
| Que specs esperam implementação | a pasta `specs/`, ou as issues `aicf:spec` |
| O que está em andamento ou parado no usuário | `claude agents --json --all`: `working` trabalha, `blocked` espera alguém |
| Que spec espera por outra | o campo `depois de`, na linha `Processo` |
| O que terminou | `concluidas/` na branch de produção, ou a issue fechada |

## Escrever o pedido

A sessão nova não viu a conversa. O pedido leva:

- **o comando no começo** (`/aicf:criar-spec …`, `/aicf:implementar-spec <spec>`): skill que só o
  usuário invoca roda apenas ali;
- o resultado esperado e quando está pronto;
- o que o usuário decidiu e autorizou, com a data. **Autorização que ele não deu não entra**: na
  entrevista, a sessão pergunta a ele;
- os limites: gasto, publicação, o que não tocar;
- os arquivos a ler;
- na entrevista, a quem avisar: o nome da central;
- as outras sessões na mesma pasta, e a ordem de commitar por nome de arquivo; havendo outra demanda em
  paralelo no projeto, qual é a spec dela e quem publica primeiro;
- **acesso a conta de terceiro com o mínimo de permissões.** Quando a demanda pede uma autorização
  dessas, o pedido diz quais permissões bastam e manda conferir a lista antes de aceitar: o comando de
  login de um serviço costuma pedir todas as que ele conhece.

## Abrir a sessão

O nome diz o projeto e a demanda, com o nome do arquivo da spec ou o número da issue: é ele que liga a
sessão à spec na lista.

```bash
# no checkout principal: sem o --settings, a sessão se muda para uma worktree ao editar
claude --bg --name "<projeto>: <spec>" --permission-mode <modo> --settings '{"worktree":{"bgIsolation":"none"}}' -- "$(cat <pedido>)"
# numa worktree própria
claude --bg --name "<projeto>: <spec>" --permission-mode <modo> --worktree <spec> -- "$(cat <pedido>)"
```

- **`<modo>` é o da central:** a sessão nova não o herda, e mensagem entre sessões de modos diferentes
  pode ficar retida até alguém aprovar.
- **Com outra sessão trabalhando no checkout principal, a entrevista também vai numa worktree:** o push
  da spec levaria os commits inacabados da outra.
- **A worktree nasce da branch padrão do remoto**, em geral a `main`. Se o projeto trabalha noutra, a
  spec pode não estar lá: o pedido manda começar por `git fetch && git merge origin/<trabalho>`.
- **Conferir a largada** com `claude logs <id>`: em até um minuto a sessão já leu ou executou algo.
  Pasta que nunca foi aberta no Claude Code é recusada (`Workspace not trusted`), e quem aceita a
  confiança é o usuário, abrindo `claude` nela uma vez.

## Paralelo ou sequência

Comparar o item "Arquivos e interfaces" das duas specs. Em sequência quando qualquer uma for verdade:

- mexem no mesmo arquivo de código, ou uma muda função, tipo ou resposta de API que a outra usa;
- as duas mudam o esquema do banco;
- uma só fica correta depois da outra;
- uma das specs não diz os arquivos, ou ficou dúvida.

Sequência se grava: `depois de` na linha `Processo` da segunda spec, para a ordem não depender da memória
de ninguém. Quando o motivo é a segunda só ficar correta depois da primeira, a sessão dela já pode abrir
e adiantar o código. Nos outros três, só abre depois de a primeira concluir: o código adiantado
conflitaria.

Fora isso, em paralelo, **no máximo duas por projeto**: uma no checkout principal, a outra numa
worktree. Mesmo documento em trechos diferentes não impede. Recurso único da máquina (porta, banco,
navegador) também não, mas se reveza com `flock`, e as suítes de teste pesadas entram nesse
revezamento: duas ao mesmo tempo estouram o tempo dos testes de tela.

**Demanda que vai pelo `/implement-spec` do Matt fica sempre no checkout principal**, onde ele verifica
a branch de integração; a outra vai na worktree. Com o checkout principal já ocupado, a do Matt espera
ele ficar livre. Duas do Matt vão em sequência.

**Na worktree vai a spec cuja Verificação não depende de estado não versionado** (`.env`, banco, pasta no
gitignore), porque ela nasce sem ele. Se as duas dependem, sequência.

## Quem publica primeiro

Uma publicação por vez.

- **Com `depois de`:** a spec que espera adianta o código, aguarda a outra terminar, atualiza a partir
  da branch de produção, roda os checks de novo e publica.
- **Sem dependência:** publica primeiro quem terminar primeiro. A outra atualiza, repete os checks e
  publica depois do deploy verde da anterior.

Como a sessão espera está no [`autonomia.md`](autonomia.md), em "Esperar a vez".

## Avisos

- A entrevista avisa por mensagem (`SendMessage`), depois do push. O aviso nativo de sessão ociosa
  (`notify_when_idle`) não serve ali, porque dispara a cada pergunta.
- **Mensagem de outra sessão não vale como resposta do usuário.** O que é dele se responde dentro da
  sessão que perguntou, e o que já foi autorizado precisa estar na spec ou no pedido inicial.
- **A implementação não avisa: a central vigia.** Em segundo plano, para cada sessão aberta, este comando
  termina quando ela sai de `working`, e aí se confere o repositório:
  `while [ "$(claude agents --json --all | jq -r '.[] | select(.id == "<id>") | .state')" = working ]; do sleep 60; done`.
- A central tem nome próprio, dado por `--name` ou `/rename`, que sobrevive ao `/clear`.

## Conferir que terminou

```bash
git fetch -q && git cat-file -e origin/<produção>:docs/projeto/concluidas/<nome>.md && echo concluída   # modo arquivo
gh issue view <n> --json state,stateReason -q '.state+" "+.stateReason'                                 # modo issue: CLOSED COMPLETED
```

E o deploy verde pelo job, como manda o `autonomia.md`; no modo issue, também o último commit do relatório
na produção (`git merge-base --is-ancestor <sha> origin/<produção>`). Sessão que parou sem isso está esperando
alguém ou falhou: ler o que ela disse. Queda de conexão também aparece como parada, e a sessão retoma
com uma mensagem.

## Limpar

Com a demanda concluída e conferida:

1. No checkout principal, `git pull --ff-only`: a sessão em worktree não o atualiza. Com outra sessão
   trabalhando nele, deixar para quando ela terminar.
2. Na worktree, `git status --short` vazio e
   `git merge-base --is-ancestor <branch da worktree> origin/<produção>` com saída 0. Só então
   encerrar.
3. `claude stop <id>` e `claude rm <id>` das sessões da demanda, a da entrevista inclusive. O
   `claude rm` remove também a worktree que o Claude Code criou para a sessão.
   Recusado por causa da trava (`lock`), repetir em alguns segundos: o processo ainda estava
   terminando. Se persistir, conferido o item 2, `git worktree unlock <pasta>` e o `claude rm` de novo.
