---
slug: stack-tecnico
title: Stack tecnológico Quind
category: docs
tags: [stack, arquitectura, next.js, typescript]
role_visibility: [Dev, TL, Coordinador, Gerencia]
order: 1
---

# Stack tecnológico Quind

## Frontend / BFF

- **Next.js 15** App Router con React Server Components
- **TypeScript** strict mode
- **Auth.js v5** (NextAuth) con GitHub OAuth

## Base de datos

- **Drizzle ORM** — TypeScript-first, sin magia
- **Neon** — Postgres serverless (free tier MVP)

## Infraestructura

- **Cloud Run** — min=0, max=3 instancias (cold start ~1-2s aceptable)
- **Secret Manager** — credenciales y API keys
- **GitHub Actions** — CI/CD hacia Artifact Registry → Cloud Run

## Diagramas

- **Mermaid** — renderizado client-side
- **Kroki** — proxy self-hosted para PlantUML, Graphviz, Ditaa

## Testing

- **Vitest** — unit e integración
- Cobertura mínima: 80% en lógica de dominio y aplicación
