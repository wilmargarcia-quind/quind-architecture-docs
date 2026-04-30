# quind-architecture-docs

Repositorio de documentación técnica de Quind. Es la fuente de verdad para docs, ADRs, onboarding y rutas de carrera del portal Backstage.

## Estructura

```
quind-architecture-docs/
├── docs/          # Guías técnicas generales
├── adr/           # Architecture Decision Records
├── onboarding/    # Pasos de onboarding por rol
└── career-path/   # Rutas de carrera por nivel
```

## Frontmatter requerido

Cada archivo `.md` debe incluir:

```yaml
---
slug: identificador-unico        # requerido
title: Título del documento      # requerido
category: docs|adr|onboarding|career-path
tags: [tag1, tag2]
role_visibility: [Dev, TL, Coordinador, Gerencia]
order: 1                         # opcional, para ordenar dentro de la categoría
# Solo para ADRs:
status: Proposed|Accepted|Deprecated
authors: [github-login]
decision_date: "YYYY-MM-DD"
# Solo para career-path:
role_level: "Dev Jr"|"Dev Sr"|TL|Coordinador
---
```

## Sync con Backstage

El portal Backstage consume este repo en build time vía `DOCS_PATH`. Los cambios en `main` se reflejan en el portal al recibir el webhook de GitHub configurado en Backstage.
