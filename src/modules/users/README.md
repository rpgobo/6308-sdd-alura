# Módulo: users

## Objetivo
Gerenciar dados cadastrais de usuários.

## Responsabilidade Principal
Consulta, atualização e remoção de perfil, com controle de acesso (próprio usuário ou `ADMIN`). Também serve como **repositório compartilhado** consumido pelo módulo `auth`.

## Funcionalidade

| Endpoint | Método HTTP | Autenticação | Descrição |
|---|---|---|---|
| `/api/v1/users/:id` | GET | Sim | Retorna o perfil (sem senha). Usuário comum só pode consultar o próprio ID; `ADMIN` pode consultar qualquer um. |
| `/api/v1/users/:id` | PUT | Sim | Atualiza dados do perfil; mesma regra de acesso do `GET`. Remove `role` do payload se quem faz a requisição não for `ADMIN`. |
| `/api/v1/users/:id` | DELETE | Sim | Remove o usuário; mesma regra de acesso do `GET`. |

## Principais Módulos Acoplados
- `config/database.js` (Prisma) via `userRepository.js`.
- `modules/auth/authService.js` — **consome `userRepository` diretamente** (acoplamento cross-module de entrada; `users` não depende de `auth`, mas é dependido por ele).
- `middlewares/authMiddleware.js` — todas as rotas protegidas.
- `utils/AppError.js`.

## Bugs e Débitos Técnicos Identificados
- **Falha de segurança**: `updateUser` não hasheia senha se o payload de `PUT /:id` contiver `password` — comentário no código admite que o hashing foi "omitido por brevidade". Risco de gravar senha em texto plano.
- Verificação de permissão duplicada em dois lugares com pequenas diferenças: `userController.getProfile` responde `403` diretamente com formato `{ error: { message } }` (fora do padrão), enquanto `userService.updateUser`/`deleteUser` lançam `AppError` no formato padrão `{ error: { code, message } }`.
- Não há endpoint de listagem (`GET /users`) exposto em `userRoutes.js`, embora `userRepository.findAll` exista implementado e não seja usado por nenhum controller (código morto parcial).

## Arquivos Críticos
- `userService.js` — regra de autorização (self-or-admin) e proteção contra auto-alteração de `role`.
- `userRepository.js` — usado tanto por este módulo quanto por `auth`.

## Pontos de Entrada e Saída
- **Entrada**: `GET /api/v1/users/:id`, `PUT /api/v1/users/:id`, `DELETE /api/v1/users/:id` (autenticadas).
- **Saída**: `{ data: user }` (sem campo `password`); `204` em delete.
