# Feature Specification: Revisão de Cancelamento e Reentrada de Estoque

**Feature Branch**: `[a definir]`
**Created**: 2026-07-12
**Status**: Draft
**Input**: Entrevista conduzida com o responsável pelo produto (Rafael), a partir da análise estática do sistema em `docs/ARQUITETURA.md` e `docs/FUNCIONAMENTO.md`, sobre o risco técnico #3 identificado: *"cancelar um pedido não devolve o estoque decrementado no checkout"*.

## Contexto

Hoje, `paymentService.cancelPayment` (`src/modules/payments/paymentService.js`) apenas marca `Payment.status = CANCELED` e `Order.status = CANCELED`. Não existe nenhuma lógica de devolução de estoque, nem endpoint de cancelamento no nível de `Order`, nem qualquer noção de que um pedido foi fisicamente enviado ao cliente. `OrderStatus` hoje é `PENDING | PAID | CANCELED` (`prisma/schema.prisma`).

O objetivo desta feature é: introduzir a noção de que um pedido pode já ter saído fisicamente do depósito (`SHIPPED`/`DELIVERED`) e, com base nisso e no motivo do cancelamento, decidir automaticamente (ou exigir confirmação manual) se o estoque deve ser devolvido.

## Clarifications

### Sessão 2026-07-12

- Q: O modelo de pedido precisa evoluir para suportar status de envio, para viabilizar estorno de estoque? → A: Sim. Adicionar `SHIPPED` e `DELIVERED`. Sem `PROCESSING` nem `REFUNDED` por enquanto.
- Q: O motivo de cancelamento deve ser enum fixo ou texto livre? → A: Enum fixo, para permitir regra automática de estorno.
- Q: Reentrada de estoque pós-envio deve ser automática ou manual? → A: Manual, confirmada por um ADMIN (fluxo tipo "recebimento/devolução física").
- Q: Se o pedido é cancelado antes de `SHIPPED` (produto nunca saiu do depósito), o estoque volta automaticamente? → A: Sim, automático — não há necessidade de confirmação manual porque o item nunca saiu fisicamente.
- Q: O motivo `FRAUD` bloqueia devolução de estoque mesmo pré-envio? → A: Não. Pré-envio, qualquer motivo devolve estoque automaticamente, já que o item nunca saiu do depósito. A restrição de `FRAUD` só é relevante pós-envio.
- Q: Quem pode cancelar um pedido e definir o motivo? → A: Cliente pode cancelar o próprio pedido, mas somente com motivo `CUSTOMER_REQUEST`. `ADMIN` pode cancelar qualquer pedido, com qualquer motivo (inclusive `FRAUD`).
- Q: `tenantId` deveria ser aplicado de fato, ou removido? → A: Em aberto — **[NEEDS CLARIFICATION]**, adiado para decisão futura. Não afeta esta feature (nenhuma query nova aqui introduz filtro de tenant além do que já existe).
- Q: A falha de auto-promoção a `ADMIN` no registro deve ser corrigida agora? → A: Não é prioridade agora. **Fora de escopo desta feature**, mas registrado como risco de segurança existente (ver `docs/ARQUITETURA.md`, seção 7).
- Q: Notificações ao cliente / barramento de eventos deveriam ser implementados agora? → A: Não é prioridade agora. **Fora de escopo desta feature.**

### Sessão 2026-07-12 (continuação)

- Q: Lista final do enum `CancelReason` — inclui `OUT_OF_STOCK`? → A: Não. Mantém `CUSTOMER_REQUEST | FRAUD | OTHER`.
- Q: Pós-envio, o motivo `OTHER` é elegível a restock manual? → A: Sim, elegível — tratado como caso genérico não-fraudulento, igual a `CUSTOMER_REQUEST`. Só `FRAUD` nunca é elegível pós-envio.
- Q: `markShipped`/`markDelivered` entram no escopo desta feature? → A: Sim, incluir como endpoints simples `ADMIN`-only, sem integração real de logística.
- Q (resolvida por padrão técnico, não por decisão de produto): comportamento de cancelamento duplicado → Ver FR-009 abaixo. Adotado `409 CONFLICT`, por consistência de risco: diferente de `confirmPayment` (que já é idempotente por natureza — reconfirmar não muda nada), cancelar duas vezes pode vir com motivos diferentes, e aceitar a segunda chamada silenciosamente esconderia uma tentativa de trocar o motivo de um pedido já fechado.

## User Scenarios & Testing

### Cenário 1 — Cliente desiste de pedido ainda não enviado (auto-restock)
Cliente tem um pedido com status `PAID`. Ele cancela o próprio pedido com motivo `CUSTOMER_REQUEST`. O sistema marca `Order.status = CANCELED`, `Payment.status = CANCELED`, e devolve automaticamente a quantidade de cada item ao `stock` dos respectivos produtos, na mesma transação.

### Cenário 2 — Cliente desiste de pedido já entregue (restock manual pendente)
Cliente tem um pedido com status `DELIVERED`. Ele cancela com motivo `CUSTOMER_REQUEST`. O sistema marca `Order.status = CANCELED`, mas **não** altera o `stock` — o pedido fica marcado como "aguardando reentrada". Um `ADMIN` posteriormente confirma o recebimento físico do produto via endpoint de restock, e só então o `stock` é incrementado.

### Cenário 3 — ADMIN cancela por fraude, pedido ainda não enviado (auto-restock)
`ADMIN` cancela um pedido `PENDING`/`PAID` com motivo `FRAUD`. Como o produto nunca saiu do depósito, o estoque é devolvido automaticamente — o motivo `FRAUD` não impede a devolução nesse caso.

### Cenário 4 — ADMIN cancela por fraude, pedido já enviado (nunca restocka)
`ADMIN` cancela um pedido `SHIPPED`/`DELIVERED` com motivo `FRAUD`. O `stock` **não** é devolvido, e o pedido **não** fica elegível para o endpoint de restock manual (diferente dos cenários 2 e 2b) — a mercadoria é tratada como perda, sujeita a processo de investigação fora do sistema.

### Cenário 2b — ADMIN cancela por motivo OTHER, pedido já enviado (restock manual pendente)
`ADMIN` cancela um pedido `SHIPPED`/`DELIVERED` com motivo `OTHER`. Igual ao Cenário 2: o pedido fica marcado como "aguardando reentrada" e só é restockado após confirmação manual de um `ADMIN`.

### Cenário 10 — Marcar pedido como enviado/entregue
`ADMIN` chama o endpoint de transição de status (`ship`/`deliver`) de um pedido `PAID` → `SHIPPED`, e depois `SHIPPED` → `DELIVERED`. Transições fora de ordem (ex.: `PENDING → SHIPPED`, ou `DELIVERED → SHIPPED`) devem ser rejeitadas com `409 CONFLICT`.

### Cenário 5 — Cliente tenta cancelar pedido de outro usuário
Cliente autenticado tenta cancelar um pedido que não é dele. Requisição deve falhar com `403 FORBIDDEN`.

### Cenário 6 — Cliente tenta usar motivo diferente de CUSTOMER_REQUEST
Cliente autenticado (não-ADMIN) envia `reason: FRAUD` ao cancelar o próprio pedido. Requisição deve falhar com `403 FORBIDDEN` ou `400 INVALID_PAYLOAD` — cliente não pode se autodeclarar fraude nem qualquer outro motivo administrativo.

### Cenário 7 — Tentativa de restock manual por não-ADMIN
Usuário comum chama o endpoint de restock. Requisição deve falhar com `403 FORBIDDEN`.

### Cenário 8 — Restock manual duplicado
`ADMIN` chama o endpoint de restock duas vezes para o mesmo pedido. A segunda chamada deve ser idempotente (não incrementar o estoque duas vezes) ou retornar erro `409 CONFLICT` indicando que já foi restockado.

### Cenário 9 — Cancelamento de pedido já cancelado
Tentar cancelar um pedido que já está `CANCELED` DEVE falhar com `409 CONFLICT`, independentemente do motivo enviado na segunda tentativa (não é idempotente por design — ver justificativa na sessão de clarificação acima).

### Edge Cases
- O que acontece se `ADMIN` tentar cancelar um pedido que já está `DELIVERED` há muito tempo (sem prazo definido para janela de cancelamento)? — **[NEEDS CLARIFICATION]**, não há regra de prazo/janela de devolução mencionada.
- O que acontece com o restock parcial (ex.: de 3 itens do pedido, só 2 produtos voltaram fisicamente)? O desenho atual assume restock de pedido inteiro, não item a item — **[NEEDS CLARIFICATION]**.

## Requirements

### Functional Requirements

- **FR-001**: O sistema DEVE suportar os status de pedido `PENDING`, `PAID`, `SHIPPED`, `DELIVERED`, `CANCELED`.
- **FR-002**: O sistema DEVE registrar um motivo de cancelamento (`CancelReason`) sempre que um pedido for cancelado, a partir do conjunto fixo: `CUSTOMER_REQUEST`, `FRAUD`, `OTHER`.
- **FR-003**: Um cliente autenticado DEVE poder cancelar apenas os próprios pedidos, e apenas com motivo `CUSTOMER_REQUEST`.
- **FR-004**: Um `ADMIN` DEVE poder cancelar qualquer pedido, com qualquer motivo do enum.
- **FR-005**: Ao cancelar um pedido cujo status atual é `PENDING` ou `PAID` (produto ainda não enviado), o sistema DEVE devolver automaticamente a quantidade de cada `OrderItem` ao `stock` do respectivo `Product`, na mesma transação que atualiza `Order.status` e `Payment.status`, independentemente do motivo.
- **FR-006**: Ao cancelar um pedido cujo status atual é `SHIPPED` ou `DELIVERED` (produto já enviado):
  - Se o motivo for `CUSTOMER_REQUEST` ou `OTHER`, o sistema DEVE marcar o pedido como pendente de reentrada de estoque, sem alterar `stock` automaticamente.
  - Se o motivo for `FRAUD`, o sistema NÃO DEVE permitir devolução de estoque em nenhum momento (nem automática, nem manual) através desta feature.
- **FR-007**: O sistema DEVE expor uma ação restrita a `ADMIN` para confirmar a reentrada física do produto no estoque de um pedido pendente de restock, incrementando o `stock` dos produtos correspondentes somente nesse momento.
- **FR-008**: A ação de restock manual (FR-007) DEVE ser rejeitada se o pedido tiver motivo `FRAUD`, ou se já tiver sido restockado anteriormente.
- **FR-009**: O sistema DEVE impedir que um pedido seja cancelado mais de uma vez — tentativa de cancelar um pedido já `CANCELED` DEVE retornar `409 CONFLICT` (não é idempotente; ver Cenário 9 e justificativa na sessão de clarificação).
- **FR-010**: O sistema DEVE expor ações restritas a `ADMIN` para marcar um pedido como `SHIPPED` (a partir de `PAID`) e como `DELIVERED` (a partir de `SHIPPED`), sem integração real de logística — apenas transição manual de status. Transições fora de ordem DEVEM ser rejeitadas com `409 CONFLICT`.

### Key Entities

- **Order**: ganha necessidade de carregar, além do `status` já existente, o motivo de cancelamento e um indicador de se já foi restockado (ex.: `cancelReason`, `restockedAt`).
- **CancelReason** *(novo enum)*: `CUSTOMER_REQUEST`, `FRAUD`, `OTHER`.
- **OrderStatus** *(enum existente, ampliado)*: `PENDING`, `PAID`, `SHIPPED`, `DELIVERED`, `CANCELED`.
- **Product**: `stock` é o alvo do incremento, seja automático (FR-005) seja manual (FR-007) — nenhuma mudança de schema no Product, apenas na regra de quem escreve nele.

## Fora de Escopo

- Correção do bug de auto-promoção a `ADMIN` no registro (`docs/ARQUITETURA.md`, risco #3 relacionado a senha — não confundir com este documento).
- Aplicação real de `tenantId` nas queries ou remoção do campo.
- Notificações ao cliente e barramento de eventos real.
- Integração com gateway de pagamento real (pagamento continua como stub).
- Refresh token / logout.
- Restock parcial (item a item) de um mesmo pedido.
- Janela de tempo/prazo máximo para solicitar cancelamento pós-entrega.

## Review & Acceptance Checklist

- [x] Decisões de negócio centrais validadas com o responsável pelo produto (via entrevista).
- [x] Lista final do enum `CancelReason` confirmada: `CUSTOMER_REQUEST | FRAUD | OTHER`.
- [x] Regra de acionamento de `SHIPPED`/`DELIVERED` confirmada: endpoints `ADMIN`-only fazem parte desta feature.
- [x] Comportamento de cancelamento duplicado confirmado: `409 CONFLICT`, não idempotente.
- [x] Regra para motivo `OTHER` em restock pós-envio confirmada: elegível, igual a `CUSTOMER_REQUEST`.
- [ ] Prazo/janela máxima para cancelamento pós-entrega (edge case ainda em aberto, não bloqueia início da implementação).
- [ ] Restock parcial item a item (edge case ainda em aberto, não bloqueia início da implementação — fora de escopo assumido por ora).
