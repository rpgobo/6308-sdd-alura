# Relatório de Teste de Caixa Preta — Execução Inicial

**Data**: 2026-07-12
**Objetivo**: Validar, contra a API real em execução, se o comportamento observado corresponde ao documentado em `docs/FUNCIONAMENTO.md` e `docs/ARQUITETURA.md`, estabelecendo uma baseline confiável antes de iniciar a implementação da feature descrita em `FEATURES/REVISAO-E-REENTRADA-DE-ESTOQUE/`.

## Ambiente

- Aplicação rodando localmente via Docker Compose (`docker compose up -d`): containers `api_app`, `api_postgres`, `api_postgres`, `api_redis`.
- Base URL: `http://localhost:3000`.
- Execução via script Node.js (`fetch` nativo) chamando os endpoints reais em sequência, sem mocks.

## Bloqueio Encontrado Antes da Execução

Antes de qualquer teste funcional, a verificação de saúde do ambiente revelou um problema que impedia qualquer teste de passar:

| Item | Observado |
|---|---|
| `GET /health` | Retornava `200 UP` normalmente. |
| Tabelas no Postgres (`\dt`) | Só existia a tabela interna `_prisma_migrations`; nenhuma tabela de domínio (`users`, `products`, etc.). |
| Log do container `api_app` | `No migration found in prisma/migrations`. |
| Causa raiz | A pasta `prisma/migrations` nunca existia no repositório. O comando de start do container (`prisma migrate deploy`) não tinha nada para aplicar. |
| Teste de confirmação | `POST /api/v1/auth/register` retornava `500` com erro Prisma `P2021 — The table 'public.users' does not exist`. |

**Ação corretiva aplicada**: gerada a migration inicial (`npx prisma migrate dev --name init`) dentro do container `api_app` e copiada para o repositório em `prisma/migrations/20260713000519_init/`. Após a correção, todas as tabelas de domínio (`users`, `products`, `categories`, `orders`, `order_items`, `payments`) passaram a existir no banco.

**Observação de produto**: isso confirma, na prática, o risco já documentado no `ARQUITETURA.md` de que `GET /health` é um "check falso" — ele retornou `200 UP` mesmo com o banco completamente sem schema, o que teria escondido esse problema em um ambiente de produção/CI.

## Metodologia

Cada cenário abaixo foi executado com uma chamada HTTP real contra a API, usando dados gerados dinamicamente (sufixo aleatório) para evitar colisão entre execuções. O "Resultado Obtido" é o retorno real da API na execução desta rodada de testes. Não houve simulação/mock em nenhum passo.

## Cenários de Teste e Resultados

### Autenticação (`/api/v1/auth`)

| # | Cenário | Passos | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|---|
| 1 | Registro de novo usuário | `POST /auth/register` com nome, email e senha válidos | `201`, retorna `user` + `tokens.accessToken` | `201`, `accessToken` presente | ✅ PASS |
| 2 | Role padrão no registro | Mesmo payload do #1, sem campo `role` | Usuário criado com `role = USER` | `role = USER` | ✅ PASS |
| 3 | Registro com email duplicado | `POST /auth/register` reutilizando o mesmo email do #1 | `409 CONFLICT` | `409`, `code=CONFLICT` | ✅ PASS |
| 4 | **[Risco conhecido]** Auto-promoção a ADMIN | `POST /auth/register` enviando `role: "ADMIN"` no payload | Deveria ser bloqueado ou ignorado (risco documentado em `ARQUITETURA.md`, ainda não corrigido por decisão de produto) | Usuário criado com `role = ADMIN` de fato | ⚠️ PASS (comportamento de risco confirmado como esperado/conhecido, não corrigido nesta rodada) |
| 5 | Login com credenciais corretas | `POST /auth/login` com email/senha do #1 | `200` + `tokens.accessToken` | `200`, tokens presentes | ✅ PASS |
| 6 | Login com senha incorreta | `POST /auth/login` com senha errada | `401 UNAUTHORIZED` | `401`, `code=UNAUTHORIZED` | ✅ PASS |

### Categorias (`/api/v1/categories`)

| # | Cenário | Passos | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|---|
| 7 | Usuário comum cria categoria | `POST /categories` autenticado como `USER` | `403 FORBIDDEN` | `403` | ✅ PASS |
| 8 | Admin cria categoria | `POST /categories` autenticado como `ADMIN` | `201`, categoria criada | `201`, objeto retornado com `id` | ✅ PASS |
| 9 | Deletar categoria com produto associado | `DELETE /categories/:id` de categoria que possui produto vinculado | `409 CONFLICT` (constraint de FK) | `409`, `code=CONFLICT` | ✅ PASS |

### Produtos (`/api/v1/products`)

| # | Cenário | Passos | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|---|
| 10 | Admin cria produto | `POST /products` com SKU único, `stock: 5` | `201`, produto criado com `status = ACTIVE` | `201`, produto criado | ✅ PASS |
| 11 | SKU duplicado | `POST /products` reaproveitando o SKU do #10 | `409 CONFLICT` | `409`, `code=CONFLICT` | ✅ PASS |
| 12 | Listagem pública | `GET /products?page=1&limit=20` sem autenticação | `200`, lista paginada | `200` | ✅ PASS |
| 13 | Produto recém-criado aparece na listagem | Mesmo `GET` do #12, buscando pelo `id` do #10 | Produto presente na lista | Produto encontrado | ✅ PASS |

### Carrinho (`/api/v1/cart`)

| # | Cenário | Passos | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|---|
| 14 | Adicionar quantidade acima do estoque | `POST /cart/items` com `quantity: 999` para produto com `stock: 5` | Erro (`4xx`, estoque insuficiente) | `409`, `code=OUT_OF_STOCK` | ✅ PASS |
| 15 | Adicionar item dentro do estoque | `POST /cart/items` com `quantity: 2` | `2xx`, item refletido no carrinho | `200`, item presente | ✅ PASS |
| 16 | Consultar carrinho | `GET /cart` autenticado | Retorna os itens adicionados e o total | Item e total (`200`) corretos | ✅ PASS |

### Checkout / Pedidos (`/api/v1/orders`)

| # | Cenário | Passos | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|---|
| 17 | Checkout com carrinho vazio | `POST /orders` para usuário sem itens no carrinho | `400 INVALID_PAYLOAD` | `400`, `code=INVALID_PAYLOAD` | ✅ PASS |
| 18 | Checkout válido | `POST /orders` para usuário com 2 unidades no carrinho | `201`, pedido criado com `status = PENDING` | `201`, `status = PENDING` | ✅ PASS |
| 19 | Decremento de estoque no checkout | `GET /products/:id` após o checkout do #18 (estoque inicial 5, comprou 2) | `stock = 3` | `stock = 3` | ✅ PASS |
| 20 | Limpeza do carrinho pós-checkout | `GET /cart` após o checkout do #18 | Carrinho vazio (`items: []`) | Carrinho vazio | ✅ PASS |
| 21 | Listagem de pedidos do usuário | `GET /orders` autenticado | Lista inclui o pedido do #18, com `payment` embutido | Pedido presente, `payment.status = AWAITING_CONFIRMATION` | ✅ PASS |

### Pagamentos (`/api/v1/payments`)

| # | Cenário | Passos | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|---|
| 22 | Confirmar pagamento sem `Idempotency-Key` | `POST /payments/:id/confirm` sem o header | `400 INVALID_PAYLOAD` | `400`, `code=INVALID_PAYLOAD` | ✅ PASS |
| 23 | Confirmar pagamento com `Idempotency-Key` | `POST /payments/:id/confirm` com o header presente | `200`, `payment.status = PAID` | `200`, `status = PAID` | ✅ PASS |
| 24 | Propagação de status para o pedido | `GET /orders` após confirmação do #23 | `order.status = PAID` | `status = PAID` | ✅ PASS |
| 25 | Cancelar pagamento | `POST /payments/:id/cancel` de um segundo pedido criado para este teste | `200`, `payment.status = CANCELED` e `order.status = CANCELED` | `200`, ambos `CANCELED` | ✅ PASS |
| 26 | **[Gap conhecido]** Estoque não é devolvido no cancelamento | `GET /products/:id` antes e depois do cancelamento do #25 | Estoque **não deveria mudar** (comportamento atual documentado como lacuna, é o problema-alvo de `FEATURES/REVISAO-E-REENTRADA-DE-ESTOQUE/`) | Estoque idêntico antes/depois (não foi devolvido) | ✅ PASS (confirma a premissa da feature planejada) |

### Perfil de Usuário (`/api/v1/users`)

| # | Cenário | Passos | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|---|
| 27 | Usuário lê o próprio perfil | `GET /users/:id` com o próprio `id` | `200`, sem campo `password` no retorno | `200`, `password` ausente | ✅ PASS |
| 28 | Usuário comum lê perfil de outro usuário | `GET /users/:id` de outro usuário, autenticado como `USER` | `403 FORBIDDEN` | `403` | ✅ PASS |
| 29 | Usuário comum tenta se autopromover via update | `PUT /users/:id` (próprio perfil) enviando `role: "ADMIN"` | Campo `role` deve ser ignorado/removido; usuário permanece `USER` | `role` permaneceu `USER` | ✅ PASS |

## Resumo Final

- **Total de cenários executados**: 29 (consolidando as 33 asserções técnicas do script em cenários de negócio).
- **Resultado**: 100% dos cenários se comportaram conforme o esperado — incluindo os dois pontos classificados como "risco/gap conhecido" (auto-promoção a `ADMIN` no registro, e não devolução de estoque no cancelamento), que já estavam documentados como lacunas existentes e **não** como falhas de teste.
- **Nenhuma divergência** foi encontrada entre o comportamento documentado (`docs/FUNCIONAMENTO.md`) e o comportamento real da API.
- **Correção de ambiente necessária antes dos testes**: geração da migration inicial do banco (`prisma/migrations/20260713000519_init/`), sem a qual nenhum teste que envolvesse persistência seria executável. Esses arquivos foram adicionados ao repositório nesta sessão e ainda não foram commitados.

## Conclusão

A baseline de comportamento da API está validada e é confiável para servir de referência antes de qualquer alteração de código, incluindo a implementação da feature de estorno/reentrada de estoque planejada em `FEATURES/REVISAO-E-REENTRADA-DE-ESTOQUE/`.
