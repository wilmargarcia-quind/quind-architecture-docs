---
slug: adr-002-rbac-github-teams
title: "ADR-002: RBAC basado en GitHub Teams"
category: adr
tags: [seguridad, rbac, github-teams, autenticación]
role_visibility: [TL, Coordinador, Gerencia]
status: Accepted
authors: [wilmargarcia-quind]
decision_date: "2026-01-20"
order: 2
---

# ADR-002: RBAC basado en GitHub Teams

## Contexto

El portal necesita control de acceso por rol (Dev, TL, Coordinador, Gerencia). La organización ya gestiona equipos en GitHub, por lo que centralizar el RBAC ahí elimina un sistema de usuarios propio.

## Decisión

Mapear GitHub Teams a roles de aplicación en el momento del login OAuth:

| GitHub Team | Rol |
|---|---|
| `quind/dev` | Dev |
| `quind/tech-leads` | TL |
| `quind/coordinadores` | Coordinador |
| `quind/gerencia` | Gerencia |

El rol se persiste en el JWT cifrado (cookie de sesión) — sin consulta a base de datos en cada request.

## Consecuencias

**Positivas:**
- Sin base de datos de usuarios ni panel de administración
- Alta y baja de acceso gestionada desde GitHub (fuente de verdad existente)

**Negativas:**
- Cambios de rol requieren re-login (JWT no se actualiza en caliente)
- Depende de que los Teams estén bien configurados en la org GitHub
