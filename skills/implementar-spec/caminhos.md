# Critério dos caminhos de implementação

Lido pelo `criar-spec`, ao gravar a sugestão de caminho, e pelo `implementar-spec`, ao decidir o
caminho. Oferecer só os caminhos instalados: a linha "Coleções de skills de workflow instaladas"
do `CLAUDE.md` diz quais.

- **`aicf-direto`**: cabe numa sessão e o diff se descreve numa frase, sem decisão de abordagem.
- **`aicf-plan`**: cabe numa sessão, mas tem abordagem a decidir ou vários arquivos. O plano é
  aprovado antes de mexer no disco.
- **`subagent-driven-development`** (Superpowers): muitos passos acoplados, em sequência, numa
  sessão, quando acertar cada passo vale mais que o tempo. Cada tarefa é revisada antes da
  próxima. É serial, um implementador por vez: **não se sugere para ganhar velocidade**.
- **`to-tickets`** (Matt): fatias verticais com dependência entre elas, que podem atravessar
  sessões. A forma de executar os tickets se decide depois deles, no `implementar-spec`.

## Com a autonomia ligada

Pelo contrato do [`autonomia.md`](autonomia.md), o caminho se escolhe pelo tamanho, sem perguntar e
sem depender da sugestão gravada:

- **Cabe numa sessão:** `aicf-direto`, mesmo que a spec sugira `aicf-plan`. O plan mode exige a
  aprovação do usuário, que não está lá.
- **Não cabe:** o primeiro destes que a máquina e o projeto permitirem:
  1. `to-tickets` seguido de `implement-spec`, com o Matt Pocock instalado e o tracker dele alinhado
     à mídia. As aberturas de sessão estão no [`matt.md`](matt.md);
  2. `subagent-driven-development`, com o Superpowers instalado;
  3. `aicf-direto` em partes, numa branch própria, com fechamento parcial ao fim de cada sessão. A
     branch só se integra com a última parte: na de trabalho, a metade iria junto com a próxima
     publicação.
