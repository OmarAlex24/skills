---
name: anti-slop-repo-audit
description: "Audit a repository to stop AI coding agents from producing and repeating slop, applying Lauren Tan's (@poteto, SpaceXSI Grok Bot) inverse trust pyramid: convert recurring mistakes into deterministic API boundaries, type checks, or lint rules with actionable diagnostics, clean up stale workarounds and misleading comments agents might copy, and wire real runtime verification with concrete proof before merging. Use when the user wants to prevent AI slop, turn repeated chat corrections into lint/CI rules, clean up agent-copied anti-patterns, or set up automated verification for coding agents."
license: MIT
compatibility: "Works with any agent that can read skills. No external dependencies."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/anti-slop-repo-audit
  install: npx skills add OmarAlex24/skills --skill anti-slop-repo-audit
  agents: claude-code, codex, cursor, opencode, antigravity
  video: "027-poteto-sin-slop"
  tags: agents, code-quality, linting, verification, anti-slop, poteto, architecture, ci
  date: "2026-12-04"
  description_es: "Audita tu repositorio para evitar que los agentes de código metan y repitan slop, aplicando la pirámide inversa de confianza de Lauren Tan (@poteto, SpaceXSI): convierte correcciones repetidas en reglas automáticas de tipos o linter con diagnósticos claros, limpia parches y comentarios viejos que otros agentes copian, y arma verificación real en ejecución antes de mezclar."
  summary_es: "Prompt y skill anti-slop basado en la metodología de @poteto (SpaceXSI): audita tu repo, crea reglas automáticas de linter y configura verificación real."
---

# Anti-Slop Repo Audit (basado en `@poteto` · SpaceXSI)

Versión accionable del video **«Tu agente no escribe mal: solo te está copiando»** (`omaralex.dev/es/videos`).

> **Language rule:** answer in the language the user writes in. Keep tool names, file paths, lint rule names, and source citations as they are.

---

## Prompt listo para copiar y pegar a tu agente

Si solo quieres pegarle esto directo a Claude Code, Cursor o Codex en tu repo:

```text
Audita este repositorio con enfoque "anti-slop" (pirámide inversa: API/tipos > linter/CI > verificación en ejecución > prosa). No escribas reglas largas en Markdown todavía. Haz esto en orden:

1. Revisa los últimos 30 commits, archivos más editados y comentarios tipo HACK/TODO/workaround: lista los 5 patrones o errores que más se repiten y que otro agente podría copiar por error.
2. Para cada patrón repetido, propón primero un cambio estructural o una regla determinista (tipos estrictos, frontera de carpetas o regla de linter con un mensaje de error claro que explique qué usar en su lugar).
3. Lista los ejemplos viejos o comentarios engañosos que habría que limpiar del repo para que futuros agentes dejen de imitarlos.
4. Revisa cómo verificamos hoy que la app funciona de verdad (tests, comando reproducible, navegador/CLI) y propón el comando mínimo de verificación que cualquier agente deba correr y adjuntar como evidencia antes de dar una tarea por terminada.

Devuélveme un plan priorizado de menor esfuerzo a mayor impacto y pregúntame qué bloque implementamos primero.
```

---

## Procedimiento para el agente (cuando se invoca como skill)

Sigue este orden estricto — es el mismo orden recomendado por Lauren Tan al cierre de *«All Code Is Slop (Except Mine)»* (`15:11`): **regla determinista primero → limpieza de ejemplos viejos → verificación real → paralelismo solo al final**.

### 1. Diagnosticar qué está enseñando hoy tu codebase
El repositorio es la entrada más grande que ve cualquier agente. Antes de culpar al modelo:
- Inspecciona el historial reciente (`git log -n 30 --oneline`, commits de `fix:` / `revert:`) para detectar fallos recurrentes.
- Busca escapes repetidos: `any` / `@ts-ignore` / `eslint-disable`, timers de parche (`setTimeout` / `requestAnimationFrame` usados para tapar condiciones de carrera), imports que cruzan capas (`server` ↔ `client`, `main` ↔ `renderer`), y comentarios largos que justifican *workarounds*.
- Identifica APIs con demasiados matices donde el agente suele equivocarse (ejemplo real de la charla: `useEffect` en código de producto de React).

### 2. Aplicar la Pirámide Inversa de Confianza
Ordena cada solución de **más confiable y barata** a **más frágil**:
1. **Diseño de API / estructura de carpetas (más fuerte):** vuelve el error difícil o imposible de expresar (p. ej., separar carpetas explícitas por entorno y envolver efectos delicados en APIs internas).
2. **Análisis estático determinista:** tipos estrictos, compilador, analizador de grafo de dependencias y **reglas de linter** cuyo mensaje de diagnóstico le diga al agente *exactamente* por qué falló y qué patrón usar en su lugar (el agente lo ve justo al violar la regla).
3. **Verificación en ejecución:** tests automatizados, scripts CLI reutilizables para ejercitar flujos reales y capturas/logs de evidencia.
4. **Prosa (`AGENTS.md`, `CLAUDE.md`, skills — capa más pequeña):** reservar solo para decisiones de criterio que una máquina no puede comprobar. Nunca acumules párrafos en prosa para tapar algo que debería ser una regla de linter.

### 3. Jardinería (*gardening*): podar ejemplos viejos
Agregar una regla nueva no basta si el repo conserva decenas de ejemplos viejos del anti-patrón: el agente los leerá como convención del proyecto.
- Lista archivos con ejemplos obsoletos o comentarios que racionalizan parches.
- Propón un PR chico y aislado para limpiarlos (o migrarlos) justo después de activar la regla en CI.

### 4. Darle ojos y manos al agente (verificación real)
- Crea o documenta un **mapa de flujos** (*feature map* ligero: qué flujos críticos existen y cómo se ejercitan).
- Asegura un comando único y rápido para validar cambios (lint + typecheck + tests + smoke check real en navegador/CLI si hay UI o API).
- Exige evidencia ejecutable (salida real de comando, captura o grabación) antes de mezclar — revisar evidencia de comportamiento escala mucho mejor que leer mil líneas de diff a ciegas.

---

## Lo que no se afirma (matices verificados)
- **No es magia instantánea:** a Lauren Tan y al equipo de Grok Bot en SpaceXSI les tomó **6 meses** de trabajo en arquitectura, reglas y verificación antes de confiar en que los agentes mezclaran PRs de forma autónoma.
- **El `~0.5%` de *revert rate* mide reversiones** sobre el total del equipo (`11,000 PRs/mes`, de los cuales `3,000` fueron de Lauren Tan); no significa cero bugs (un error corregido en un PR posterior no cuenta como reversión).
- **No prohibir el 100% de comentarios a ciegas:** en Grok Bot prohibieron ~99% de comentarios porque se volvían obsoletos y legitimaban *workarounds*, moviendo esa guía a diagnósticos de linter; mantén comentarios solo cuando una restricción externa real no pueda expresarse en código ni en un check.

## Fuentes verificadas (2026-12-04)
| Qué | Dónde |
|---|---|
| Charla oficial *All Code Is Slop (Except Mine)* — Lauren Tan, SpaceXSI (AI Engineer) | https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine |
| Video oficial en YouTube (descripción y capítulos) | https://www.youtube.com/watch?v=O_zcc6Xl12g |
| Plugin open source `pstack` de `@poteto` | https://github.com/cursor/plugins/tree/main/pstack |
