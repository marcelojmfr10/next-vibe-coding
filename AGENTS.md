# AGENTS.md — luxe-estate

Landing inmobiliaria con Next.js creada a partir de un diseño.

## Stack

- Next.js 16.1.6
- React 19.2.3
- TypeScript 5
- Tailwind CSS 4

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `next dev` |
| `npm run build` | `next build` |
| `npm start` | `next start` |
| `npm run lint` | `eslint` |

## Estructura

| Ruta | Contenido |
|---|---|
| `app/` | layout y página principal |
| `antigravity/resources/` | HTML de referencia del diseño |

## Arquitectura

- Una sola página (App Router) con Tailwind 4.

## Convenciones

- App Router: carpetas = rutas (`page.tsx`, `layout.tsx`).
- Server Components por defecto; `"use client"` solo si hay estado/eventos.
- Tailwind 4.
- Usar `antigravity/resources/` solo como referencia visual.

Más detalle en [README.md](./README.md).
