# Módulo: orders

## Objetivo
Converter o carrinho de compras em um pedido persistido, com controle transacional de estoque.

## Responsabilidade Principal
Checkout (criação de pedido) e listagem de pedidos do usuário autenticado.

## Funcionalidade

| Endpoint | Método HTTP | Autenticação | Descrição |
|---|---|---|---|
| `/api/v1/orders` | GET | Sim | Lista pedidos do usuário autenticado (`req.user.sub`), com itens e pagamento incluídos, ordenados por data decrescente. |
| `/api/v1/orders` | POST | Sim | Executa checkout: lê o carrinho, revalida cada item contra o catálogo atual (existência, estoque, status `ACTIVE`), recalcula preços pelo valor atual do produto, cria `Order` + `OrderItem`s + `Payment` inicial em uma transação, decrementa estoque e limpa o carrinho no Redis. |

## Principais Módulos Acoplados
- `modules/cart/cartService.js` — leitura do carrinho para checkout.
- `modules/products/productRepository.js` — validação de estoque/preço/status no momento do checkout.
- `config/database.js` (Prisma `$transaction`) via `orderRepository.js`.
- `config/redis.js` — **importado de forma tardia (inline) dentro de `orderService.checkout`**, fora do padrão do restante do projeto, para limpar o carrinho.
- `config/logger.js` — log de falhas de checkout e "eventos" simulados.
- `middlewares/authMiddleware.js` — todas as rotas protegidas (`router.use(authMiddleware)`).

## Bugs e Débitos Técnicos Identificados
- **Condição de corrida no controle de estoque**: `orderRepository.createOrderTransaction` decrementa estoque e só depois verifica se ficou negativo (não usa `where: { stock: { gte: quantity } }` no update), risco reconhecido nos próprios comentários do código.
- `require('../../config/redis')` feito dentro da função `checkout`, e não no topo do arquivo como em todo o resto do projeto.
- "Emissão de evento" (`order.created`) é apenas um `logger.info`, sem integração real com fila/broker.
- Nenhuma reversão de estoque implementada aqui (a lógica de cancelamento de estoque, se existir, teria que estar em `payments`, mas não está — ver módulo `payments`).

## Arquivos Críticos
- `orderService.js` — orquestra carrinho, catálogo e persistência; contém a maior parte da regra de negócio crítica do fluxo de compra.
- `orderRepository.js` — contém a transação de decremento de estoque + criação de pedido/pagamento.

## Pontos de Entrada e Saída
- **Entrada**: `GET /api/v1/orders`, `POST /api/v1/orders` (ambas autenticadas).
- **Saída**: `{ data: order[] }` na listagem; `{ data: order, message }` no checkout (`201`); efeitos colaterais: decremento de estoque, criação de `Payment`, limpeza do carrinho Redis.
