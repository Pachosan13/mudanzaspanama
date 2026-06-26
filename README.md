# Mudanzas Panamá — sitio web

Sitio en vivo: **https://www.mudanzaspanama.com**

## Qué es este repo
Snapshot **estático (build)** del sitio, espejeado desde el deploy en vivo (Netlify).
SPA en React + Vite. Sirve tal cual desde la raíz; `netlify.toml` maneja el ruteo
client-side (deep links → `index.html`).

## Fuente editable
El código fuente editable (componentes React) vive en **bolt.new** (proyecto
`sb1-auqgppgm`). Este repo es la **salida compilada**, no el fuente. Para editar
contenido a nivel de componentes, usar bolt o extraer el fuente.

## Deploy
Conectar Netlify a este repo (publish dir = `.`). Push a `main` → deploy.

## Cambios
- 2026-06-26 — Removido el chat widget de GoHighLevel del `index.html`.
