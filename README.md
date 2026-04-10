# LibVercel

Bridge web minima para o callback de autenticacao do Galas Lib.

## Objetivo

Receber o retorno do Supabase OAuth em uma URL publica e redirecionar imediatamente para o app mobile via `telefone-reader://google-auth`.

## Deploy

Este repositorio pode ser publicado diretamente na Vercel.

Rotas esperadas:

- `/`
- `/oauth/callback`

Ambas apontam para a mesma pagina estatica de bridge.
