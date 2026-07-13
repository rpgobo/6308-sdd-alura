# Módulo: products

## Objetivo
Gerenciar o catálogo de produtos disponíveis para venda.

## Responsabilidade Principal
CRUD de produtos e listagem paginada/buscável com cache, com leitura pública e escrita restrita a administradores.

## Funcionalidade

| Endpoint | Método HTTP | Autenticação | Descrição |
|---|---|---|---|
| `/api/v1/products` | GET | Não | Listagem paginada (`page`, `limit`), com filtro por `categoryId` e busca textual (`search`, case-insensitive em nome/descrição). Resultado cacheado no Redis por 60s. |
| `/api/v1/products/:id` | GET | Não | Retorna o detalhe do produto (inclui categoria). |
| `/api/v1/products` | POST | Sim + `ADMIN` | Cria um novo produto; valida unicidade de SKU. |
| `/api/v1/products/:id` | PUT | Sim + `ADMIN` | Atualiza um produto existente; valida unicidade de SKU se alterado. |
| `/api/v1/products/:id` | DELETE | Sim + `ADMIN` | Remove um produto do catálogo. |

## Principais Módulos Acoplados
- `config/database.js` (Prisma) via `productRepository.js`.
- `config/redis.js` — cache de leitura (cache-aside) da listagem.
- `middlewares/authMiddleware.js` — aplicado localmente (`router.use(authMiddleware)` apenas para rotas de escrita).
- Consumido por `modules/cart` (validação de estoque/preço) e `modules/orders` (validação/recalculo no checkout) via `productRepository`, não via `productService`.

## Bugs e Débitos Técnicos Identificados
- **Cache não invalidado**: `createProduct`, `updateProduct` e `deleteProduct` não removem as chaves `products:list:*` do Redis. A listagem pode servir dados desatualizados (produto removido, preço antigo) por até 60s.
- Função `adminOnly` duplicada (ver módulo `categories`).
- Erros do Redis na leitura do cache são apenas logados com `console.error` (não com o logger Winston padrão do projeto) e engolidos silenciosamente — inconsistência de logging.

## Arquivos Críticos
- `productService.js` — lógica de cache-aside e regra de negócio (SKU único).
- `productRepository.js` — usado também por `cart` e `orders` para validação de estoque/preço.

## Pontos de Entrada e Saída
- **Entrada**: `GET /api/v1/products`, `GET /api/v1/products/:id` (públicas); `POST/PUT/DELETE` (autenticadas + `ADMIN`).
- **Saída**: `{ data, pagination }` na listagem; `{ data: product }` no detalhe/criação/atualização; `204` em delete.
