# Módulo: cart

## Objetivo
Gerenciar o carrinho de compras do usuário autenticado antes do checkout.

## Responsabilidade Principal
Adicionar, remover e consultar itens do carrinho, validando estoque em tempo real contra o catálogo.

## Funcionalidade

| Endpoint | Método HTTP | Autenticação | Descrição |
|---|---|---|---|
| `/api/v1/cart` | GET | Sim (aplicada em `server.js`) | Retorna o carrinho do usuário autenticado (ou `{ items: [], total: 0 }` se inexistente). |
| `/api/v1/cart/items` | POST | Sim (aplicada em `server.js`) | Adiciona item ao carrinho, validando existência do produto e estoque suficiente (considerando quantidade já presente). |
| `/api/v1/cart/items/:itemId` | DELETE | Sim (aplicada em `server.js`) | Remove item do carrinho e recalcula o total. |

## Principais Módulos Acoplados
- `config/redis.js` — armazenamento primário do carrinho (`cart:<tenantId>:<userId>`, TTL 30 dias). **Não há fallback/persistência em Postgres.**
- `config/database.js` (Prisma) — consulta direta ao `Product` para validar estoque (sem passar por `productRepository`).
- `modules/orders/orderService.js` (dependente, não dependência) — o checkout usa `cartService.getCart` e limpa o carrinho ao final.
- `middlewares/authMiddleware.js` — aplicado **no `server.js`**, não neste módulo (`cartRoutes.js` não importa o middleware; a proteção acontece via `app.use('/api/v1/cart', authMiddleware, cartRoutes)`).

## Bugs e Débitos Técnicos Identificados
- `cartController` usa fallback `req.query.userId` quando não há `req.user` — resquício de código anterior à implementação do `authMiddleware`; hoje inalcançável em produção (rota sempre autenticada), mas é código morto/confuso.
- Formato de erro do controller (`res.status(400).json({ error: 'UserId required' })`) foge do padrão `{ error: { code, message } }` usado no resto da API.
- Não existe módulo `cartRepository` — acesso a dados feito diretamente no service.
- Nenhum mecanismo de expiração "viva" de preço: item guarda o preço do momento da adição, sem revalidação até o checkout.

## Arquivos Críticos
- `cartService.js` — toda a lógica de negócio e acesso a Redis/Prisma do carrinho.

## Pontos de Entrada e Saída
- **Entrada**: `GET /api/v1/cart`, `POST /api/v1/cart/items`, `DELETE /api/v1/cart/items/:itemId` (todas autenticadas via middleware aplicado em `server.js`).
- **Saída**: `{ data: { items, total } }`; efeito colateral de escrita/expiração de chave no Redis.
