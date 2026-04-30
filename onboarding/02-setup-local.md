---
slug: onboarding-setup-local
title: Setup del entorno local
category: onboarding
tags: [onboarding, setup, desarrollo]
role_visibility: [Dev, TL, Coordinador, Gerencia]
order: 2
---

# Setup del entorno local

## Requisitos

- **Node.js** 20 LTS
- **Git** 2.40+
- **gh** CLI (GitHub CLI)

## Instalar dependencias

```bash
npm install
```

## Variables de entorno

Copia `.env.example` a `.env.local` y completa los valores:

```bash
cp .env.example .env.local
```

Variables requeridas para desarrollo:

| Variable | Descripción |
|---|---|
| `AUTH_GITHUB_ID` | Client ID del OAuth App de GitHub |
| `AUTH_GITHUB_SECRET` | Client Secret del OAuth App |
| `AUTH_SECRET` | Secreto JWT (genera con `openssl rand -base64 32`) |
| `DOCS_PATH` | Ruta al repo clonado de `quind-architecture-docs` |

## Correr en desarrollo

```bash
npm run dev
```

La app queda disponible en `http://localhost:3000`.

## Tests

```bash
npm test              # todos los tests
npm run test:coverage # con reporte de cobertura
```
