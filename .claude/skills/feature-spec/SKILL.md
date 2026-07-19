---
name: feature-spec
description: Gera a especificação formal de uma nova feature deste projeto (6308-spec-driven-development), seguindo o template oficial do GitHub Spec Kit — user stories priorizadas (P1/P2/P3) independentemente testáveis, cenários Given/When/Then, requisitos funcionais, entidades-chave, success criteria mensuráveis e assumptions. Use esta skill sempre que o usuário descrever uma nova funcionalidade a construir, pedir para "especificar", "criar spec", "documentar feature", "seguir spec-driven development", mencionar o template do Spec Kit, ou quando fizer sentido dado que o projeto já organiza features em `FEATURES/`, mesmo que o usuário não diga explicitamente "use a skill feature-spec". Gera apenas a especificação (spec.md); não escreve plano técnico nem código.
---

# Feature Spec (GitHub Spec Kit)

Gera o documento `spec.md` de uma feature nova, seguindo rigorosamente o template em `assets/spec-template.md`. Este é o ponto de partida do fluxo spec-driven do projeto — a especificação descreve **o que** o sistema deve fazer e **por que**, do ponto de vista do usuário, sem decisões de implementação. O plano técnico (`plan.md`, com schema, services, endpoints) é uma etapa separada e posterior, fora do escopo desta skill.

## Por que a entrevista importa mais que o preenchimento

O maior risco ao gerar uma spec não é o formato — é inventar decisões de negócio que ninguém tomou. Prioridade de user story, critério de sucesso mensurável e "assumption" são exatamente os pontos onde é tentador simplesmente preencher algo plausível. Resista a isso: se a descrição da feature não deixa claro algo que o template pede, é melhor perguntar ou marcar `[NEEDS CLARIFICATION: ...]` do que adivinhar. Uma spec com lacunas explícitas é mais útil do que uma spec completa e errada, porque quem for implementar vai confiar nela.

Isso não significa interrogar o usuário sobre tudo. Se a descrição da feature já é detalhada o suficiente para responder a uma pergunta, não pergunte de novo — extraia a resposta do que já foi dito. Avalie completude antes de decidir o que perguntar.

## Processo

### 1. Reunir a descrição da feature

Pegue a descrição da feature fornecida pelo usuário (o argumento passado à skill, ou a mensagem da conversa que motivou a chamada). Guarde o texto original — ele vai para o campo `**Input**: User description:` do template, sem reescrever.

### 2. Avaliar completude e entrevistar o que faltar

Releia a descrição contra cada seção obrigatória do template (`assets/spec-template.md`). Para cada uma, decida: "dá pra preencher com confiança a partir do que foi dito, ou eu estaria inventando?"

As lacunas mais comuns, nesta ordem de frequência:

- **Prioridade das user stories**: se a feature tem múltiplas capacidades, qual é o P1 (o corte mínimo que já entrega valor sozinho) vs. P2/P3? Pergunte se não estiver óbvio — não assuma que a ordem em que o usuário descreveu é a ordem de prioridade.
- **Success Criteria mensuráveis**: esta seção é a mais frequentemente esquecida ou preenchida com algo vago. Insista em números/limites concretos (tempo, volume, taxa) e **tecnologia-agnósticos** — nada de "a query roda em X ms" (isso é detalhe de implementação); prefira "o usuário completa a ação em menos de N segundos" ou "N% dos pedidos são processados sem erro".
- **Assumptions**: toda decisão de escopo que o usuário não especificou, mas que você precisou assumir para poder escrever a spec, vai aqui — não fica implícita em outro lugar.
- **Edge cases e requisitos ambíguos**: onde o comportamento correto depende de uma regra de negócio não mencionada, use o marcador `[NEEDS CLARIFICATION: pergunta específica]` diretamente no texto do requisito (ver exemplo no próprio template, seção Functional Requirements).

Quando decidir perguntar, use perguntas objetivas (múltipla escolha quando fizer sentido — a ferramenta de pergunta ao usuário disponível neste ambiente suporta isso) em vez de pedir "me dê mais detalhes" de forma aberta. Isso é mais rápido para o usuário responder e produz respostas mais fáceis de traduzir direto para o documento.

Não avance para a escrita do documento com decisões de negócio em aberto que dá para perguntar — só use `[NEEDS CLARIFICATION]` para o que genuinamente não foi possível resolver com o usuário nesta interação.

### 3. Determinar a pasta e o nome da feature

Este projeto guarda specs em `FEATURES/<PASTA>/spec.md` (já existe `FEATURES/REVISAO-E-REENTRADA-DE-ESTOQUE/spec.md` + `plan.md` como precedente).

- Conte quantas subpastas já existem em `FEATURES/`. O número da nova feature é essa contagem + 1, com 3 dígitos (`001`, `002`, `003`...).
- Gere um slug em **maiúsculas com hífens** a partir do nome da feature (mesmo padrão de `REVISAO-E-REENTRADA-DE-ESTOQUE`), ex.: `002-CANCELAMENTO-DE-PEDIDO` → pasta `FEATURES/002-CANCELAMENTO-DE-PEDIDO/`.
- No campo `**Feature Branch**` dentro do próprio documento, use o mesmo número mas em **minúsculas com hífens** (convenção padrão de branch git, independente do nome da pasta): `002-cancelamento-de-pedido`. Pasta e branch não precisam ter a mesma capitalização — a pasta segue a convenção já estabelecida no projeto, o branch segue a convenção usual do git.

### 4. Preencher o template

Copie a estrutura de `assets/spec-template.md` integralmente — não pule seções, mesmo as marcadas como fáceis de esquecer (`Success Criteria`, `Assumptions`). Ao preencher:

- **User Stories**: cada uma precisa ser lida como uma fatia vertical completa e independente — se só a P1 fosse implementada, o sistema já entregaria valor sozinho. Se uma "user story" só faz sentido em conjunto com outra (não é standalone), ela não deveria ser uma story separada — é um requisito funcional dentro de outra story, ou uma dependência a anotar.
- **Acceptance Scenarios**: formato `Given/When/Then` estrito, sem ambiguidade sobre estado inicial e resultado esperado.
- **Functional Requirements**: numerados sequencialmente `FR-001`, `FR-002`... Cada um deve ser verificável (dá pra escrever um teste que comprove que foi atendido ou não).
- **Key Entities**: só incluir se a feature envolve dados novos ou alterados; descrever o que a entidade representa e seus atributos-chave, sem se preocupar com tipo de coluna ou índice (isso é decisão de implementação, vai para o `plan.md`, não aqui).
- **Success Criteria**: tecnologia-agnóstico por definição — se a métrica menciona um framework, endpoint ou tabela específica, ela pertence ao plano técnico, não à spec.
- **Assumptions**: liste mesmo as que parecem óbvias; é isso que permite alguém discordar delas mais tarde sem precisar reconstruir o raciocínio.

Preencha `**Created**` com a data atual e `**Status**: Draft`.

### 5. Salvar e resumir

Escreva o arquivo em `FEATURES/<NNN-SLUG>/spec.md`. Ao final, responda ao usuário com um resumo objetivo (não repita o documento inteiro):

- O que foi decidido (prioridades das user stories, principais requisitos).
- O que ficou marcado como `[NEEDS CLARIFICATION]` e por quê.
- Lembrete de que o próximo passo natural (fora desta skill) é o plano técnico de implementação (`plan.md`), quando o usuário quiser seguir.

Não escreva código, não edite nada em `src/`, e não gere `plan.md` — esta skill entrega só a especificação.
