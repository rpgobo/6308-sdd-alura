# Implementation Plan: Revisão de Cancelamento e Reentrada de Estoque

**Spec**: [./spec.md](./spec.md)
**Created**: 2026-07-12
**Status**: Draft — depende das clarificações em aberto no spec.md antes de iniciar a implementação.

## Technical Context

- **Stack**: Node.js 20 / Express 5, Prisma 7 (`@prisma/adapter-pg`) + PostgreSQL 15, Redis 7 (carrinho/cache — não afetado por esta feature).
- **Arquitetura**: monólito modular em camadas `routes → controller → service → repository` (ver `docs/ARQUITETURA.md`). Módulos afetados: `src/modules/orders`, `src/modules/payments`, `src/modules/products` (repository, apenas leitura de `stock`).
- **Padrão de transação**: `prisma.$transaction`, já usado em `orderRepository.createOrderTransaction` e `paymentService.confirmPayment`/`cancelPayment`.
- **Convenção de erro**: `AppError(message, statusCode, code)` + `errorHandler` central, resposta `{ error: { code, message, details } }`.

## Resumo da Mudança

1. Ampliar o schema Prisma: `OrderStatus` ganha `SHIPPED`/`DELIVERED`; novo enum `CancelReason`; `Order` ganha campos `cancelReason` e `restockedAt`.
2. Mover a responsabilidade de cancelamento de `paymentService.cancelPayment` para um novo `orderService.cancelOrder`, que decide a devolução automática de estoque conforme o status do pedido.
3. Criar endpoint de restock manual, restrito a `ADMIN`.
4. Criar (ou confirmar escopo de) endpoints para marcar `SHIPPED`/`DELIVERED`.

## Phase 0 — Schema (Prisma)

Arquivo: `prisma/schema.prisma`

```prisma
enum OrderStatus {
  PENDING
  PAID
  SHIPPED
  DELIVERED
  CANCELED
}

enum CancelReason {
  CUSTOMER_REQUEST
  FRAUD
  OTHER
}

model Order {
  // ...campos existentes
  cancelReason  CancelReason?
  restockedAt   DateTime?
  // canceledAt pode reaproveitar updatedAt, ou adicionar campo dedicado se auditoria exigir
}
```

- Gerar migration: `npx prisma migrate dev --name order_status_cancel_reason`.
- **Risco de migration**: `OrderStatus` é um enum Postgres — adicionar valores é uma operação aditiva segura (`ALTER TYPE ... ADD VALUE`), não deve exigir downtime. Confirmar que nenhum código atual faz `switch`/validação exaustiva sobre os 3 valores antigos de forma que quebre com os 2 novos (revisar `orderController`, `paymentController`, `orderRepository`, `paymentRepository`).

## Phase 1 — Regras de Negócio (services)

### `src/modules/orders/orderService.js`

Novo método `cancelOrder(orderId, actor, reason)`:

```
1. Buscar order por id (via orderRepository, incluir items).
2. Se não encontrado → 404 RESOURCE_NOT_FOUND.
3. Autorização:
   - Se actor.role !== 'ADMIN' e order.userId !== actor.id → 403 FORBIDDEN.
   - Se actor.role !== 'ADMIN' e reason !== 'CUSTOMER_REQUEST' → 403 FORBIDDEN.
4. Se order.status === 'CANCELED' → 409 CONFLICT ("pedido já cancelado"). Não é idempotente (ver spec.md, Cenário 9 e FR-009).
5. Transação:
   a. Se order.status IN ('PENDING', 'PAID'):
        - incrementar stock de cada product pela quantity do respectivo OrderItem
        - order.status = CANCELED, cancelReason = reason, restockedAt = now() (já "restockado" por ser automático)
   b. Se order.status IN ('SHIPPED', 'DELIVERED'):
        - order.status = CANCELED, cancelReason = reason
        - restockedAt permanece null (pendente), EXCETO se reason === 'FRAUD', que nunca será elegível
   c. Atualizar Payment.status = CANCELED (mover a lógica hoje em paymentService.cancelPayment para cá, ou orderService chama paymentRepository)
6. logger.info (evento simulado order.canceled, mantendo o padrão já usado no projeto)
```

Novo método `restockOrder(orderId, actor)`:

```
1. Apenas ADMIN (validado no controller/middleware).
2. Buscar order.
3. Se order.status !== 'CANCELED' → 409 CONFLICT.
4. Se order.cancelReason === 'FRAUD' → 403 FORBIDDEN ("motivo não elegível para restock"). CUSTOMER_REQUEST e OTHER são elegíveis.
5. Se order.restockedAt !== null → 409 CONFLICT ("já restockado").
6. Transação: incrementar stock de cada product pela quantity de cada OrderItem; setar restockedAt = now().
```

Novos métodos `markShipped(orderId, actor)` / `markDelivered(orderId, actor)` — confirmados no escopo desta feature (FR-010). Endpoints simples restritos a `ADMIN`, validando transição de estado:
- `markShipped`: só permitido se `order.status === 'PAID'`; senão `409 CONFLICT`. Seta `order.status = 'SHIPPED'`.
- `markDelivered`: só permitido se `order.status === 'SHIPPED'`; senão `409 CONFLICT`. Seta `order.status = 'DELIVERED'`.
- Sem lógica de estoque nessas duas ações — servem apenas para que `cancelOrder` saiba diferenciar pré-envio de pós-envio.

### `src/modules/payments/paymentService.js`

- `cancelPayment` deixa de conter a lógica de cancelamento de pedido. Duas opções (decidir na implementação):
  - (a) Remover `POST /payments/:id/cancel` e concentrar tudo em `POST /orders/:id/cancel`.
  - (b) Manter o endpoint por compatibilidade, mas fazê-lo delegar para `orderService.cancelOrder(payment.orderId, actor, reason)`.
  - Recomendação: (a), pois cancelamento é uma decisão de nível de `Order`, não de `Payment` — reduz o acoplamento cross-module já sinalizado em `docs/ARQUITETURA.md` (seção 8, `paymentService` → `prisma` diretamente).

### `src/modules/orders/orderRepository.js`

- Adicionar métodos: `findById(id)` (hoje só existe `findManyByUser`), `updateStatus(id, data, tx?)`, e um helper de incremento de estoque em lote reaproveitável tanto por `cancelOrder` quanto por `restockOrder` (evitar duplicar o loop já visto em `createOrderTransaction`).
- Aproveitar para corrigir, na mesma transação, o risco técnico já mapeado (`ARQUITETURA.md`, risco #4): usar `updateMany({ where: { id, stock: { gte: ... } } })` também no decremento existente, já que este código será tocado de qualquer forma.

## Phase 2 — API / Rotas

`src/modules/orders/orderRoutes.js` (autenticado, já tem `authMiddleware` global no `router.use`):

```
POST   /api/v1/orders/:id/cancel     { reason }        → cliente dono OU ADMIN
POST   /api/v1/orders/:id/restock                       → ADMIN only
POST   /api/v1/orders/:id/ship                          → ADMIN only
POST   /api/v1/orders/:id/deliver                        → ADMIN only
```

- Reaproveitar o middleware `adminOnly` — hoje duplicado em `categoryRoutes.js`/`productRoutes.js` (ver `ARQUITETURA.md`, diretriz #1). Esta feature é uma boa oportunidade para finalmente extrair `requireRole(role)` em `src/middlewares`, já que vamos precisar dele aqui também.
- Adicionar validação de payload (`express-validator`) para o campo `reason` do cancelamento, restringindo aos valores do enum — módulo `orders` hoje não tem nenhum validator (`ARQUITETURA.md` recomenda estender `express-validator` além de `auth`).

`src/modules/payments/paymentRoutes.js`:
- Remover ou redirecionar a rota de cancelamento, conforme decisão da Phase 1.

## Phase 3 — Testes

Projeto hoje não tem suíte de testes executável (`npm test` falha propositalmente, ver `ARQUITETURA.md` risco #8). Esta feature não deve depender de corrigir isso, mas os cenários do `spec.md` (1 a 9) são o roteiro natural de testes unitários de `orderService` quando a suíte for retomada — vale ao menos escrever os testes junto com a implementação desta feature, mesmo que o restante do projeto ainda não tenha cobertura.

## Riscos e Pontos de Atenção

- **Concorrência**: `cancelOrder` e `restockOrder` escrevem em `Product.stock` — devem usar a mesma técnica transacional/atômica recomendada para corrigir o risco #4 do `ARQUITETURA.md`, para não reintroduzir uma condição de corrida nova.
- **Migração de dados existentes**: pedidos já `CANCELED` antes desta feature não terão `cancelReason` preenchido (campo deve ser opcional/nullable) — não há como retroagir o motivo real.
- **Quebra de contrato**: se a rota `POST /payments/:id/cancel` for removida (opção "a" da Phase 1), qualquer cliente/consumidor externo que já a use precisa ser avisado — checar `postman.json` na raiz do projeto, que documenta as rotas atualmente usadas para teste manual.

## Itens que Bloqueiam o Início da Implementação

Todas as decisões que bloqueavam o início foram resolvidas em 2026-07-12 (ver "Clarifications" em `spec.md`, sessão de continuação, e o checklist marcado). Restam apenas dois edge cases não bloqueantes, a esclarecer durante a implementação se surgirem na prática:
1. Prazo/janela máxima para cancelamento pós-entrega (não há regra definida — hoje não há limite).
2. Restock parcial item a item — fora de escopo assumido; restock é sempre do pedido inteiro.
