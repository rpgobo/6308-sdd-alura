# Feature Specification: Cancelamento de Pedido com Reentrada de Estoque

**Feature Branch**: `002-revisao-e-reentrada-de-estoque`

**Created**: 2026-07-18

**Status**: Draft

**Input**: User description: "Cancelar um pedido hoje não devolve o estoque decrementado no checkout. Precisamos que, dependendo do motivo e do status do pedido, o estoque possa ser devolvido: fraude nunca devolve; desistência de pedido já enviado só devolve depois que o produto reentrar fisicamente no sistema (confirmado por um ADMIN); pedidos ainda não enviados devolvem estoque automaticamente ao serem cancelados, independentemente do motivo." (consolidado a partir da entrevista de produto conduzida nesta sessão — ver histórico da conversa e `FEATURES/REVISAO-E-REENTRADA-DE-ESTOQUE/spec.md` para o registro original das clarificações).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Cancelamento antes do envio devolve o estoque automaticamente (Priority: P1)

Um cliente ou administrador cancela um pedido que ainda não foi enviado (status `PENDING` ou `PAID`, produto nunca saiu do depósito). O sistema devolve automaticamente a quantidade de cada item ao estoque do produto correspondente, sem exigir nenhuma ação manual adicional.

**Why this priority**: É o cenário mais comum de cancelamento — a maioria acontece antes do envio — e resolve sozinho o problema central que motivou esta feature: hoje nenhum cancelamento devolve estoque, então todo pedido cancelado "trava" itens que nunca saíram do depósito. Entregar só esta story já elimina a maior fonte de perda de estoque por cancelamento.

**Independent Test**: Criar um pedido, cancelá-lo antes de qualquer transição para `SHIPPED`, e verificar que o `stock` do produto voltou ao valor anterior ao checkout. Não depende de nenhuma outra story (não precisa de marcação de envio nem de restock manual).

**Acceptance Scenarios**:

1. **Given** um pedido com status `PAID` cujo produto tem estoque 3 (após decremento de 2 unidades no checkout), **When** o cliente dono do pedido cancela com motivo `CUSTOMER_REQUEST`, **Then** o pedido passa para `CANCELED` e o estoque do produto volta a 5.
2. **Given** um pedido com status `PENDING`, **When** um `ADMIN` cancela o pedido com motivo `FRAUD`, **Then** o estoque é devolvido automaticamente do mesmo jeito — o motivo não muda o comportamento antes do envio.

---

### User Story 2 - ADMIN marca pedido como enviado e como entregue (Priority: P2)

Um `ADMIN` marca um pedido pago como `SHIPPED` e, posteriormente, como `DELIVERED`, registrando que o produto efetivamente saiu do depósito.

**Why this priority**: Sem essa capacidade, o sistema não tem como saber se um produto ainda está no depósito — e é exatamente essa informação que decide se o estoque volta automaticamente (US1) ou fica pendente de confirmação manual (US3/US4). É pré-condição de infraestrutura para o restante da feature, mas também tem valor isolado: dá visibilidade do status logístico do pedido, hoje inexistente.

**Independent Test**: Criar um pedido `PAID`, marcá-lo como `SHIPPED` e depois `DELIVERED`, e verificar que cada transição só é aceita a partir do status anterior correto. Não depende de nenhum cancelamento acontecer.

**Acceptance Scenarios**:

1. **Given** um pedido com status `PAID`, **When** um `ADMIN` marca o pedido como enviado, **Then** o pedido passa para `SHIPPED`.
2. **Given** um pedido com status `SHIPPED`, **When** um `ADMIN` marca o pedido como entregue, **Then** o pedido passa para `DELIVERED`.
3. **Given** um pedido com status `PENDING` (ainda não pago), **When** um `ADMIN` tenta marcá-lo como enviado, **Then** o sistema rejeita a transição.

---

### User Story 3 - Cliente cancela pedido já enviado e ADMIN confirma a reentrada física do estoque (Priority: P2)

Um cliente cancela um pedido já `SHIPPED` ou `DELIVERED` por desistência (`CUSTOMER_REQUEST`). O pedido fica marcado como cancelado, mas o estoque só volta quando um `ADMIN` confirma manualmente que o produto físico retornou.

**Why this priority**: Cobre a devolução pós-entrega, operacionalmente mais delicada por depender de um evento físico fora do sistema — mas sem esta story, toda devolução pós-envio vira perda de estoque permanente mesmo quando o produto volta fisicamente. É a segunda maior fonte de valor depois da US1.

**Independent Test**: Com um pedido em `DELIVERED` (via US2), cancelar com `CUSTOMER_REQUEST` e verificar que o estoque não muda imediatamente; em seguida, chamar a ação de restock manual como `ADMIN` e verificar que o estoque só então é incrementado. Depende de US2 existir para colocar o pedido em `DELIVERED`.

**Acceptance Scenarios**:

1. **Given** um pedido `DELIVERED` com 1 unidade de um produto, **When** o cliente cancela com motivo `CUSTOMER_REQUEST`, **Then** o pedido vira `CANCELED` e o estoque do produto permanece inalterado.
2. **Given** o pedido do cenário anterior já `CANCELED` e ainda não restockado, **When** um `ADMIN` confirma a reentrada de estoque para esse pedido, **Then** o estoque do produto é incrementado em 1 unidade.
3. **Given** um pedido já restockado, **When** um `ADMIN` tenta confirmar a reentrada novamente para o mesmo pedido, **Then** o sistema rejeita a ação (não incrementa o estoque duas vezes).
4. **Given** um pedido `DELIVERED`, **When** um usuário que não é `ADMIN` nem o dono do pedido tenta cancelá-lo, **Then** o sistema rejeita com erro de autorização.

---

### User Story 4 - Cancelamento por fraude após o envio nunca libera estoque automaticamente (Priority: P3)

Um `ADMIN` cancela um pedido já `SHIPPED`/`DELIVERED` com motivo `FRAUD`. O estoque não é devolvido — nem automaticamente, nem pela ação de restock manual da US3.

**Why this priority**: É uma regra de proteção contra perda por fraude, não um fluxo de uso frequente — mas precisa existir para que a facilidade dada pela US3 não vire uma porta para reabastecer estoque de pedidos fraudulentos sem revisão. Prioridade mais baixa porque só faz sentido com as outras três stories já implementadas.

**Independent Test**: Com um pedido em `SHIPPED`/`DELIVERED`, cancelar com motivo `FRAUD` e tentar a mesma ação de restock manual da US3 — verificar que ela é rejeitada especificamente por causa do motivo, mesmo com o pedido `CANCELED`.

**Acceptance Scenarios**:

1. **Given** um pedido `SHIPPED`, **When** um `ADMIN` cancela com motivo `FRAUD`, **Then** o pedido vira `CANCELED` e o estoque permanece inalterado.
2. **Given** o pedido do cenário anterior, **When** um `ADMIN` tenta confirmar a reentrada de estoque para esse pedido, **Then** o sistema rejeita a ação porque o motivo de cancelamento é `FRAUD`.

---

### Edge Cases

- O que acontece ao tentar cancelar um pedido que já está `CANCELED`? Rejeitado com erro (não é idempotente — o motivo pode divergir entre tentativas).
- Como o sistema lida com uma tentativa de marcar um pedido como `DELIVERED` pulando `SHIPPED` (direto de `PAID` ou `PENDING`)? Rejeitada; a ordem `PAID → SHIPPED → DELIVERED` é obrigatória.
- O que acontece se o motivo de cancelamento for `OTHER` num pedido pós-envio? Elegível a restock manual, tratado como `CUSTOMER_REQUEST` para efeito de estorno.
- O prazo/janela máxima para cancelamento pós-entrega de um pedido é de sete dias.
- O restock é sempre do pedido inteiro.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O sistema MUST suportar os status de pedido `PENDING`, `PAID`, `SHIPPED`, `DELIVERED`, `CANCELED`.
- **FR-002**: O sistema MUST registrar um motivo de cancelamento (`CancelReason`) sempre que um pedido for cancelado, dentre `CUSTOMER_REQUEST`, `FRAUD`, `OTHER`.
- **FR-003**: Usuários autenticados MUST poder cancelar apenas os próprios pedidos, e apenas com motivo `CUSTOMER_REQUEST`.
- **FR-004**: Usuários com papel `ADMIN` MUST poder cancelar qualquer pedido, com qualquer motivo do conjunto definido em FR-002.
- **FR-005**: Ao cancelar um pedido cujo status é `PENDING` ou `PAID`, o sistema MUST devolver automaticamente a quantidade de cada item ao estoque do produto correspondente, independentemente do motivo informado.
- **FR-006**: Ao cancelar um pedido cujo status é `SHIPPED` ou `DELIVERED` com motivo `CUSTOMER_REQUEST` ou `OTHER`, o sistema MUST marcar o pedido como pendente de reentrada de estoque, sem alterar o estoque automaticamente.
- **FR-007**: Ao cancelar um pedido cujo status é `SHIPPED` ou `DELIVERED` com motivo `FRAUD`, o sistema MUST NOT permitir devolução de estoque em nenhum momento, nem automática nem manual.
- **FR-008**: O sistema MUST expor uma ação restrita a `ADMIN` para confirmar a reentrada física de estoque de um pedido cancelado elegível (FR-006), incrementando o estoque dos produtos correspondentes somente nesse momento.
- **FR-009**: A ação de restock (FR-008) MUST ser rejeitada se o pedido não estiver `CANCELED`, se o motivo de cancelamento for `FRAUD`, ou se o pedido já tiver sido restockado anteriormente.
- **FR-010**: O sistema MUST rejeitar qualquer tentativa de cancelar um pedido que já está `CANCELED` (não é uma operação idempotente).
- **FR-011**: O sistema MUST expor ações restritas a `ADMIN` para marcar um pedido como `SHIPPED` (somente a partir de `PAID`) e como `DELIVERED` (somente a partir de `SHIPPED`), rejeitando qualquer transição fora dessa ordem.

### Key Entities *(include if feature involves data)*

- **Order**: entidade já existente; passa a carregar o motivo do cancelamento e um indicador de que o estoque já foi reintegrado (restockado), além do status ampliado.
- **CancelReason**: novo conceito — classifica por que um pedido foi cancelado (`CUSTOMER_REQUEST`, `FRAUD`, `OTHER`), determinando se e quando o estoque pode ser devolvido.
- **Product**: entidade já existente; é o alvo do incremento de estoque, seja automático (FR-005) seja manual (FR-008) — nenhuma mudança em seus atributos além do valor de estoque em si.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% dos pedidos cancelados antes do envio (status `PENDING` ou `PAID`) têm o estoque devolvido automaticamente, sem qualquer ação manual adicional.
- **SC-002**: 0% dos pedidos cancelados com motivo `FRAUD` após o envio têm o estoque liberado — nem automática, nem manualmente — em qualquer momento após o cancelamento.
- **SC-003**: Todo pedido cancelado após o envio por motivo diferente de `FRAUD` permanece identificável como "pendente de reentrada" até que um `ADMIN` confirme a devolução — nenhum estoque é perdido silenciosamente nem devolvido sem confirmação explícita.
- **SC-004**: Nenhuma sequência de chamadas à ação de restock (incluindo tentativas repetidas sobre o mesmo pedido) resulta em incremento de estoque maior que a quantidade original comprada naquele pedido.

## Assumptions

- O papel `ADMIN` já existe no sistema, e as ações restritas desta feature reaproveitam o mesmo mecanismo de autorização já usado em `products`/`categories`.
- Não há integração real de logística nesta versão; as transições `SHIPPED`/`DELIVERED` são acionadas manualmente por um `ADMIN` dentro do próprio sistema, não por um webhook de transportadora.
- O restock é sempre do pedido inteiro (todos os itens de uma vez), não item a item — restock parcial fica fora do escopo desta versão (ver Edge Cases).
- Não há prazo/janela máxima para solicitar cancelamento pós-entrega nesta versão.
- Pagamento continua sendo um stub, sem gateway real — decisão já tomada anteriormente e independente desta feature.
- A decisão sobre aplicar `tenantId` de fato nas queries permanece em aberto e não afeta o comportamento descrito aqui; todos os pedidos e produtos hoje pertencem ao mesmo tenant `"default"`.
