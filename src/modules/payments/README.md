# Módulo: payments

## Objetivo
Representar e gerenciar o ciclo de vida de pagamento de um pedido.

## Responsabilidade Principal
Criar, confirmar e cancelar pagamentos (stub — sem integração real com gateway externo).

## Funcionalidade

| Endpoint | Método HTTP | Autenticação | Descrição |
|---|---|---|---|
| `/api/v1/payments` | POST | Sim | Cria (ou recupera, se já existir) um `Payment` para um `orderId` — idempotente por natureza (retorna o existente em vez de duplicar). |
| `/api/v1/payments/:id/confirm` | POST | Sim | Exige header `Idempotency-Key`; marca `Payment.status = PAID` e `Order.status = PAID` na mesma transação. Se já `PAID`, retorna o pagamento sem reprocessar. |
| `/api/v1/payments/:id/cancel` | POST | Sim | Marca `Payment.status = CANCELED` e `Order.status = CANCELED` na mesma transação. |

## Principais Módulos Acoplados
- `config/database.js` (Prisma) — usado tanto via `paymentRepository.js` quanto **diretamente no `paymentService.js`** (`prisma.$transaction`) para atualizar `Order`, o que cruza a fronteira do domínio `orders` sem passar por `orderRepository`/`orderService`.
- `middlewares/authMiddleware.js` — todas as rotas protegidas.
- `config/logger.js` — log de "evento" simulado (`order.paid`).

## Bugs e Débitos Técnicos Identificados
- **Acesso direto ao Prisma para atualizar `Order`** dentro de `paymentService` — o próprio comentário do código admite que é "para simplificar a transaction", mas isso quebra a separação de responsabilidades entre os módulos `payments` e `orders`.
- **`Idempotency-Key` exigida mas nunca persistida/checada de fato** — a idempotência real hoje só funciona porque o status `PAID` é checado antes de reprocessar; duas chaves diferentes no mesmo pagamento `PAID` produziriam o mesmo resultado sem qualquer registro de auditoria da chave usada.
- **Cancelamento não devolve estoque** — nenhuma lógica de estorno de `Product.stock` foi encontrada em `cancelPayment`.
- Sem integração real com gateway de pagamento — campo `externalId` existe no schema mas nunca é preenchido em nenhum fluxo do código.

## Arquivos Críticos
- `paymentService.js` — concentra a transação cross-domain (`payment` + `order`).
- `paymentRepository.js` — CRUD básico de pagamento.

## Pontos de Entrada e Saída
- **Entrada**: `POST /api/v1/payments`, `POST /api/v1/payments/:id/confirm`, `POST /api/v1/payments/:id/cancel` (todas autenticadas).
- **Saída**: `{ data: payment }`; efeito colateral de atualização de `Order.status`.
