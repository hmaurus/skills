# O contrato da autonomia

Lido pelo `criar-spec`, pelo `implementar-spec` e pelo `fechar-demanda` quando a autonomia está
ligada. Com ela, o agente vai da spec criada até a publicação e o fechamento sem perguntar, e conta
no fim o que decidiu e o que ficou para o usuário.

## Quando está ligada

A linha `**Autonomia:**` tem dois valores: `até a produção` e `desligada`. Do mais forte ao mais
fraco:

1. **O que o usuário diz no pedido.** "Autônomo até o deploy" liga ali, mesmo sem a linha. O pedido
   também limita: "pergunte antes de publicar" segura só a publicação, e o resto segue sem pergunta.
2. **O `CLAUDE.md` do projeto.**
3. **O arquivo global do harness** — `~/.claude/CLAUDE.md` no Claude Code.

Sem a linha nos dois arquivos, e sem nada no pedido: desligada. Os dois arquivos já estão no
contexto da sessão; não há comando de leitura.

**Vale para demanda com spec.** Tarefa sem spec fecha pelo `fechar-demanda` como sempre, e não ganha
daqui autorização para publicar.

**Ligada, ela vence a regra de perguntar.** O `CLAUDE.md` de muitos projetos diz "pergunta com
opções nos demais", ou que o agente para e pergunta o caminho entre as fases: isso não se aplica à
implementação com a autonomia ligada. A entrevista continua sendo do usuário.

**As exceções do projeto** moram na seção `### Execução autônoma` do `CLAUDE.md` dele, que libera ou
acrescenta casos à lista de parar abaixo. Se ela aponta um doc, ler o doc.

## Decidir

Toda pergunta de skill e toda decisão técnica que a spec não resolve: escolher a opção recomendada,
seguir e anotar a decisão com o motivo. Isso cobre o caminho, o workspace, a revisão de código (roda,
em vez de propor), a integração e as edições de ticket e de tracker. O caminho se escolhe pela seção
"Com a autonomia ligada" do [`caminhos.md`](caminhos.md).

**Qual spec implementar não entra aqui.** Sem alvo no pedido e com mais de uma spec aberta, perguntar.

**Dúvida sobre como o produto se comporta não é decisão técnica.** Fazer o mínimo que a spec diz,
sem criar nem ampliar regra, e anotar a dúvida para o usuário. Não parar.

## Parar e esperar o usuário

Só nestes seis casos:

1. publicação ou migration que falhou em produção, depois de uma nova tentativa. Não consertar
   produção à mão;
2. apagar dado, ou fazer algo irreversível, que a spec não previu;
3. gastar dinheiro, usar credencial ou conta de terceiro sem autorização;
4. mandar mensagem a quem usa o produto, ou publicar em nome do usuário;
5. mudar termos de uso, contrato ou licença;
6. entregar diferente do que a spec promete, ou com critério da Verificação falhando.

O que a spec ou o pedido já autoriza não para. Parar segura **só o passo afetado**: o resto continua
até onde não toca nele. Antes de parar, commitar o que existe. Com um passo da spec parado, a demanda
não conclui: o fechamento é parcial, e o que falta vai em **Pendências do usuário**, dentro de
`## Estado em andamento`.

**Não é motivo para parar:**

- **CI ou teste vermelho.** Ler a causa. Falha intermitente e alheia à demanda se repete uma vez;
  falha real se corrige no código, nunca no teste.
- **Limite de uso.** Retomar o subagente parado com uma mensagem, em vez de relançar.
- **Credencial fora do alcance do agente numa conferência.** Vira pendência.

## Publicar

**Quando:** em qualquer workspace, depois dos checks, da Verificação da spec e da revisão, e antes do
relatório. Assim ele registra o que foi ao ar, e a demanda só conclui publicada. O commit de
fechamento segue depois, pelo mesmo caminho.

**A ordem** é a que o projeto escreveu, na seção `## Git` ou de publicação do `CLAUDE.md`. Se nenhuma
delas a disser:

1. merge na branch de trabalho e push;
2. CI verde no mesmo SHA;
3. envio à branch de produção;
4. deploy verde. Conferir o **job** de deploy, não só o run, que fica verde com o job pulado:
   `gh run view <id> --json jobs --jq '.jobs[] | "\(.name): \(.conclusion)"'`;
5. havendo endereço de produção, uma requisição real a ele.

**Qualquer que seja a ordem, quatro cuidados:**

1. **Olhar o que vai junto**, depois de `git fetch -q`. Antes de integrar:
   `git log --oneline origin/<produção>..origin/<trabalho>`. Antes do envio à produção:
   `git log --oneline origin/<produção>..<sha que vai ser enviado>`. Código de outra demanda ainda não
   concluída:
   - em andamento noutra sessão → não integrar, e esperar a vez, como abaixo;
   - pronto, com a demanda parada só à espera da publicação → vai junto, e o relatório diz;
   - inacabado e parado, ou que o usuário mandou segurar → não enviar à produção: a publicação vira
     pendência.

   Commit que só mexe no registro de demandas (uma spec nova, por exemplo) não segura nada.
2. **Trazer a branch de trabalho remota antes de integrar.** Se veio commit novo, refazer o cuidado 1 e
   repetir os checks e a Verificação da spec com ele dentro, antes do push.
3. **Conferir que a última publicação deu certo**, quando o projeto tem CI:
   `gh run list -b <produção> -L 1 --json conclusion -q '.[0].conclusion'`, e o job de deploy. Se falhou,
   não publicar por cima: a publicação vira pendência. Não vale quando esta demanda é o conserto da
   falha, nem quando a falha é dela própria, que segue a lista de parar.
4. **Enviar à produção o próprio commit**, `git push origin <sha>:<produção>`, e não a ponta da branch,
   que pode ter recebido código de outra sessão. Push recusado se resolve sem forçar: refazer os cuidados
   1 e 2; se quem recusou foi a produção, ela tem commit que a branch de trabalho não tem, e antes vem
   `git merge origin/<produção>`, com os checks de novo.

**Em worktree**, a branch de trabalho está em uso no checkout principal, e o git não a abre de novo:
trazer a remota por `git fetch && git merge origin/<trabalho>` e enviar por
`git push origin HEAD:<trabalho>`.

Script de dados em produção roda antes em modo de ensaio, quando ele tem um. Projeto sem deploy
termina no push com o CI verde; sem CI, no push.

### Esperar a vez

Uma publicação por vez. A sessão espera em dois casos:

- **a spec tem `depois de`** na linha `Processo`, e a demanda apontada ainda não está concluída na
  branch de produção;
- **outra sessão está publicando:** há código dela na branch de trabalho e não na de produção, ou
  execução em andamento na de produção
  (`gh run list -b <produção> --json status --jq 'map(select(.status != "completed")) | length'`
  diferente de 0).

Enquanto espera, o código fica **numa branch própria**, com commit e push nela, e nada vai à branch de
trabalho nem à de produção. O comando:

```bash
for i in $(seq 28); do
  git fetch -q && git cat-file -e origin/<produção>:docs/projeto/concluidas/<nome>.md 2>/dev/null && { echo concluída; break; }
  sleep 60
done
```

No Claude Code, rodá-lo com a ferramenta `Monitor` e `timeout_ms` em 1800000: a sessão em segundo plano
com um monitor conta como ocupada, e com um comando comum pode ser desligada depois de uma hora. No
`claude -p`, que corta o monitor em 10 minutos, ou sem essa ferramenta, usar comando em segundo plano com
o `timeout` no mesmo valor. No modo issue, a condição é
`[ "$(gh issue view <n> --json state,stateReason -q '.state+" "+.stateReason')" = "CLOSED COMPLETED" ]`.
Para a execução em andamento, é o `gh run list` acima dar 0.

- **Terminou sem `concluída`:** rodar de novo, até doze vezes, cerca de seis horas. Depois disso,
  fechamento parcial, com a publicação nas pendências.
- **Concluída:** esperar também a execução em andamento na produção. No modo issue, conferir que o código
  da outra chegou lá: `git merge-base --is-ancestor <último commit do relatório dela> origin/<produção>`.
- **Então** `git merge origin/<produção>` na branch própria, checks e Verificação da spec de novo, e
  publicar, com os quatro cuidados.

## Esperas e restos

- Esperar com comando em segundo plano que termina sozinho, com o SHA completo: `gh run list -c` com
  SHA curto devolve lista vazia, sem erro.
- Não usar `pgrep -f` nem `pkill -f`: o padrão casa com o próprio comando.
- No fim, encerrar os processos e subagentes que a sessão abriu.

## Informar no fim

O relatório ganha dois itens, sempre escritos, com "nenhuma" quando for o caso. No fechamento parcial
eles vão em `## Estado em andamento`. A última mensagem da sessão os repete:

- **Decisões tomadas sem o usuário** — o que, por quê, e as dúvidas de comportamento em que se fez o
  mínimo.
- **Pendências do usuário** — o que falta e como fazer.
