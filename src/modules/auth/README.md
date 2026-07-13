# Módulo: auth

## Objetivo
Autenticar e registrar usuários, emitindo tokens JWT (access e refresh).

## Responsabilidade Principal
Cadastro de conta (`register`) e login (`login`), incluindo hash de senha e emissão/persistência de tokens.

## Funcionalidade

| Endpoint | Método HTTP | Autenticação | Descrição |
|---|---|---|---|
| `/api/v1/auth/register` | POST | Não | Valida payload (`authValidators`), verifica email único, gera hash bcrypt da senha, cria usuário via `userRepository`, gera access/refresh token e salva refresh token no Redis (`refresh:<userId>`, TTL 7 dias). |
| `/api/v1/auth/login` | POST | Não | Valida credenciais (bcrypt compare), gera novo par de tokens (access/refresh) e atualiza refresh token no Redis. |

## Principais Módulos Acoplados
- `modules/users/userRepository.js` — **acoplamento direto cross-module**; `auth` não tem repository próprio, usa o repository de `users`.
- `config/redis.js` — persistência do refresh token.
- `utils/token.js` — geração/verificação de JWT.
- `utils/AppError.js` — erros padronizados.
- `middlewares/validateRequest.js` — usado nas rotas via `authValidators`.

## Bugs e Débitos Técnicos Identificados
- Refresh token é gerado e salvo, mas **não existe rota `/refresh` nem `/logout`** — `verifyRefreshToken` (em `utils/token.js`) nunca é chamado.
- `register` aceita `role` diretamente do payload sem restringir quem pode criar um `ADMIN` — risco de auto-promoção.
- Falta de repository próprio (`authRepository`) quebra a simetria de camadas usada pelos demais módulos.

## Arquivos Críticos
- `authService.js` — concentra toda a regra de negócio de autenticação.
- `authRoutes.js` — expõe as duas únicas rotas do módulo.

## Pontos de Entrada e Saída
- **Entrada**: `POST /api/v1/auth/register`, `POST /api/v1/auth/login` (rotas públicas, sem `authMiddleware`).
- **Saída**: `{ data: { user, tokens: { accessToken, refreshToken } } }`; grava refresh token no Redis como efeito colateral.
