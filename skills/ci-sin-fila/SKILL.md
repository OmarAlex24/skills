---
name: ci-sin-fila
description: "Find out whether a slow GitHub Actions CI is slow because jobs run long or because they wait in a queue, then fix the right thing: skip what the change does not touch, cache installs, cancel stale runs and merge small jobs. Use when CI takes too long, pull requests wait for runners, or coding agents open more PRs than the CI can take."
license: MIT
compatibility: "Needs the GitHub CLI (gh) signed in with read access to the repo."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/ci-sin-fila
  install: npx skills add OmarAlex24/skills --skill ci-sin-fila
  agents: claude-code, codex, cursor, opencode, antigravity
  tags: ci, github-actions, cache, queue, monorepo
  date: "2026-12-21"
  video: "034-dos-lineas-dos-horas"
  description_es: "Descubre si tu CI de GitHub Actions tarda porque trabaja mucho o porque hace fila, y arregla lo que toca: no revisar lo que no cambió, guardar lo instalado, cancelar corridas viejas y juntar trabajos chicos."
  summary_es: "Cómo saber si tu CI es lento o solo está haciendo fila, y qué arreglar primero."
---

# Tu CI es lento o está haciendo fila

El CI es otra computadora que, cada vez que subes un cambio, lo instala, lo compila y corre tus pruebas. Puede tardar por dos motivos distintos: que el trabajo sea largo o que no haya máquina libre. Se arreglan de forma distinta, así que primero se mide.

El caso del video: un cambio de dos líneas tardó 2 h 28 min. El trabajo más largo corrió 10,6 minutos. Lo demás fue fila.

## 1. Medir

Separa la espera del trabajo en una corrida que se haya sentido lenta. La primera columna son los minutos en fila, la segunda los minutos trabajando.

```sh
gh api "repos/DUEÑO/REPO/actions/runs/ID/jobs?per_page=100" --paginate -q '
  .jobs[] | select(.started_at and .completed_at) |
  [(((.started_at|fromdate)-(.created_at|fromdate))/60*10|round/10),
   (((.completed_at|fromdate)-(.started_at|fromdate))/60*10|round/10), .name] | @tsv' | sort -rn
```

Cuenta también cuántas corridas hay por día. Si creció mucho, la fila viene de ahí.

```sh
gh run list -R DUEÑO/REPO -L 1000 --json createdAt \
  -q '[.[].createdAt[:10]] | group_by(.) | map("\(.[0]) \(length)") | .[]'
```

El primer y el último día salen incompletos. Mide varias corridas y usa la mediana: una sola puede ser un mal día.

| Lo que ves | Empieza por |
| --- | --- |
| Mucha fila, trabajos cortos | Pasos 2, 4 y 5 |
| Poca fila, trabajos largos | Pasos 2 y 3 |
| Las dos cosas | Paso 2, y vuelve a medir |

Cada plan de GitHub tiene un [tope de trabajos a la vez](https://docs.github.com/en/actions/reference/limits). En el gratuito son 20. Si tus agentes abren muchos cambios juntos, lo llenan.

## 2. No revisar lo que no cambió

Si el cambio es un texto, no hace falta probar los pagos.

- Decide **por trabajo**, con un `if`. Un trabajo saltado así cuenta como aprobado.
- Evita `paths` en un workflow obligatorio. Si se salta entero, su revisión se queda en «Pending» y [bloquea el merge](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks).
- En un monorepo, deja que la herramienta calcule lo afectado (por ejemplo `turbo run test --affected`).
- Corre todo en `main` o una vez al día. Es la red por si el filtro se equivoca.

## 3. Guardar lo que ya instalaste

Eso es la caché. La llave debe cambiar solo cuando cambian las dependencias.

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: npm-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}
    restore-keys: npm-${{ runner.os }}-
```

Revisa el registro de dos corridas seguidas: la segunda debe encontrar la caché. GitHub da [10 GB por repo](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) de forma predeterminada y borra lo que lleva más de 7 días sin usarse.

## 4. Cancelar las corridas viejas

Si subes tres veces seguidas, solo importa la última. En `main` conviene dejar que terminen todas.

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}
```

## 5. Juntar trabajos chicos

Cada trabajo pide su propia máquina y vuelve a instalar todo. Diez trabajos de un minuto son diez lugares en la fila.

Júntalos en uno, en una máquina más grande, y corre las tareas en paralelo ahí dentro. Mide la memoria antes: si se queda corta, unas tareas tumban a las otras. Las máquinas grandes suelen cobrarse aparte.

## 6. Comprobar

Repite la medición del paso 1 con varios días de datos y compara medianas. Cambia una cosa a la vez si quieres saber cuál ayudó.

En el caso del video se pasó de una mediana de 58,8 minutos en octubre a 7,9 en diciembre. También hubo un cambio de proveedor, así que no todo se debe a estos pasos.

## Al terminar, el agente entrega

1. La tabla de fila y trabajo, antes y después.
2. Qué cambió y en qué archivo.
3. Qué deja de revisarse en un cambio y dónde se revisa después.
