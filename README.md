# API E-commerce Node.js

API RESTful modular construída com Node.js, Express, Prisma (PostgreSQL) e Redis. Todo sistema roda em docker para mantermos consistência de ambiente.

## Pré-requisitos

- Node.js LTS (v18+)
- Docker e Docker Compose

## Configuração

### 1. Instalar Dependências

```bash
npm install
```

### 2. Configurar Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
# Database
DATABASE_URL=postgresql://admin:admin123@localhost:5432/api_ecommerce

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# JWT
JWT_ACCESS_SECRET=seu-secret-super-seguro-min-32-chars
JWT_ACCESS_EXPIRATION=15m
JWT_REFRESH_SECRET=seu-secret-refresh-super-seguro
JWT_REFRESH_EXPIRATION=7d

# Application
NODE_ENV=development
PORT=3000
```

## Rodando o Projeto

Existem dois fluxos possíveis — não misture os dois ao mesmo tempo, pois ambos tentam ocupar a porta definida em `PORT`.

### Opção A — Tudo via Docker (API incluída)

```bash
docker compose up -d
```

Sobe os 3 serviços (`postgres`, `redis`, `api`). O container da API aguarda o healthcheck do Postgres/Redis e executa `prisma generate && prisma migrate deploy` automaticamente antes de iniciar — não é necessário rodar `npm run migrate` manualmente nesse fluxo.

### Opção B — Infra via Docker + API local (hot reload)

```bash
docker compose up -d postgres redis
npm run migrate
npm run dev
```

Sobe apenas `postgres` e `redis` no Docker; a API roda localmente via `nodemon`, aplicando as migrações manualmente com `npm run migrate` (`prisma migrate dev`).

## Estrutura

- **src/modules**: Contém a lógica de negócio dividida por domínio (`auth`, `cart`, `products`, `categories`, `orders`, `payments`, `users`). Cada módulo tem seu próprio `README.md` detalhando endpoints, acoplamentos e débitos técnicos conhecidos.
- **src/config**: Configurações de DB, Redis, Logger (ver `src/config/README.md`).
- **src/middlewares**: Middlewares globais (Erro, Auth, Logging) (ver `src/middlewares/README.md`).
- **src/utils**: Utilitários compartilhados — `AppError` e geração/verificação de JWT (ver `src/utils/README.md`).

## Documentação

- [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md) — visão arquitetural, stack, padrões de projeto, dependências e riscos técnicos.
- [`docs/FUNCIONAMENTO.md`](docs/FUNCIONAMENTO.md) — regras de negócio por domínio e visão de produto.
- `postman.json` — coleção Postman com todas as rotas da API, prontas para importar.
- Cada pasta em `src/modules/*` e `src/config`/`src/middlewares`/`src/utils` tem seu próprio `README.md`.

> `swagger-ui-express`/`yamljs` estão instalados e há um bloco comentado em `src/server.js` preparado para servir documentação OpenAPI em `/api-docs`, mas não há `swagger.yaml` no projeto — a documentação ativa hoje é via `postman.json` e os arquivos em `docs/`.

## Endpoints Principais

Todas as rotas ficam sob o prefixo `/api/v1`. `GET /health` (fora do prefixo) faz apenas um check simples — não valida conexão real com Postgres/Redis.

| Módulo | Rotas | Autenticação |
|---|---|---|
| `auth` | `POST /auth/register`, `POST /auth/login` | Pública |
| `products` | `GET /products`, `GET /products/:id` (públicas); `POST/PUT/DELETE /products[/:id]` | Escrita requer `ADMIN` |
| `categories` | `GET /categories`, `GET /categories/:id` (públicas); `POST/PUT/DELETE /categories[/:id]` | Escrita requer `ADMIN` |
| `cart` | `GET /cart`, `POST /cart/items`, `DELETE /cart/items/:itemId` | Requer login |
| `orders` | `GET /orders`, `POST /orders` (checkout) | Requer login |
| `payments` | `POST /payments`, `POST /payments/:id/confirm`, `POST /payments/:id/cancel` | Requer login |
| `users` | `GET/PUT/DELETE /users/:id` | Requer login (próprio usuário ou `ADMIN`) |

Requisições autenticadas usam o header `Authorization: Bearer <accessToken>`. Detalhes de payload, regras de negócio e limitações de cada rota estão nos `README.md` de cada módulo em `src/modules/`.
