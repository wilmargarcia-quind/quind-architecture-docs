---
slug: adr-001-stack-base
title: "ADR-001: Stack base Next.js + Neon + Drizzle"
category: adr
tags: [arquitectura, next.js, postgres, drizzle]
role_visibility: [Dev, TL, Coordinador, Gerencia]
status: Accepted
authors: [wilmargarcia-quind]
decision_date: "2026-01-15"
order: 1
---

# ADR-001: Stack base Next.js + Neon + Drizzle

## Contexto

El equipo de Quind necesita un portal interno (Backstage) para centralizar documentación técnica, ADRs, OKRs y rutas de carrera. El equipo ya vive en GitHub y se busca una solución de bajo costo para el MVP (~80 usuarios internos, <80 USD/mes).

## Decisión

Usar **Next.js 15 App Router** como framework full-stack con:

- **Auth.js v5 + GitHub OAuth** — sin gestión de usuarios propia
- **Neon** (Postgres serverless) + **Drizzle ORM** para datos dinámicos (OKRs)
- **Git** como fuente de verdad para docs (no base de datos)
- **Cloud Run** para compute (min=0, pago por uso)

## Consecuencias

**Positivas:**
- Un solo lenguaje (TypeScript) en todo el stack
- Costo muy bajo en MVP (free tier Neon + Cloud Run min=0)
- Deploy simple via GitHub Actions → Cloud Run

**Negativas:**
- Cold start de ~1-2s en Cloud Run (aceptable para uso interno)
- Docs en Git requieren webhook para revalidación en caliente

## Alternativas consideradas

- **Remix** — descartado por menor ecosistema en el equipo
- **Supabase** — descartado por costo en escala y complejidad adicional
