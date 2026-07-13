# Módulo: categories

## Objetivo
Gerenciar categorias de produtos, incluindo hierarquia pai/filho.

## Responsabilidade Principal
CRUD de categorias, com leitura pública e escrita restrita a administradores.

## Funcionalidade

| Endpoint | Método HTTP | Autenticação | Descrição |
|---|---|---|---|
| `/api/v1/categories` | GET | Não | Lista todas as categorias com filhos de 1º nível (`include: { children: true }`). |
| `/api/v1/categories/:id` | GET | Não | Retorna o detalhe de uma categoria (com filhos de 1º nível). |
| `/api/v1/categories` | POST | Sim + `ADMIN` | Cria uma nova categoria. |
| `/api/v1/categories/:id` | PUT | Sim + `ADMIN` | Atualiza uma categoria existente. |
| `/api/v1/categories/:id` | DELETE | Sim + `ADMIN` | Remove uma categoria; bloqueado (`409 CONFLICT`) se houver produtos associados (constraint de FK do Postgres, capturada via código de erro Prisma `P2003`). |

## Principais Módulos Acoplados
- `config/database.js` (Prisma) via `categoryRepository.js`.
- `middlewares/authMiddleware.js` — aplicado localmente na rota (`router.use(authMiddleware)` apenas para as rotas de escrita).
- `utils/AppError.js`.

## Bugs e Débitos Técnicos Identificados
- Função `adminOnly` **duplicada** de forma idêntica em `categoryRoutes.js` e em `products/productRoutes.js` — deveria ser um middleware compartilhado (`src/middlewares/requireRole.js`).
- Hierarquia de categorias carrega apenas 1 nível de `children` (sem recursão) — limitação assumida no próprio comentário do código-fonte.
- Nenhuma validação de payload (`express-validator`) nas rotas de criação/atualização, diferente do módulo `auth`.

## Arquivos Críticos
- `categoryRoutes.js` — contém a lógica de autorização (`adminOnly`) inline.
- `categoryService.js` / `categoryRepository.js` — regra de negócio e acesso a dados.

## Pontos de Entrada e Saída
- **Entrada**: `GET /api/v1/categories`, `GET /api/v1/categories/:id` (públicas); `POST/PUT/DELETE /api/v1/categories[/:id]` (autenticadas + `ADMIN`).
- **Saída**: `{ data: category|category[] }`; `204` em delete.
