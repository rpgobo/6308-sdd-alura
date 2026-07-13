# Módulo: config

## Objetivo
Centralizar a inicialização de infraestrutura compartilhada por toda a aplicação: banco de dados, cache e logging.

## Responsabilidade Principal
Instanciar e exportar clientes singleton (Prisma, Redis, Winston) consumidos por todos os módulos de domínio.

## Funcionalidade
- `database.js`: instancia o `PrismaClient` usando o adapter `@prisma/adapter-pg` e `DATABASE_URL` do ambiente. Exporta uma instância única, reaproveitada por todos os repositórios.
- `redis.js`: cria e conecta um cliente Redis (`REDIS_HOST`/`REDIS_PORT`), com listeners de `error`/`connect`; conecta imediatamente via IIFE assíncrona no carregamento do módulo.
- `logger.js`: configura Winston com níveis customizados (`error`, `warn`, `info`, `http`, `debug`), nível dinâmico por `NODE_ENV` (`debug` em dev, `warn` em produção), saída em console colorido e em arquivos `logs/error.log` / `logs/all.log`.

## Principais Módulos Acoplados
- Consumido por **todos** os módulos de domínio (`repositories` usam `database.js`; `cart`/`products`/`auth` usam `redis.js`; praticamente todo o projeto usa `logger.js`).
- `redis.js` depende de `logger.js` para logar eventos de conexão/erro.

## Bugs e Débitos Técnicos Identificados
- Conexão do Redis é iniciada de forma assíncrona "fire-and-forget" no carregamento do módulo (IIFE), sem garantir que a conexão esteja pronta antes do primeiro uso — pode causar erros transitórios em cold start sob carga.
- `database.js` e `redis.js` não expõem função de `disconnect`/`shutdown gracioso`, o que pode dificultar testes automatizados e encerramento limpo do processo.
- Diretório `logs/` (usado por `logger.js`) não está declarado/criado explicitamente no repositório nem no `.gitignore` (apenas `*.log` está ignorado) — depende de criação automática pelo Winston/SO.

## Arquivos Críticos
- `database.js` — ponto único de acesso ao Postgres via Prisma.
- `redis.js` — ponto único de acesso ao Redis.

## Pontos de Entrada e Saída
- **Entrada**: variáveis de ambiente (`DATABASE_URL`, `REDIS_HOST`, `REDIS_PORT`, `NODE_ENV`).
- **Saída**: instâncias singleton (`prisma`, `redisClient`, `logger`) importadas via `require()` pelos demais módulos.
