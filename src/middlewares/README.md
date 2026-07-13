# Módulo: middlewares

## Objetivo
Fornecer comportamentos transversais (cross-cutting) da pipeline HTTP: autenticação, tratamento de erro, logging e validação.

## Responsabilidade Principal
Interceptar requisições/respostas para aplicar segurança, padronizar erros e registrar logs, antes de chegar aos controllers de domínio.

## Funcionalidade
- `authMiddleware.js`: extrai `Bearer token` do header `Authorization`, valida via `verifyAccessToken` (`utils/token.js`) e popula `req.user` (`{ sub, role }`). Lança `AppError` 401 se ausente/inválido.
- `errorHandler.js`: middleware de erro global (4 argumentos), converte qualquer erro em resposta JSON `{ error: { code, message, details, stack? } }`; loga como `error` (>=500) ou `warn` (<500); inclui `stack` apenas em `NODE_ENV=development`.
- `httpLogger.js`: `morgan` configurado para escrever no logger Winston (nível `http`); **ativo apenas em ambiente de desenvolvimento** (`skip` retorna `true` fora de `development`).
- `validateRequest.js`: lê resultado do `express-validator` e lança `AppError` 400 com mapa de mensagens por campo, se houver erros.
- `requestLogger.js`: middleware alternativo de log via `console.log` — **não referenciado em `server.js` nem em nenhuma rota**.

## Principais Módulos Acoplados
- `utils/AppError.js` (usado por `authMiddleware`, `errorHandler`, `validateRequest`).
- `config/logger.js` (usado por `errorHandler` e `httpLogger`).
- `utils/token.js` (usado por `authMiddleware`).
- Aplicado seletivamente por `server.js` (global: `httpLogger`, `errorHandler`) e por rotas individuais (`authMiddleware` aplicado globalmente só em `/cart`; nos demais módulos é aplicado dentro do próprio arquivo de rotas).

## Bugs e Débitos Técnicos Identificados
- **`requestLogger.js` é código morto** — não é importado por nenhum arquivo do projeto (`httpLogger.js`/`morgan` é o que está de fato ativo). Deveria ser removido ou justificado.
- Lógica de autorização por papel (`adminOnly`) está duplicada dentro de `categoryRoutes.js` e `productRoutes.js` em vez de existir como um middleware genérico aqui (ex.: `requireRole.js`).
- `httpLogger` desativado em produção — não há log de requisição HTTP fora do ambiente de desenvolvimento, o que pode dificultar troubleshooting em produção.

## Arquivos Críticos
- `authMiddleware.js` — base de toda a autorização da API.
- `errorHandler.js` — contrato único de erro da API.

## Pontos de Entrada e Saída
- **Entrada**: objeto `req` (headers, params, body) de cada requisição HTTP.
- **Saída**: chamada de `next()` (segue pipeline) ou resposta de erro padronizada; efeito colateral de log.
