# Uma sessão central não tem apoio do aicf

Processo — entrevista: a definir · implementação: a definir

O usuário quer trabalhar falando com uma sessão só, a **central**. Ela abre as sessões que o
entrevistam e as que implementam, acompanha e relata. O aicf foi escrito para o contrário: o usuário
está dentro de cada sessão e faz a passagem entre elas, com `/clear` e o comando seguinte. Por isso
falta ao aicf o que uma central precisa ler no registro: que a spec foi aprovada, até onde a
aprovação vai e o que precisa esperar por outra spec.

**Condição para começar:** o teste em andamento terminar e o usuário aprovar. Em 2026-12-29, duas
specs aprovadas de um projeto privado foram para duas sessões autônomas em paralelo, até a produção.
Até lá, nenhuma skill muda. O que o teste precisa responder está em [O que o teste
decide](#o-que-o-teste-decide).

A pesquisa que sustenta a proposta, com os comandos que a conferem:
[sessão central nos vizinhos e no Claude Code](../../referencias/sessao-central-nos-vizinhos-e-no-claude-code.md).

## O pedido do usuário (2026-12-29, ortografia ajustada)

> Vou pedir demandas pra você > você vai abrir sessões novas para criar specs > eu abro a sessão,
> faço a entrevista > no fim da entrevista eu aprovo a spec > assim que eu aprovar, este agente deve
> lhe dizer que a entrevista acabou e a spec está aprovada e criada > você fecha a sessão que me
> entrevistou e criou a spec e cria uma ou mais sessões de implementação autônomas até deploy main >
> eu volto pra sua tela e vejo isso acontecer e você me orienta do que acabou de fazer, e aguardo
> você dizer que estão prontas e as sessões encerradas.

Ele aceita sugestões de um processo melhor. Trabalha sozinho e não quer dois mecanismos para a
mesma coisa.

## Proposta

**O registro guarda o estado; a mensagem só chama a atenção.** Tudo o que a central precisa para
continuar está no repositório ou na lista de sessões do Claude Code. Uma mensagem perdida atrasa o
trabalho e não perde nada.

### O processo

| Passo | Quem | O que acontece |
| --- | --- | --- |
| 1. Pedido | usuário, na central | A central abre a sessão de entrevista na pasta do projeto, com um nome que diz o projeto e a demanda. Pedido pequeno, sem decisão em aberto, vai direto a uma sessão que faz e fecha |
| 2. Entrevista | usuário, na sessão nova | `/aicf:criar-spec`, como hoje |
| 3. Aprovação | usuário, na mesma sessão | Aprova a spec. A implementação vai sozinha até a produção, salvo se ele disser outra coisa. A sessão grava a aprovação e o alcance na spec, faz commit e push, e só então avisa a central |
| 4. Passagem | central | Lê a spec no repositório, confere a aprovação e o push, e para a sessão da entrevista |
| 5. Ordem | central | Compara a spec com as que estão em andamento e decide entre paralelo e sequência |
| 6. Implementação | sessão nova, uma por spec | `/aicf:implementar-spec`, publicação e `/aicf:fechar-demanda` |
| 7. Conferência | central | Avisada de que a sessão parou, confere no repositório: demanda em `concluidas/` na branch de produção e deploy verde. Só então relata e encerra a sessão |

O que muda em relação ao que o usuário descreveu, e por quê:

- **A aprovação já diz o alcance da autonomia.** Mensagem de outra sessão não vale como aprovação do
  usuário, por regra do Claude Code. Gravada na spec pela sessão em que ele respondeu, a aprovação
  chega à implementação sem depender do que a central conta.
- **A sessão da entrevista é parada, e não apagada, até a demanda fechar.** Parar libera a máquina, e
  a conversa continua salva para uma dúvida da implementação. Apagar também remove a worktree que o
  Claude Code tenha criado para ela.
- **"Terminou" é conferido no repositório.** O aviso nativo dispara quando a sessão termina um
  turno, o que também acontece quando ela para com uma pergunta.

### Como a entrevista avisa a central

A sessão manda uma mensagem (`SendMessage`) ao nome da central: "spec `<nome>` aprovada". Só depois
do commit e do push.

- **Central fechada:** a mensagem falha com erro e não fica guardada (testado em 2026-12-29). A spec
  aprovada está no repositório, e a próxima central a encontra ao começar.
- **Central depois de um `/clear`:** a mensagem chega à conversa nova, se a central tiver nome
  próprio, dado por `--name` ou `/rename`. Nome gerado pelo Claude Code se perde no `/clear`. Como a
  mensagem cita a spec e o resto está nela, a conversa nova sabe o que fazer.
- **Mensagem retida:** acontece quando as duas sessões estão em classes de permissão diferentes. O
  caminho simples é abrir todas no mesmo modo.

Para saber que a **implementação** parou, a central usa o aviso nativo (`notify_when_idle`), que não
exige nada da outra sessão. Ele serve para um aviso só e expira em 12 horas: se a demanda não
terminou, a central se inscreve de novo. Para a **entrevista** ele não serve, porque dispara a cada
turno que termina, inclusive o que termina numa pergunta ao usuário.

### Onde fica o estado

Nenhum arquivo novo.

| O que uma central nova precisa saber | Onde lê |
| --- | --- |
| Que specs estão aprovadas, e até onde vai a autonomia | a linha `Processo` da spec |
| O que está em andamento e o que espera o usuário | `claude agents --json --all`, com o nome da spec no nome da sessão |
| Que spec espera por outra | a linha `Processo` da spec que espera |
| O que já terminou | `concluidas/`, ou issue fechada, na branch de produção |

A linha `Processo` ganha dois campos, escritos só quando há o que dizer. Forma a confirmar na
entrevista:

```
Processo — entrevista: criar-spec · implementação: a definir · sugestão: aicf-direto (…) · aprovada: 2026-12-29, até a produção · depois de: <outra spec>
```

Hoje a pasta `specs/` não basta como sinal: o `criar-spec` grava a spec e só depois pede a revisão do
usuário (`grep -c 'pedir revisão antes de considerar fechada' skills/criar-spec/SKILL.md` → 1, na
0.45.0). Um arquivo ali pode ser rascunho.

**Decidido pelo usuário em 2026-12-29: spec criada é spec aprovada** (pergunta 3). O campo `aprovada` sai
do exemplo acima, e onde este texto diz "aprova" ou "grava a aprovação", leia-se: a sessão cria a spec,
faz commit e push, e avisa a central, sem pedir revisão. O `depois de` não muda.

### Paralelo ou sequência

A central compara o item "Arquivos e interfaces" das duas specs. **Vão em sequência** quando
qualquer uma destas é verdade:

- mexem no mesmo arquivo de código, ou uma muda função, tipo ou resposta de API que a outra usa;
- as duas mudam o esquema do banco;
- uma só fica correta depois da outra: um texto, uma regra ou um dado que a primeira muda;
- uma das specs não diz os arquivos, ou a central ficou em dúvida.

Fora isso, **em paralelo**, uma no checkout principal e a outra numa worktree, no máximo duas até a
prática mostrar que cabe mais. Mesmo documento em trechos diferentes não impede. Recurso que é um só
na máquina (porta, banco, navegador) também não: o pedido diz como revezar, com uma trava de arquivo
(`flock`).

**Quem publica primeiro:**

- **Há dependência:** publica primeiro a spec de que a outra depende. A segunda termina o código,
  espera a primeira aparecer em `concluidas/` na branch de produção, atualiza a partir dela, roda os
  checks de novo e publica.
- **Não há:** publica primeiro a que terminar primeiro. A outra atualiza, roda os checks de novo e
  publica depois do deploy verde da anterior.

Uma publicação por vez, sempre. Sessão parada segura só quem depende dela.

### Até onde vai a autonomia

O contrato é o da intent [a autonomia depende de um prompt escrito à
mão](../intents/a-autonomia-depende-de-um-prompt-escrito-a-mao.md): decidir pela recomendação, registrar e
parar só diante do perigo. A central não cria outro; ela entrega o da spec e o do projeto. **Sempre
para no usuário:**

- a aprovação da spec, e qualquer mudança no que ela promete;
- migration que falha em produção, ou deploy vermelho depois de uma nova tentativa;
- apagar dado ou fazer algo irreversível que a spec não previu;
- gasto, credencial e conta de terceiro;
- mensagem a quem usa o produto e publicação em nome do usuário;
- texto jurídico, salvo onde o projeto liberou;
- critério da Verificação que falhou.

A resposta é dada dentro da sessão que perguntou. A central avisa e aponta a sessão.

### O que muda em cada skill

| Skill | Mudança |
| --- | --- |
| `criar-spec` | Na aprovação, grava os campos, com o alcance padrão ou o que o usuário disser, faz commit e push. Avisa quem abriu a sessão, quando o pedido inicial disser a quem |
| `implementar-spec` | Lê a aprovação. Com autonomia, segue sem perguntar: `aicf-direto`, ou `to-tickets` e `implement-spec` quando a spec não cabe numa sessão. Sugestão `aicf-plan` vira `aicf-direto`, com o plano revisado por um subagente que não o escreveu. Confere `depois de` antes de publicar |
| `fechar-demanda` | Com autonomia, integra e publica conforme a aprovação. O relatório ganha as decisões tomadas sem o usuário e as pendências dele. Garante que o fechamento chegue à branch de produção |
| `proxima-demanda` | Marca o que já está em andamento e aponta o par que pode andar junto |
| `midia/` | A regra de commit e push da spec aprovada, e os campos novos nos dois modos |
| `setup` | A área do projeto para a autonomia, que a outra intent já pede |
| `ajuda` e README | Os campos novos e o critério de paralelo |

As skills não precisam saber que existe uma central. Elas gravam e leem a spec; quem abriu a sessão
diz no pedido se quer ser avisado.

### Onde mora a skill da central

**Recomendação: fica onde está, num plugin privado do autor, e o método vai para o aicf.** Ela
despacha qualquer trabalho, não só demanda do aicf, e traz detalhes da máquina e da rotina do
usuário. O que é das demandas (aprovação, ordem, autonomia, conferência) entra no aicf, e a skill
privada passa a apontar para ele em vez de repetir.

Uma `/aicf:central` pública só depois, se alguém além do autor for usá-la. Ela existiria só no Claude
Code, enquanto o aicf também tem o Antigravity como alvo. E o modo sem pedidos de
permissão (`bypassPermissions`), que evita que a sessão autônoma pare, é indicado pela documentação
do Claude Code só para ambiente isolado: um plugin público não deveria exigi-lo.

A skill privada muda pouco: exigir nome fixo para a central, ler as specs aprovadas ao começar,
seguir o critério de ordem, usar o aviso nativo e parar a sessão da entrevista em vez de apagá-la.

### Quem usa o aicf sem central

Continua igual: entrevista numa sessão, `/clear`, implementação em outra. Os campos novos são
opcionais, e spec sem eles segue as perguntas de hoje. O que muda para esse usuário é um ganho: quem
deixa uma implementação rodando sozinha grava a autorização uma vez, sem escrevê-la no pedido.

## O que o teste decide

- **A ordem segurou?** A segunda sessão esperou a primeira aparecer em `concluidas/` na branch de
  produção.
- **Alguma parou à toa,** ou deixou de parar quando devia?
- **O pedido escrito pela central bastou?** Ele levou à mão a autorização, os limites, a convivência
  e o relatório. O que se repetiu nos dois pedidos é o que o aicf deve absorver.
- **A segunda refez muito trabalho** ao atualizar a partir da primeira?
- **A sessão sobreviveu à espera,** ou foi desligada por ficar ociosa?

**Resultado (2026-12-29): deu certo.** As duas specs foram à produção em menos de duas horas e meia, sem
pergunta ao usuário no caminho.

- **A ordem segurou.** A segunda terminou o código, esperou a primeira em `concluidas/` na branch de
  produção e só então enviou. Publicou depois do deploy verde da primeira.
- **Nenhuma parou à toa.** O CI da primeira reprovou por um teste intermitente alheio à demanda: ela
  viu o motivo, repetiu uma vez e seguiu. O que ficou para o usuário veio no relatório.
- **A segunda refez os checks, não o código.** Adiantou o rebase quando a primeira chegou à `develop`,
  sem enviar, e repetiu os checks e o e2e inteiro sobre a base final enquanto esperava.
- **As sessões sobreviveram à espera,** com um comando em segundo plano que vigiava o repositório.
- **As duas também se falaram direto:** a primeira avisou a segunda de que o caminho estava livre. A
  central não precisou intermediar.
- **O que custou:** duas suítes na mesma máquina estouraram o tempo de testes de tela, mesmo com a
  trava. O CI passou limpo.
- **O que sobrou para a central:** atualizar o checkout principal e remover a worktree, que a sessão
  isolada não consegue fazer. O processo precisa desse passo no fim.
- **Aprovação repassada não vale.** Noutro projeto, no mesmo dia, uma sessão parou para pedir algo que
  era do usuário; ele respondeu à central, a central repassou, e a sessão recusou e pediu a resposta
  dele ali dentro. O que a spec ou o pedido inicial já autoriza não passa por isso: mais um motivo
  para a entrevista esgotar as autorizações.

O que a prática já mostrou, antes do teste:

- Central em `bypassPermissions` e sessão em `dontAsk` não se falam: a mensagem fica retida e expira.
- `claude --bg --resume <id>` com opções novas cria uma cópia com outro id; sem opções, continua a
  mesma sessão.
- Sessão ociosa sai do ar depois de cerca de uma hora e deixa de receber mensagem.

## Descartado

- **Aplicativo ou coleção de terceiro para a central.** Os que mais se aproximam trazem estado fora
  do repositório ou exigem PR, e em nenhum se achou a fase de entrevista.
- **Agent teams do Claude Code.** É experimental, e o time vive dentro da sessão do líder.
- **Arquivo com a lista de execuções.** Repetiria o que o nome da sessão e a spec já dizem, e
  precisaria ficar sincronizado.
- **Entrevista dentro da central,** como faz a skill `ea` do Matt Pocock. Enche o contexto da
  central, e o usuário já escolheu a sessão separada.

## Relacionadas

- [A autonomia depende de um prompt escrito à
  mão](../intents/a-autonomia-depende-de-um-prompt-escrito-a-mao.md): o contrato que esta usa. **Vem antes.**
- [O critério de caminho ignora a presença do usuário e o
  porte](../intents/o-criterio-de-caminho-ignora-presenca-e-porte.md): com central, o usuário está
  ausente por padrão na implementação.
- [O `/to-tickets` espera a sessão seguinte](../intents/o-to-tickets-espera-a-sessao-seguinte.md): os
  comandos do Matt que só o usuário digita, e onde eles rodam. Pesa na pergunta 6.
- [A ordem sugerida some com a sessão](../intents/a-ordem-sugerida-some-com-a-sessao.md): o arquivo de
  ordem que ela propõe e o campo `depois de` não podem dizer a mesma coisa em dois lugares.

## Em aberto para a entrevista

Em 2026-12-29 o usuário respondeu às perguntas 2 e 6: "por default, se eu não disser nada os modos
de implementação serão sempre com autonomia até deploy aicf-direto ou to-tickets + implement-spec".
No mesmo dia respondeu à 3. As outras cinco seguem abertas.

1. **O teste serviu?** Deu certo ([resultado](#o-que-o-teste-decide)), e o usuário já tinha dito que,
   nesse caso, o método entra no aicf. Falta só ele confirmar o que ajustar.
2. **A aprovação vale até onde, por padrão?** _Respondida em 2026-12-29:_ até a produção, sem
   perguntar a cada spec. O usuário diz quando quiser diferente. **Falta decidir** onde esse padrão
   fica escrito, já que é a escolha deste usuário e não a de todo mundo que instala o aicf: a área do
   projeto que a intent da autonomia propõe é a candidata.
3. **A aprovação precisa de um campo na spec?** _Respondida em 2026-12-29:_ não, nem de um passo de
   aprovação. "Depois da última pergunta e minha última resposta da entrevista, assim que a spec é
   criada já pode considerar aprovada e enviado o sinal para você. (eu não costumo ler as specs prontas,
   eu sempre aprovo) Qualquer coisa eu corrijo depois quando tiver testando o app, e tem dado certo."
   Com isso, o que a spec decide sem ter sido perguntado chega à produção sem ele ver: a entrevista
   precisa perguntar tudo o que é dele antes de gravar, e o relatório final lista essas decisões.
   **Falta decidir** se isso vale para todo mundo que instala o aicf, onde o `criar-spec` hoje pede a
   revisão, ou só com a autonomia ligada na área do projeto (pergunta 2).
4. **A lista do que sempre para** está certa? Falta ou sobra algum item?
5. **A central fica no plugin privado?** Ou o usuário quer uma `/aicf:central` pública desde já.
6. **Com autonomia, o caminho do Matt é opção?** _Respondida em 2026-12-29:_ sim, para a spec grande
   demais para uma sessão. **Falta resolver** como começar, porque o `/to-tickets` e o
   `/implement-spec` só o usuário invoca:
   - **A testar:** se uma sessão aberta com `claude --bg` e o comando no começo do pedido conta como
     invocação do usuário. Encerra quando um teste assim rodar a skill ou for recusado.
   - **O `/to-tickets` também para no meio:** ele mostra a divisão e espera a aprovação do usuário
     (`grep -c 'Iterate until the user approves the breakdown'
     ~/.claude/plugins/cache/mattpocock/mattpocock-skills/1.3.2/skills/engineering/to-tickets/SKILL.md`
     → 1). Decidir se, com autonomia, um subagente revisor responde, ou se o fatiamento fica na sessão
     da entrevista, com o usuário presente.
7. **Quantas specs em paralelo?** Recomendação: duas.
8. **Uma demanda só ou duas?** Entrevistar esta junto da intent da autonomia, ou depois dela.
   Recomendação: entrevistar juntas e implementar a autonomia primeiro.
