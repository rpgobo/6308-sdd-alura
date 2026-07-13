# Funcionamento do Sistema

> Documento gerado por engenharia reversa do código-fonte (`src/`) e do schema de banco (`prisma/schema.prisma`). Trechos marcados como **[hipótese]** são inferências de produto não explicitamente declaradas no código.

## 1. Principal Objetivo do Sistema

O sistema é uma **API backend para uma plataforma de e-commerce**, responsável por: cadastro/autenticação de usuários, gestão de catálogo (produtos e categorias), carrinho de compras, finalização de pedidos (checkout) e processamento de pagamento.

Não há frontend no repositório — este projeto é **exclusivamente a camada de API** (`api` é inclusive o nome do pacote em `package.json`). **[hipótese]** Um cliente web/mobile consome esta API separadamente.

## 2. Funcionalidades (por nível de importância)

### Essenciais (núcleo do fluxo de compra — sem elas o sistema não cumpre seu propósito)

1. **Autenticação de usuário** — `POST /api/v1/auth/register` e `POST /api/v1/auth/login`. Gera par de tokens JWT (access + refresh) e persiste hash de senha (bcrypt).
2. **Catálogo de produtos** — `GET /api/v1/products` (listagem paginada, com busca por nome/descrição e filtro por categoria, com cache Redis) e `GET /api/v1/products/:id`.
3. **Carrinho de compras** — `GET/POST/DELETE /api/v1/cart` — adicionar item, remover item, consultar carrinho, com validação de estoque em tempo real. Armazenado em Redis com TTL de 30 dias.
4. **Checkout / criação de pedido** — `POST /api/v1/orders` — transforma o carrinho em um `Order` persistido no Postgres, com débito de estoque transacional e criação automática de um registro de `Payment` pendente.
5. **Confirmação/cancelamento de pagamento** — `POST /api/v1/payments/:id/confirm` e `POST /api/v1/payments/:id/cancel` — atualiza status do pagamento e do pedido correspondente.

### Importantes (suportam o núcleo, mas o sistema sobrevive sem elas em versões iniciais)

6. **Gestão de categorias** (CRUD) — leitura pública, escrita restrita a `ADMIN`, com hierarquia pai/filho (`Category.parentId`).
7. **CRUD de produtos administrativo** — criação, atualização e remoção de produtos, restrito a `ADMIN`, com checagem de SKU único.
8. **Gestão de perfil de usuário** — `GET/PUT/DELETE /api/v1/users/:id`, com regra de que usuário comum só acessa/edita a si mesmo, enquanto `ADMIN` acessa qualquer perfil.
9. **Healthcheck** — `GET /health`, usado por orquestradores (Docker Compose/K8s) — atualmente é um "check falso" (não valida conexão real com DB/Redis, apenas retorna `UP`).

### Incompletas ou não finalizadas (presentes no código, mas sem uso efetivo)

10. **Refresh token** — token é gerado e salvo no Redis a cada login/registro, mas **não existe rota `/auth/refresh` nem `/auth/logout`** para consumi-lo ou revogá-lo.
11. **Documentação Swagger/OpenAPI** — dependências instaladas, código de setup existe mas está comentado; não há arquivo `swagger.yaml`.
12. **Emissão de eventos de domínio** (`order.created`, `order.paid`, `category.updated`) — apenas simulada via `logger.info`/comentário, sem barramento de eventos real, fila ou webhook.

## 3. Regras de Negócio (extraídas do código)

### Usuários e Autenticação
- Email é único (`@unique` no schema); tentativa de registro com email já usado retorna erro `409 CONFLICT`.
- Senha mínima de 6 caracteres no registro (`authValidators`).
- Senha é armazenada com hash `bcrypt` (custo 10) — **exceto na atualização de perfil (`PUT /users/:id`)**, onde a senha, se enviada, não é hasheada (falha identificada, ver `ARQUITETURA.md`).
- Papéis (`Role`): `USER` (padrão) e `ADMIN`. Novo usuário pode informar `role` no registro **[risco: não há proteção que impeça um registro público de se autopromover a `ADMIN`, já que `authService.register` aceita `role` vindo diretamente do payload sem validação de quem pode definir esse campo]**.
- Usuário comum só pode ler/atualizar/excluir o próprio perfil; `ADMIN` pode operar sobre qualquer perfil.
- Usuário comum não pode alterar seu próprio `role` via `PUT /users/:id` (campo é removido do payload se quem faz a requisição não for `ADMIN`).

### Catálogo (Produtos e Categorias)
- SKU de produto é único; tentativa de duplicar retorna `409 CONFLICT`.
- Apenas produtos com `status = ACTIVE` aparecem na listagem pública (`GET /products`) e podem ser comprados no checkout.
- Categoria não pode ser excluída se possuir produtos associados (constraint de FK do banco, capturada como erro `P2003` e traduzida para `409 CONFLICT`).
- Categorias suportam hierarquia (pai/filhos), mas a listagem só carrega **um nível** de profundidade de `children` (limitação reconhecida no próprio comentário do código).
- Escrita (criar/atualizar/remover) de produtos e categorias é restrita a usuários com `role = ADMIN`.

### Carrinho
- Carrinho é identificado por `tenantId` + `userId` (`cart:<tenantId>:<userId>`), com `tenantId` padrão `"default"`.
- Adicionar item exige que o produto exista e tenha estoque suficiente (soma da quantidade já no carrinho + nova quantidade).
- Carrinho expira em 30 dias sem atividade (TTL renovado a cada escrita).
- Não há normalização de preço "ao vivo" no carrinho — o preço é capturado no momento em que o item é adicionado; **[hipótese]** se o preço do produto mudar depois de adicionado ao carrinho, o carrinho pode exibir um valor desatualizado até o checkout (onde o preço é recalculado a partir do catálogo).

### Pedido (Checkout)
- Checkout falha com `400 INVALID_PAYLOAD` se o carrinho estiver vazio.
- No momento do checkout, cada item do carrinho é revalidado contra o catálogo atual: produto precisa existir, ter estoque suficiente e estar `ACTIVE`; caso contrário, o pedido inteiro falha (`409 CONFLICT`/`OUT_OF_STOCK`) — não há checkout parcial.
- O preço final do pedido é sempre o preço **atual** do produto no catálogo no momento do checkout (não o preço capturado no carrinho) — evita que o cliente "trave" um preço antigo.
- Estoque é decrementado de forma transacional (`prisma.$transaction`) junto com a criação do `Order`, dos `OrderItem`s e de um `Payment` inicial com status `AWAITING_CONFIRMATION`.
- Após o checkout bem-sucedido, o carrinho do usuário é apagado do Redis.
- Pedido tem status: `PENDING` (padrão) → `PAID` ou `CANCELED`.

### Pagamento
- Um `Payment` é criado automaticamente durante o checkout (1:1 com `Order`, `orderId` único).
- Rota `POST /payments` também permite criar/recuperar um `Payment` manualmente por `orderId` (idempotente: se já existir, retorna o existente em vez de duplicar).
- Confirmar pagamento (`POST /payments/:id/confirm`) exige o header `Idempotency-Key`; se ausente, retorna `400 INVALID_PAYLOAD`.
- Confirmar um pagamento já `PAID` simplesmente retorna o pagamento (idempotência por estado).
- Confirmar pagamento atualiza `Payment.status = PAID` **e** `Order.status = PAID` na mesma transação.
- Cancelar pagamento (`POST /payments/:id/cancel`) atualiza `Payment.status = CANCELED` e `Order.status = CANCELED` — **não devolve o estoque decrementado no checkout** (nenhuma lógica de estorno de estoque foi encontrada).

## 4. Contexto Operacional Detalhado do Produto

- **Modelo de implantação**: containerizado via Docker Compose, com 3 serviços (API, Postgres, Redis) na mesma rede bridge (`api_network`). Adequado para ambiente local/dev; **[hipótese]** produção provavelmente usa orquestração diferente (não há manifests Kubernetes/Helm no repositório).
- **Configuração via variáveis de ambiente** (`.env`, não versionado): `DATABASE_URL`, `REDIS_HOST`, `REDIS_PORT`, `JWT_ACCESS_SECRET`, `JWT_ACCESS_EXPIRATION`, `JWT_REFRESH_SECRET`, `JWT_REFRESH_EXPIRATION`, `NODE_ENV`, `PORT`.
- **Logs**: estruturados via Winston (arquivos `logs/error.log` e `logs/all.log`, mais console colorido em desenvolvimento). Nível de log ajustado por `NODE_ENV` (`debug` em dev, `warn` em produção). Log HTTP (`morgan`) ativo **apenas em desenvolvimento** (`skip` retorna `true` fora de `development`, ou seja, em produção não há log de requisição HTTP via `httpLogger`).
- **Migrações de banco**: `npm run migrate` localmente (`prisma migrate dev`); em produção/Docker, o próprio `docker-compose.yml` executa `prisma generate && prisma migrate deploy` antes de iniciar o servidor.
- **Sem fila/worker assíncrono**: todas as operações (checkout, pagamento) são processadas de forma síncrona dentro da própria requisição HTTP.
- **Sem observabilidade externa** (APM, tracing distribuído, métricas Prometheus) identificada no código.

## 5. Visão de Produto (perspectiva de Product Manager)

**O que este produto resolve, hoje, de fato:** um fluxo mínimo e funcional de "navegar catálogo → montar carrinho → finalizar pedido → confirmar pagamento", suficiente para uma prova de conceito ou MVP de e-commerce B2C simples, com controle de estoque e diferenciação entre cliente comum e administrador.

**Onde o produto está imaturo em relação à experiência esperada de um e-commerce real:**

- **Sessão do usuário curta e sem renovação transparente**: como o refresh token não é utilizável, o usuário será deslogado sempre que o access token expirar (tipicamente minutos, conforme `JWT_ACCESS_EXPIRATION`), forçando login repetido — um atrito de produto significativo que os dados (refresh token já sendo gerado e salvo) sugerem que **era** planejado ser resolvido, mas ficou incompleto.
- **Sem meios de pagamento reais integrados**: `Payment` é um "stub" — não há integração com gateway (Stripe, Mercado Pago, PagSeguro etc.); os campos `externalId` e comentários (`"clientSecret ou id do gateway"`) indicam que a integração com um provedor de pagamento real é um próximo passo natural do roadmap, mas ainda não foi implementada.
- **Sem cancelamento/estorno de estoque**: cancelar um pedido não devolve os itens ao estoque — do ponto de vista de negócio, isso é uma perda operacional (estoque "trava" mesmo em pedidos cancelados) que qualquer operação de e-commerce real precisaria corrigir antes de ir a produção.
- **Sem notificações ao cliente** (email/SMS de confirmação de pedido, mudança de status etc.) — os "eventos" emitidos são apenas logs internos.
- **Multi-tenancy anunciado no schema, mas não operacional**: o campo `tenantId` sugere uma ambição de suportar múltiplas lojas/vendedores na mesma base, mas hoje isso não é uma funcionalidade utilizável de fato (ver riscos técnicos) — **[hipótese] pode ser um recurso planejado para uma fase futura do produto (marketplace multi-vendedor), ainda não priorizado**.
- **Sem avaliação, busca avançada, wishlist, cupons de desconto ou frete** — funcionalidades comuns em e-commerce, ausentes do escopo atual (o produto parece focado deliberadamente em um fluxo "core" enxuto).

**Público-alvo inferido [hipótese]:** dado o nível de simplicidade (sem gateway de pagamento real, sem multi-idioma, sem notificações), este parece ser um projeto em estágio de **MVP / prova de conceito interna**, adequado para validar arquitetura e fluxo de domínio antes de investimento em integrações externas e robustez operacional.
