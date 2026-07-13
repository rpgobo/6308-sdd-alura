# Módulo: utils

## Objetivo
Fornecer utilitários genéricos reutilizados por toda a aplicação: erro customizado e manipulação de tokens JWT.

## Responsabilidade Principal
`AppError`: representar erros de aplicação com metadados HTTP (status, code, details). `token.js`: gerar e verificar tokens JWT de acesso e refresh.

## Funcionalidade
- `AppError.js`: classe que estende `Error`, adiciona `statusCode`, `code`, `details` e `isOperational`; usada em toda a API para erros previsíveis (validação, autorização, conflito, não encontrado).
- `token.js`: `generateAccessToken`, `generateRefreshToken`, `verifyAccessToken`, `verifyRefreshToken` — encapsulam `jsonwebtoken` com os segredos/expirações vindos de variáveis de ambiente (`JWT_ACCESS_SECRET`, `JWT_ACCESS_EXPIRATION`, `JWT_REFRESH_SECRET`, `JWT_REFRESH_EXPIRATION`).

## Principais Módulos Acoplados
- `AppError.js` é usado por praticamente todos os módulos (`middlewares`, `modules/*`).
- `token.js` é usado por `authMiddleware.js` (verificação) e `authService.js` (geração).

## Bugs e Débitos Técnicos Identificados
- **`verifyRefreshToken` nunca é chamado** em nenhum controller/rota — função implementada mas órfã, evidenciando que o fluxo de refresh token está incompleto (ver módulo `auth`).
- Nenhuma validação de que os segredos JWT tenham comprimento mínimo/robustez antes de assinar tokens (depende inteiramente do valor configurado em `.env`).

## Arquivos Críticos
- `token.js` — toda a segurança de sessão da API depende deste arquivo e dos segredos que ele consome.

## Pontos de Entrada e Saída
- **Entrada**: dados de erro (`AppError`) ou `userId`/`role`/token bruto (`token.js`).
- **Saída**: instância de erro pronta para o `errorHandler`, ou string JWT assinada / payload decodificado.
