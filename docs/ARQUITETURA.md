# Arquitetura do Sistema

> Documento gerado a partir da análise estática do código-fonte em `src/`, `prisma/schema.prisma`, `package.json`, `Dockerfile` e `docker-compose.yml`. Trechos marcados como **[hipótese]** são inferências não confirmadas diretamente pelo código e devem ser validadas com o time antes de serem tratadas como fato.

## 1. Visão Arquitetural do Sistema

O sistema é uma **API RESTful monolítica modular**, escrita em Node.js/Express, que implementa o domínio de um e-commerce (autenticação, catálogo, carrinho, pedidos e pagamentos).

Características observadas:

- **Monólito organizado por módulos de domínio** (`src/modules/*`), não um conjunto de microsserviços. Não há comunicação de rede entre módulos — todas as chamadas são `require()` diretos em memória.
- **Camadas por módulo**: cada módulo de domínio segue majoritariamente o padrão `routes → controller → service → repository → Prisma/DB`. Nem todos os módulos têm as quatro camadas (ver seção 3).
- **Persistência**: PostgreSQL via Prisma ORM (adapter `@prisma/adapter-pg`).
- **Cache/estado efêmero**: Redis, usado tanto como cache de leitura (listagem de produtos) quanto como armazenamento primário de dados voláteis (carrinho de compras, refresh tokens).
- **Multi-tenancy simples**: campo `tenantId` (default `"default"`) presente em `User`, `Product` e `Order`, mas usado de forma inconsistente entre módulos (ver seção 8 — Acoplamentos e seção "Riscos").
- **Execução single-process**: `src/server.js` é o único ponto de entrada, sobe um processo Express único; não há orquestração de workers/filas.
- Infraestrutura de execução via Docker Compose: 3 serviços (`postgres`, `redis`, `api`), com a API aguardando healthcheck dos dois primeiros e rodando `prisma generate && prisma migrate deploy` no comando de start do container.

### Diagrama lógico (inferido do código)

```
Cliente
  │
  ▼
Express App (src/server.js)
  ├─ Middlewares globais: helmet, compression, cors, json/urlencoded, httpLogger
  ├─ /api/v1/auth        (público)
  ├─ /api/v1/cart        (autenticado globalmente no server.js)
  ├─ /api/v1/products    (leitura pública / escrita ADMIN)
  ├─ /api/v1/categories  (leitura pública / escrita ADMIN)
  ├─ /api/v1/orders      (autenticado)
  ├─ /api/v1/payments    (autenticado)
  ├─ /api/v1/users       (autenticado)
  └─ errorHandler (middleware global de erro)
       │
       ▼
  Services (regra de negócio)
       │
       ├──► Repositories ──► Prisma Client ──► PostgreSQL
       └──► Redis Client ──► Redis (cache / carrinho / refresh token)
```

## 2. Stack Utilizada

| Categoria | Tecnologia | Versão (package.json) |
|---|---|---|
| Runtime | Node.js | LTS v18+ (README), imagem Docker `node:20-alpine` |
| Framework HTTP | Express | ^5.2.1 |
| ORM | Prisma + `@prisma/client` | ^7.1.0 |
| Driver Postgres (adapter Prisma) | `@prisma/adapter-pg` + `pg` | ^7.1.0 / ^8.16.3 |
| Cache/estado volátil | `redis` (cliente oficial) | ^5.10.0 |
| Autenticação | `jsonwebtoken`, `bcrypt` | ^9.0.3 / ^6.0.0 |
| Validação de entrada | `express-validator` | ^7.3.1 |
| Segurança HTTP | `helmet`, `cors` | ^8.1.0 / ^2.8.5 |
| Performance | `compression` | ^1.8.1 |
| Logging | `winston` (estruturado) + `morgan` (HTTP) | ^3.19.0 / ^1.10.1 |
| Documentação de API (não ativa) | `swagger-ui-express`, `yamljs` | ^5.0.1 / ^0.3.0 |
| Identificadores | `uuid` | ^13.0.0 |
| Testes (infraestrutura presente, não utilizada) | `jest`, `supertest` | ^30.2.0 / ^7.1.4 |
| Dev | `nodemon` | ^3.1.11 |
| Containerização | Docker, Docker Compose | `node:20-alpine`, `postgres:15-alpine`, `redis:7-alpine` |

Banco de dados: **PostgreSQL 15**. Cache: **Redis 7**.

## 3. Design Patterns Utilizados

- **Layered Architecture / Repository Pattern**: presente nos módulos `categories`, `orders`, `payments`, `products`, `users` (`*Controller → *Service → *Repository`).
  - **Exceção identificada**: o módulo `auth` não possui `authRepository.js` — `authService` chama diretamente `userRepository` do módulo `users`. Isso é um acoplamento cross-module direto (ver seção 8).
  - **Exceção identificada**: `cart` não possui repository — `cartService` acessa Redis e Prisma diretamente.
- **Module Pattern / Object Literal como "singleton" de serviço**: todos os `*Service`, `*Repository` e `*Controller` são objetos literais exportados via `module.exports`, não classes. Não há injeção de dependência — dependências são resolvidas via `require()` estático no topo do arquivo (acoplamento forte em tempo de carregamento).
- **Middleware Pattern (Express)**: `authMiddleware`, `errorHandler`, `httpLogger`, `validateRequest` seguem a assinatura padrão `(req, res, next)` do Express.
- **Centralized Error Handling**: classe `AppError` (estende `Error`) + middleware `errorHandler` único no final da pipeline, convertendo erros em resposta JSON padronizada `{ error: { code, message, details } }`.
- **Cache-Aside**: `productService.listProducts` implementa cache-aside manual com Redis (busca cache → miss → consulta Prisma → grava cache com TTL).
- **Unit of Work / Transaction Script**: uso de `prisma.$transaction` em `orderRepository.createOrderTransaction` e `paymentService.confirmPayment`/`cancelPayment` para garantir atomicidade entre múltiplas tabelas.
- **Snapshot Pattern**: `OrderItem.price` grava o preço do produto no momento da compra, independente de alterações futuras no catálogo.
- **Idempotency Key**: `paymentService.confirmPayment` exige header `Idempotency-Key` **[hipótese: a chave é exigida mas não é efetivamente usada para deduplicar a operação — apenas validada como presente; não há tabela ou cache que registre chaves já processadas]**.

## 4. Padrões Técnicos Identificados

- **API versionada** sob prefixo `/api/v1`.
- **Contrato de resposta**: sucesso como `{ data, meta? }` ou `{ data, message }`; erro como `{ error: { code, message, details, stack? } }` (stack exposto apenas em `NODE_ENV=development`).
- **Autorização baseada em papel (RBAC) simplificada**: função `adminOnly` duplicada de forma idêntica em `categoryRoutes.js` e `productRoutes.js` (violação de DRY — deveria ser um middleware compartilhado em `src/middlewares`).
- **Autenticação stateless via JWT** com par access/refresh token; refresh token persistido em Redis (`refresh:<userId>`), mas **não há rota de refresh/logout implementada** — o token é gerado e salvo, porém nunca lido/validado/revogado em nenhum controller.
- **Multi-tenant "soft"**: `tenantId` tratado como parâmetro com valor padrão `"default"` hardcoded em `cartService`, mas **não é filtrado nas queries Prisma** de `product`, `order`, `user` (essas queries não usam `tenantId` no `where`). Ou seja, o isolamento multi-tenant é real apenas para o carrinho (Redis), não para o banco relacional.
- **Convenção de nomenclatura consistente**: `camelCase` para arquivos e funções, `snake_case` para tabelas do banco (via `@@map`).

## 5. Dependências Críticas

| Dependência | Papel no sistema | Criticidade |
|---|---|---|
| PostgreSQL (via Prisma) | Fonte da verdade de usuários, produtos, categorias, pedidos e pagamentos | Alta — indisponibilidade derruba praticamente toda a API |
| Redis | Armazena carrinho de compras (sem fallback), cache de listagem de produtos e refresh tokens | Alta — se cair, carrinho é perdido (não há persistência do carrinho no Postgres) e login pode ser afetado (grava refresh token de forma síncrona no fluxo de login/registro) |
| `jsonwebtoken` / segredos `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | Toda autenticação depende destes segredos via `.env` | Alta |
| `@prisma/client` + `@prisma/adapter-pg` | Acesso a dados; versão 7.x é recente/major nova | Alta |
| `bcrypt` | Hash de senha no cadastro | Alta (segurança) |
| `express` 5.x | Major recente do Express; mudanças de comportamento de erro assíncrono em relação ao Express 4 | Média-Alta |

## 6. Dependências Vulneráveis

Resultado de `npm audit` executado sobre o `package-lock.json` do projeto:

| Pacote | Severidade | Detalhe | Correção disponível |
|---|---|---|---|
| `@hono/node-server` (transitiva, via `prisma`) | Moderada | Bypass de middleware `serveStatic` via barras repetidas (CWE-22, path traversal) — [GHSA-92pp-h63x-v22m](https://github.com/advisories/GHSA-92pp-h63x-v22m) | `prisma@6.19.3` (downgrade de major) |
| `@prisma/dev` (transitiva) | Moderada | Efeito em cadeia da vulnerabilidade acima | `prisma@6.19.3` |
| `prisma` (direta, devDependency) | Moderada | Efeito em cadeia | `prisma@6.19.3` |

Total: **3 vulnerabilidades moderadas, 0 altas/críticas** (via `npm audit`, ambiente local, na data desta análise). A correção sugerida pelo `npm audit` implica um **downgrade de major** (`prisma@7.x → 6.19.3`), o que deve ser avaliado com cuidado — não aplicar automaticamente sem testar migrações e a API do Prisma Client 6.x, já que o schema atual usa recursos/sintaxe do gerador Prisma 7.

**[hipótese]** Como a vulnerabilidade está em uma dependência de build/dev (`@hono/node-server` usado pelo Prisma Dev Server), o risco em produção runtime é provavelmente baixo, mas deve ser confirmado.

## 7. Riscos Técnicos de Implementação

Riscos identificados diretamente no código (não hipotéticos, salvo indicação):

1. **Carrinho sem persistência durável** — `cartService` grava exclusivamente no Redis com TTL de 30 dias. Perda de dados do Redis (restart sem AOF/RDB confiável, `maxmemory` com eviction) apaga carrinhos ativos sem possibilidade de recuperação.
2. **Cache de listagem de produtos nunca invalidado** — `productService.createProduct`, `updateProduct` e `deleteProduct` não removem/invalidam as chaves `products:list:*` no Redis. Após criar/editar/remover produtos, a listagem pública pode servir dados desatualizados por até 60s (TTL), incluindo produtos deletados ou preços antigos.
3. **Atualização de senha sem hashing** — em `userService.updateUser`, o comentário no próprio código admite: *"Se houver senha, deveria ser hasheada aqui (omitido por brevidade)"*. Isso significa que, se o payload de `PUT /api/v1/users/:id` contiver `password`, ela pode ser **persistida em texto plano** no banco. Risco de segurança alto.
4. **Verificação de estoque com condição de corrida** — em `orderRepository.createOrderTransaction`, o decremento de estoque (`decrement`) é seguido de uma leitura separada (`findUnique`) para checar se ficou negativo, dentro da mesma transação, mas **não há claúsula condicional (`where: { stock: { gte: quantity } }`)** no update. Em alta concorrência, duas transações simultâneas podem decrementar o mesmo produto para valores negativos antes que a checagem seja avaliada, dependendo do nível de isolamento da transação Prisma/Postgres. O próprio código contém comentários reconhecendo essa fragilidade.
5. **Refresh token gerado mas nunca utilizável** — não existe rota `/auth/refresh` nem `/auth/logout`. O token é assinado e persistido no Redis em todo `login`/`register`, mas não há endpoint que o leia (`verifyRefreshToken` existe em `utils/token.js` mas nunca é chamado em nenhum controller). Funcionalidade incompleta.
6. **Multi-tenancy não aplicado nas queries relacionais** — apesar do campo `tenantId` existir no schema, `productRepository`, `orderRepository` e `userRepository` não filtram por `tenantId`. Se o sistema vier a ter múltiplos tenants reais, há risco de vazamento de dados entre tenants (atualmente mitigado apenas porque todos os registros usam o mesmo valor `"default"`).
7. **Idempotency-Key validada mas não persistida** — `paymentService.confirmPayment` exige o header, mas não guarda a chave em nenhum lugar; duas requisições com a mesma `Idempotency-Key` e o mesmo `paymentId` produzem o mesmo resultado apenas porque o próprio status `PAID` já é checado (idempotência "acidental" pelo estado, não pela chave em si).
8. **Ausência de testes automatizados executáveis** — `package.json` define `"test": "echo \"Error: no test specified\" && exit 1"` e não há nenhum arquivo `*.test.js` no diretório `src`, apesar de `jest` e `supertest` estarem como devDependencies. O histórico do Git menciona testes unitários de `cartService` (commit `35a4f5c`), **[hipótese: os testes podem ter existido em outro branch ou terem sido removidos]** — não encontrados na árvore atual.
9. **Segredos JWT em `.env` sem rotação documentada** e commitados apenas localmente (`.env` está no `.gitignore`, correto), mas não há mecanismo de rotação de secret nem de invalidação em massa de tokens ativos.
10. **Log de erro com stack trace condicional** — `errorHandler` inclui `stack` na resposta apenas se `NODE_ENV=development`; correto, mas depende inteiramente da variável de ambiente estar configurada corretamente em produção.
11. **Emissão de eventos apenas simulada** — comentários como `// Emitir Evento (Simulado)` em `orderService` e `logger.info` como "evento emitido" em `paymentService` indicam que **não existe um barramento de eventos real** (nenhum message broker, EventEmitter ou webhook efetivo). Qualquer integração futura (notificação, fulfillment, analytics) precisará ser construída do zero.

## 8. Acoplamentos Importantes (por criticidade)

| Acoplamento | Tipo | Criticidade | Observação |
|---|---|---|---|
| `authService` → `users/userRepository` | Cross-module direto (import relativo `../users/userRepository`) | **Alta** | `auth` não tem camada própria de repositório; qualquer mudança em `userRepository` afeta login/registro diretamente. Ideal seria um `AuthRepository` próprio ou interface compartilhada. |
| `orderService` → `cartService`, `productRepository` | Cross-module direto | **Alta** | Checkout depende do carrinho (Redis) e do catálogo (Postgres) simultaneamente; falha de leitura em qualquer um interrompe o pedido. |
| `orderService` → `require('../../config/redis')` inline (dentro da função `checkout`) | Import tardio, fora do topo do arquivo | **Média** | Inconsistente com o padrão do resto do projeto (todos os outros arquivos importam no topo). Sinal de código adicionado às pressas / debt de organização. |
| `paymentService` → `prisma` diretamente (comentário no código admite "para simplificar transaction") | Bypass da camada de repository | **Média-Alta** | `paymentService` deveria orquestrar via `orderRepository`/`paymentRepository`, mas acessa `prisma.$transaction` cross-domain (atualiza `order` e `payment` na mesma call), quebrando a fronteira entre módulos `payments` e `orders`. |
| `productService`/`cartService` → Redis como dependência obrigatória (não opcional) | Infraestrutura | **Alta** | Se Redis cair, `getCart`, `addItem`, `removeItem` e `listProducts` falham (sem fallback para Postgres/memória). |
| `categoryRoutes`/`productRoutes` → função `adminOnly` duplicada | Duplicação de lógica (não é acoplamento por import, mas por cópia) | **Média** | Qualquer mudança na regra de autorização de admin precisa ser replicada manualmente nos dois arquivos — risco de divergência. |
| Todos os módulos → `config/database.js` (instância única do Prisma Client) | Singleton compartilhado | Esperado/Baixo risco | Padrão correto para Prisma; não é um problema em si. |
| Todos os módulos → `utils/AppError.js` | Compartilhado | Baixo risco | Uso consistente em todo o código. |

## 9. Diretrizes para Evolução do Projeto

1. **Extrair um middleware `requireRole(role)` reutilizável** em `src/middlewares`, eliminando a duplicação de `adminOnly` em `categoryRoutes.js` e `productRoutes.js`.
2. **Criar `authRepository.js` ou reaproveitar `userRepository` via injeção explícita**, documentando o motivo do acoplamento em vez de deixá-lo implícito.
3. **Implementar invalidação de cache no `productService`** ao criar/atualizar/remover produto (ex.: `redisClient.keys('products:list:*')` + `del`, ou usar um padrão de cache tagging/versão de chave).
4. **Corrigir a lacuna de segurança em `userService.updateUser`**: hashear senha com `bcrypt` (mesmo padrão do `authService`) sempre que `data.password` estiver presente, ou remover explicitamente o campo se atualização de senha não for suportada por essa rota.
5. **Finalizar o fluxo de refresh token**: implementar `POST /auth/refresh` (usa `verifyRefreshToken`, já existente em `utils/token.js`, mas não utilizado) e `POST /auth/logout` (remove a chave `refresh:<userId>` do Redis).
6. **Aplicar `tenantId` de fato nas queries Prisma** de `product`, `order` e `user`, ou remover o campo do schema até que multi-tenancy seja uma prioridade real — hoje ele existe apenas parcialmente (Redis) e cria falsa sensação de isolamento.
7. **Adicionar testes automatizados reais**: a infraestrutura (`jest`, `supertest`) já está instalada; falta escrever os testes e corrigir o script `"test"` no `package.json`.
8. **Decidir sobre o Swagger**: `swagger-ui-express` e `yamljs` estão instalados e importados em `server.js`, mas o bloco que os utiliza está comentado e não existe `swagger.yaml` no projeto. Ou remover as dependências (reduzindo superfície de manutenção) ou finalizar a documentação OpenAPI.
9. **Remover `middlewares/requestLogger.js`** (código morto — não é importado por nenhum arquivo; `httpLogger.js` com `morgan` é o que está de fato registrado em `server.js`) ou documentar por que ele foi mantido.
10. **Revisitar a atomicidade do controle de estoque** em `orderRepository.createOrderTransaction`, usando `updateMany` com condição `stock: { gte: quantity }` e checando `count === 0` para tratar concorrência de forma correta dentro da transação.
11. **Avaliar o downgrade sugerido pelo `npm audit`** (`prisma@6.19.3`) apenas em uma branch de teste, validando que o schema e o adapter `@prisma/adapter-pg` continuam compatíveis antes de aplicar em produção.
12. **Padronizar todos os `require()` no topo dos arquivos** (eliminar o `require` tardio dentro de `orderService.checkout`).

## 10. Aplicação de SOLID e Oportunidades de Boas Práticas

| Princípio | Situação observada | Oportunidade |
|---|---|---|
| **S**RP (Responsabilidade Única) | Majoritariamente respeitado por módulo (controller cuida de HTTP, service de regra de negócio, repository de acesso a dados). Violação pontual: `paymentService` assume responsabilidade de atualizar `Order` diretamente via `prisma`, invadindo o domínio de `orders`. | Mover a atualização de status do pedido para `orderRepository`/`orderService`, com `paymentService` apenas chamando esse serviço. |
| **O**CP (Aberto/Fechado) | `adminOnly` duplicado em vez de parametrizável — para adicionar um novo papel (ex. `MANAGER`) seria necessário editar múltiplos arquivos. | Middleware `requireRole(...roles)` configurável, aberto a extensão sem alterar código existente. |
| **L**SP (Substituição de Liskov) | Não muito aplicável — não há herança de classes de domínio no projeto (apenas `AppError extends Error`, usado corretamente). | N/A no estado atual. |
| **I**SP (Segregação de Interface) | Como o projeto usa objetos literais (não interfaces/classes), não há violação clássica, mas os objetos `*Service` acumulam métodos de responsabilidades adjacentes (ex.: nenhum caso grave encontrado). | Ao evoluir para TypeScript **[hipótese: o projeto é JS puro, `type: "commonjs"`, sem indícios de adoção de TS]**, seria natural formalizar interfaces por camada. |
| **D**IP (Inversão de Dependência) | Violação sistemática: services importam repositories concretos via `require()` direto (ex.: `orderService` depende diretamente de `cartService` e `productRepository` concretos), sem abstração nem injeção de dependência. Dificulta testes unitários isolados (mocks precisam substituir módulos inteiros via `jest.mock`). | Introduzir um padrão simples de injeção (factory functions recebendo dependências como parâmetro, ou um container leve) para permitir testes com dublês e reduzir acoplamento direto entre módulos de domínio. |

### Boas práticas adicionais recomendadas

- Padronizar todas as respostas de erro dos controllers para usar `next(new AppError(...))` — hoje `cartController` retorna `res.status(400).json({ error: 'UserId required' })` fora do formato padrão `{ error: { code, message } }` usado no restante da API.
- Adicionar validação de entrada (`express-validator`) também em `products`, `categories`, `cart` e `orders` — atualmente apenas `auth` usa `authValidators.js` + `validateRequest`.
- Documentar formalmente o contrato de erro e sucesso da API (ex.: via OpenAPI/Swagger, já que as dependências existem, apenas não estão ativadas).
