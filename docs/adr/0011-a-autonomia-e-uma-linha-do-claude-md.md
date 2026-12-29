# 0011 — A autonomia é uma linha do `CLAUDE.md`, desligada por padrão

Data: 2026-12-29 · Status: aceita · Versão: `0.46.0`

## Contexto

As skills do aicf param em perguntas com opções: o caminho, o workspace, a revisão de código, o
destino da branch. Quem deixa a implementação rodando sozinha precisa que elas não parem, e escrevia
as regras à mão em cada pedido. Escritas do zero, elas saíam cautelosas demais, e o agente parava
diante de um teste intermitente, ou frouxas demais, e ele ampliava uma regra do negócio que a spec
não pedia.

## Decisão

**A linha `**Autonomia:** até a produção` liga a autonomia.** Ela mora no arquivo global do harness,
que vale para todos os projetos do usuário, ou no `CLAUDE.md` de um projeto, onde
`**Autonomia:** desligada` também desliga. Do mais forte ao mais fraco: o pedido do usuário, a linha
do projeto, a linha global. Sem linha, desligada.

**O contrato é um arquivo só**, `skills/implementar-spec/autonomia.md`, lido pelas skills que o
aplicam. As exceções de cada projeto ficam na seção `### Execução autônoma` do `CLAUDE.md` dele.

**A linha vence a regra de perguntar** que o template do setup pôs no `CLAUDE.md` dos projetos
existentes. Sem isso o agente teria duas ordens contrárias, e perguntaria.

**Com ela ligada, spec criada é spec aprovada.** A entrevista passa a ser o último ponto em que o
usuário decide, e por isso é ela que colhe as autorizações.

## Alternativas descartadas

- **Um campo de aprovação em cada spec.** Seria um estado a mais para gravar e conferir, e quem liga a
  autonomia já respondeu tudo na entrevista que gerou a spec.
- **Ligada para todos.** Publicar em produção sem perguntar é decisão de cada usuário. Quem atualiza o
  plugin não pode receber esse comportamento sem pedir; pelo mesmo motivo, o template do setup não
  traz a linha.
- **A regra escrita em cada pergunta das skills.** Ficaria espalhada, a manter em sincronia. As skills
  trazem só a condição que manda ler o contrato e o desvio de cada passo; o que decidir, quando parar e
  como publicar moram nele.
- **Hook ou configuração do harness.** O aicf roda em mais de um harness, e a linha é texto que todos
  carregam, como a da mídia do registro ([ADR 0004](0004-midia-do-registro-e-config-propria.md)).

## Consequências

- **A linha é instrução, não trava.** O agente pode deixar de segui-la; quem impede uma ação é o modo
  de permissão do harness, que o aicf não configura.
- **O `/to-tickets` e o `/implement-spec` do Matt continuam pedindo quem abra a sessão:** só o usuário
  os invoca, ou a sessão que ele encarregou disso.
- **Reverter** é apagar o `autonomia.md` e as condições que o citam; a linha que sobrar nos `CLAUDE.md`
  fica sem efeito.
