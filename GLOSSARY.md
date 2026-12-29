# aicf

Glossário do plugin. Vale para README, skills, PRD, demandas e ADRs. Quando dois nomes disputam a
mesma coisa, o canônico é o que está em negrito; os outros ficam em _Evitar_.

## Linguagem

**Demanda**:
A unidade de trabalho: algo que se quer no projeto, da ideia crua ao registro do que foi feito.
Existe num lugar só, como arquivo ou como issue.
_Evitar_: tarefa, feature, ticket, item

**Estado**:
Onde a demanda está no registro: backlog, intent, spec ou concluída. Na mídia de arquivos é a
pasta; na de issues, o label.
_Evitar_: incerto, decidido, pronta para implementar (como nomes de estado), status, etapa

**Intent**:
O estado da demanda decidida, ainda não entrevistada. Sabe-se que será feita; não se sabe como.
_Evitar_: ideia, rascunho, proposta

**Backlog**:
O estado da demanda que ainda não é certeza. O que a separa de intent é certeza, não urgência:
incerta vai para backlog, decidida vai para intent.
_Evitar_: wishlist, ideias futuras

**Spec**:
O estado da demanda madura: a entrevista acabou e não sobrou decisão em aberto. É o que a
implementação consome.
_Evitar_: design doc, PRD, plano

**Concluída**:
O estado da demanda que passou pelo fechamento, com o relatório gravado nela.
_Evitar_: entregue, finalizada, done

**Fase**:
Uma das quatro etapas de trabalho por que toda demanda passa: registro, entrevista,
implementação, fechamento. A fase é o que se faz; o estado é onde a demanda fica depois.
_Evitar_: demanda (como nome da primeira fase), estado

**Ciclo de vida da demanda**:
O percurso de uma demanda pelas quatro fases, do registro ao fechamento. É o aicf que o conduz:
escolhe o caminho de cada fase e faz a passagem entre elas. Em inglês, _work item lifecycle_.
_Evitar_: ciclo de desenvolvimento (é o SDLC), ciclo de vida do produto (é mais amplo), fluxo de
demandas

**Caminho**:
Quem conduz uma fase: uma coleção de skills, ou o **caminho aicf**, que vem com o plugin e serve a
quem não instalou as coleções. Escolhe-se um por fase, e as escolhas são independentes entre si: diz-se "caminho de
entrevista" ou "caminho de implementação" conforme a fase.
_Evitar_: método, modo, fluxo, caminho mínimo (como nome)

**Autonomia**:
A permissão para o agente ir da spec criada até a publicação e o fechamento sem perguntar. É uma linha
do `CLAUDE.md`, do projeto ou global, desligada por padrão. Não dispensa a entrevista nem os casos em
que o agente para e espera o usuário.
_Evitar_: modo autônomo, piloto automático, bypass (é o modo de permissão do harness)

**Central**:
A sessão que fica aberta com o usuário e abre as outras: a que o entrevista e as que implementam, uma
por spec. Acompanha, confere o fim no repositório, limpa e relata. Não entrevista nem implementa.
_Evitar_: orquestrador (é quem distribui tickets dentro de uma spec), sessão principal, líder

**Coleção de skills**:
Um conjunto de skills de terceiro que conduz a engenharia de software: Superpowers ou Matt Pocock,
as duas que o aicf integra.
_Evitar_: framework, framework de desenvolvimento, método

**Harness**:
O agente que carrega e roda as skills: Claude Code, Antigravity, Codex, opencode. É **alvo**
quando o aicf é testado nele a cada versão (Claude Code, Antigravity), e **compatível** quando o
aicf evita quebrar nele mas não o testa (Codex, opencode).
_Evitar_: ferramenta, CLI

**Gestão de produto**:
A camada que o aicf acrescenta por cima da engenharia de software: o quê e o porquê do produto, e o
que saiu de fato. São o PRD, o roadmap, o registro de demandas e o relatório. Sem artigo quando é a
disciplina; "gestão do produto" quando se fala de um produto específico.
_Evitar_: governança, gestão de projeto, processo, metodologia

**Engenharia de software**:
A camada do como construir: as fases de entrevista e de implementação, cada uma conduzida por um
caminho.
_Evitar_: implementação (como nome da camada; é o nome de uma fase)

**Registro**:
A primeira fase: gravar a demanda na mídia e decidir o estado dela pela certeza, backlog ou intent.
É o que põe a demanda no registro de demandas. Pode ser pulada: a ideia que vai direto à
entrevista nasce como spec. Em inglês, _intake_.
_Evitar_: demanda (como nome da fase), captura, triagem

**Registro de demandas**:
O conjunto das demandas que o aicf acompanha num projeto, todas numa mesma mídia. Em inglês,
_work item registry_ — nome adotado pelo aicf, não termo consolidado da indústria.
_Evitar_: governança

**Mídia do registro**:
Onde a demanda mora no projeto: arquivos em `docs/projeto/` ou issues do GitHub. Escolha do
projeto, declarada uma vez.
_Evitar_: tracker, modo arquivo/modo issue (como nome da escolha)

**Fechamento**:
A fase que registra o que saiu de fato: relatório na própria demanda, arquivamento e promoção do
que se aprendeu. Não decide o destino do código; isso é da implementação.
_Evitar_: entrega, conclusão, encerramento

**Relatório**:
O texto do fechamento: o que foi feito e o que saiu diferente do planejado, gravado junto da
demanda.
_Evitar_: resumo, changelog, release notes

**PRD**:
O documento do produto: problema, público, proposta, escopo, modelo, sucesso e riscos. Não passa
pelo ciclo da demanda; é revisado quando uma decisão o contraria.
_Evitar_: visão, briefing, spec do produto
