# Especificação de Teste White-Box

**Data**: 2026-07-12
**Status**: Especificação — ainda não executado (diferente de `TESTES-EXECUTADOS/TESTE-INICIAL-BLACK-BOX/`, que já foi rodado contra a API real).
**Escopo definido**: (1) regressão dos débitos técnicos já mapeados em `docs/ARQUITETURA.md` (seção 7 — Riscos Técnicos), e (2) cobertura unitária da camada de `*Service` de cada módulo, usando conhecimento interno do código (branches, mocks de dependência, chamadas exatas ao Prisma/Redis).

## 1. Objetivo

Diferente do teste de caixa preta (que valida comportamento observável via HTTP, sem olhar o código), este documento especifica testes que exigem conhecimento da implementação interna — mockar dependências específicas, inspecionar os argumentos exatos passados ao Prisma/Redis, e forçar branches internos que são difíceis ou impossíveis de acionar de fora (ex.: condição de corrida, erro de cache engolido silenciosamente).

## 2. Fora de Escopo

- Testes end-to-end via HTTP (já cobertos pelo teste black-box).
- A feature ainda não implementada em `FEATURES/REVISAO-E-REENTRADA-DE-ESTOQUE/` — este documento testa o sistema **como ele existe hoje**.
- Módulos `config`, `middlewares` e `utils` não têm services próprios; entram apenas como dependências mockadas dos testes abaixo (não há casos de teste dedicados a eles neste documento).

## 3. Ferramentas e Setup Necessário

O projeto já tem `jest` (^30.2.0) e `supertest` (^7.1.4) como `devDependencies` (`package.json`), mas:

- O script `"test"` em `package.json` está com placeholder: `"echo \"Error: no test specified\" && exit 1"` — **precisa ser corrigido para `jest`** antes de qualquer teste rodar.
- Não existe `jest.config.js` nem nenhum arquivo `*.test.js` no projeto (confirmado em `docs/ARQUITETURA.md`, risco #8).
- Estratégia recomendada de mock: `jest.mock('./xRepository')` e `jest.mock('../../config/redis')` no topo de cada arquivo de teste — os services usam objetos literais exportados via `module.exports`, o que funciona bem com o auto-mock do Jest, mas **não há injeção de dependência** (`ARQUITETURA.md`, seção 10, violação de DIP), então os mocks precisam substituir o módulo inteiro via `jest.mock(caminho)`, não injeção via parâmetro.
- Convenção de arquivo sugerida: `src/modules/<modulo>/<arquivo>.test.js`, colocado ao lado do arquivo testado (padrão comum em projetos Jest, evita uma árvore `tests/` paralela desalinhada da estrutura real).

## 4. Casos de Teste — Débitos Técnicos Conhecidos (prioridade alta)

Estes casos existem para comprovar, de forma automatizada e repetível, bugs que hoje só estão documentados em prosa no `ARQUITETURA.md`. Cada um deve ser escrito para **falhar com o código atual** (teste de regressão que documenta o bug) — a menos que o bug seja corrigido antes.

### WB-01 — Condição de corrida no decremento de estoque
**Arquivo-alvo**: `src/modules/orders/orderRepository.js`, função `createOrderTransaction`.
**Referência**: `ARQUITETURA.md`, risco #4.

- **Teste estrutural (white-box puro)**: mockar `tx.product.update` e capturar o argumento `where` passado na chamada de decremento. Asserção: o `where` **não** contém `stock: { gte: quantity } }` — hoje é só `{ id: item.productId }`. Este teste comprova a ausência da guarda condicional sem precisar de banco real.
- **Teste de integração (concorrência real)**: contra um banco de teste real (não mockado), criar um produto com `stock: 1` e disparar duas chamadas concorrentes de `createOrderTransaction` (via `Promise.all`) tentando comprar 1 unidade cada. Resultado esperado num sistema correto: uma chamada sucede, a outra falha com `OUT_OF_STOCK`. Resultado hoje (bug): ambas podem suceder, levando `stock` a `-1`. Este teste só é confiável rodando contra Postgres real (uma transação mockada não reproduz condição de corrida).

### WB-02 — Cache de listagem de produtos nunca invalidado
**Arquivo-alvo**: `src/modules/products/productService.js`, funções `createProduct` (linha 8), `updateProduct` (linha 16), `deleteProduct` (linha 28).
**Referência**: `ARQUITETURA.md`, risco #2.

- Mockar `redisClient` inteiro. Chamar `createProduct`, `updateProduct` e `deleteProduct` (cada um em teste separado) e asserir que **nenhum método de escrita/remoção do Redis é chamado** (`redisClient.del`, `redisClient.keys`, etc. — hoje nenhum destes três métodos toca o Redis). Teste passa hoje confirmando o bug; deve ser invertido (assertar que a chave `products:list:*` **é** invalidada) quando o bug for corrigido.
- Teste complementar: chamar `listProducts` duas vezes com os mesmos parâmetros de página, mockando `redisClient.get` para retornar valor cacheado na segunda chamada, e assertar que `productRepository.findAll` só é chamado uma vez (confirma que o cache-aside básico funciona — isso é o comportamento correto que deve continuar funcionando mesmo após corrigir a invalidação).

### WB-03 — Atualização de senha sem hash em `updateUser`
**Arquivo-alvo**: `src/modules/users/userService.js`, função `updateUser` (linha 13), comentário na linha 27.
**Referência**: `ARQUITETURA.md`, risco #3; `FUNCIONAMENTO.md`, seção "Usuários e Autenticação".

- Mockar `userRepository.update`. Chamar `userService.updateUser(userId, { password: 'nova-senha-em-texto-puro' }, requestUser)` e capturar o argumento `data` recebido por `userRepository.update`. Asserção que documenta o bug: `data.password === 'nova-senha-em-texto-puro'` (ou seja, chega sem hash). Quando corrigido, a asserção correta passa a ser `data.password !== 'nova-senha-em-texto-puro'` e que `bcrypt.compare('nova-senha-em-texto-puro', data.password)` seja `true`.

### WB-04 — Idempotency-Key validada mas não persistida
**Arquivo-alvo**: `src/modules/payments/paymentService.js`, função `confirmPayment` (linha 18).
**Referência**: `ARQUITETURA.md`, risco #7.

- Mockar `paymentRepository.findById` para retornar um pagamento com `status !== 'PAID'`. Chamar `confirmPayment(paymentId, 'chave-A')` e depois `confirmPayment(paymentId, 'chave-B')` (chaves diferentes), mockando o segundo `findById` para já retornar `status: 'PAID'`. Asserção: a segunda chamada retorna sucesso mesmo com uma `Idempotency-Key` diferente da primeira — comprova que a idempotência hoje é "acidental" (por estado), não por chave. Não há em nenhum lugar do código uma tabela/cache que registre `Idempotency-Key` usadas — não existe estrutura para testar "chave já usada", porque ela simplesmente não é armazenada.

### WB-05 — Auto-promoção a ADMIN no registro
**Arquivo-alvo**: `src/modules/auth/authService.js`, função `register` (linha 8), especificamente linha 22 (`role: role || 'USER'`).
**Referência**: `ARQUITETURA.md`, risco documentado na seção 7 (regra de negócio); confirmado via teste black-box (cenário #4 do relatório em `TESTES-EXECUTADOS/TESTE-INICIAL-BLACK-BOX/`).

- Mockar `userRepository.create` e capturar o argumento recebido. Chamar `authService.register({ name, email, password, role: 'ADMIN' })` e assertar que `userRepository.create` é chamado com `role: 'ADMIN'` — comprova, no nível de unidade, que o service não filtra o campo `role` vindo de fora antes de persistir.

### WB-06 — Multi-tenancy não aplicada nas queries relacionais
**Arquivo-alvo**: `src/modules/products/productRepository.js`, `src/modules/orders/orderRepository.js`, `src/modules/users/userRepository.js`.
**Referência**: `ARQUITETURA.md`, risco #6. Discutido na entrevista de produto (`tenantId` ainda sem decisão — ver histórico da conversa), portanto este caso é só para **documentar o estado atual**, não para validar uma correção.

- Mockar `prisma.product.findMany` (ou equivalente por repositório) e, para cada método relevante (`findAll`, `findById`, `findManyByUser`, etc.), capturar o `where` passado. Asserção: `where` **não** contém `tenantId` em nenhum desses métodos — confirma a lacuna sem exigir banco real.

## 5. Casos de Teste — Cobertura Unitária de Services (baseline de regressão)

Objetivo: garantir que a lógica de negócio de cada `*Service` tem uma rede de segurança mínima antes de qualquer refatoração futura, cobrindo os caminhos felizes e as validações de erro já confirmadas no teste black-box, mas agora isolando cada service de suas dependências reais (mais rápido, sem precisar da stack Docker no ar).

| Service | Caso | Mock necessário |
|---|---|---|
| `authService.register` | Sucesso cria usuário com senha hasheada (`bcrypt.hash` chamado) e retorna tokens | `userRepository`, `bcrypt`, `redisClient`, `utils/token` |
| `authService.register` | Email duplicado lança `AppError` 409 | `userRepository.findByEmail` retornando usuário existente |
| `authService.login` | Senha incorreta lança `AppError` 401 | `userRepository`, `bcrypt.compare` retornando `false` |
| `productService.createProduct` | SKU duplicado lança `AppError` 409 | `productRepository.findBySku` retornando produto existente |
| `productService.listProducts` | Cache hit não consulta `productRepository.findAll` | `redisClient.get` retornando JSON válido |
| `productService.listProducts` | Cache miss consulta repository e grava no Redis com TTL 60s | `redisClient.get` retornando `null`; capturar argumento de `redisClient.set` |
| `categoryService` (deleteCategory) | Erro Prisma `P2003` (FK) é traduzido para `AppError` 409 | `categoryRepository.delete` rejeitando com `{ code: 'P2003' }` |
| `cartService.addItem` | Quantidade acima do estoque disponível lança erro | `Product` (Prisma direto) retornando `stock` insuficiente |
| `orderService.checkout` | Carrinho vazio lança `AppError` 400 | `cartService.getCart` retornando `{ items: [] }` |
| `orderService.checkout` | Produto inativo (`status !== 'ACTIVE'`) lança `AppError` 409 | `productRepository.findById` retornando produto `INACTIVE` |
| `orderService.checkout` | Preço usado no pedido é o preço atual do catálogo, não o do carrinho | `cartService.getCart` com preço desatualizado vs. `productRepository.findById` com preço novo |
| `paymentService.confirmPayment` | Pagamento já `PAID` retorna sem reprocessar (idempotência por estado) | `paymentRepository.findById` retornando `status: 'PAID'` |
| `paymentService.confirmPayment` | Ausência de `Idempotency-Key` lança `AppError` 400 antes de qualquer acesso a dados | nenhum (deve falhar antes de chamar `paymentRepository`) |
| `userService.updateUser` | Usuário comum não pode atualizar outro perfil (`403`) | nenhum mock de dados necessário — falha antes de acessar repository |
| `userService.updateUser` | Campo `role` é removido do payload quando quem chama não é `ADMIN` | `userRepository.update`, capturar argumento `data` sem `role` |

## 6. Fora do Alcance de Testes Unitários (requer integração)

Alguns comportamentos não podem ser validados apenas mockando dependências — precisam rodar contra Postgres/Redis reais (via `docker compose up -d`, como já usado no teste black-box), com `supertest` chamando a aplicação Express diretamente (sem subir a porta HTTP) ou via HTTP real:

- **WB-01** (condição de corrida) — exige duas transações concorrentes reais.
- Comportamento de `prisma.$transaction` em rollback (ex.: se a criação do `Payment` falhar depois do decremento de estoque, o estoque deve voltar) — não testável mockando `tx`, precisa de transação real revertendo.
- Constraint de FK do Postgres (`P2003` em `categoryService.deleteCategory`) — o código trata o erro, mas o erro em si só é gerado pelo banco real.
- TTL efetivo de chaves no Redis (carrinho 30 dias, cache de produto 60s, refresh token 7 dias) — mocks não expiram; precisa de Redis real ou fake com suporte a tempo (ex.: `redis-mock` com controle de clock, se for adotado).

## 7. Critérios de Aceite desta Especificação

- [ ] Script `"test"` em `package.json` corrigido para rodar `jest`.
- [ ] Cada caso da seção 4 (WB-01 a WB-06) implementado como teste automatizado, com comentário indicando que hoje comprova um bug conhecido (não uma correção).
- [ ] Cada linha da tabela da seção 5 implementada como teste unitário isolado (mocks, sem Docker).
- [ ] Casos da seção 6 implementados como testes de integração separados (ex.: sufixo `*.integration.test.js`), rodando apenas quando a stack Docker estiver no ar — não devem bloquear um `npm test` rápido sem infraestrutura.
- [ ] Nenhum teste desta especificação depende da feature ainda não implementada em `FEATURES/REVISAO-E-REENTRADA-DE-ESTOQUE/`.
