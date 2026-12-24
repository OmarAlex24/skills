---
name: elegir-esfuerzo
description: "Pick the effort level (low, medium, high, xhigh, max) for a Claude coding task instead of leaving it on max, and measure on your own repo whether a higher level changes the result. Use when an agent feels slow or expensive, when someone runs everything on max, or before changing a default effort level."
license: MIT
compatibility: "Commands are for Claude Code. The measuring method works with any coding agent that has effort levels. Needs git."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/elegir-esfuerzo
  install: npx skills add OmarAlex24/skills --skill elegir-esfuerzo
  agents: claude-code, codex, cursor, opencode, antigravity
  tags: claude, effort, cost, model-selection, evals
  date: "2026-12-22"
  video: "035-modelo-en-maximo"
  description_es: "Elige el nivel de esfuerzo (low, medium, high, xhigh, max) según la tarea, en vez de dejar todo en max, y mide en tu propio proyecto si subirlo cambia el resultado."
  summary_es: "Cuándo subir el esfuerzo del modelo, cuándo es tirar tiempo y cómo medirlo en tu proyecto."
---

# Elegir el nivel de esfuerzo

El esfuerzo le dice al modelo cuánto trabajo quieres que le dedique a una tarea: cuánto piensa, cuánto revisa y cuántas herramientas usa. Subirlo gasta más tiempo y más tokens. No siempre cambia el resultado.

## Qué nivel usar

| Nivel | Úsalo para |
| --- | --- |
| `low` | Cambios pequeños que vas a revisar tú: un nombre, un texto, un color |
| `medium` | El trabajo de todos los días con un alcance claro. Es el valor por defecto de Opus 5.6, Sonnet 5.6 y Haiku 5.5 |
| `high` | Cuando hay que verificar o es fácil que haya casos raros, por ejemplo un error en código que ya existe |
| `xhigh` | Trabajo largo y difícil: migraciones, permisos, cambios que tocan muchas partes |
| `max` | Donde equivocarse sale caro y puedes esperar: pagos, seguridad, producción. Compáralo antes con `xhigh`, porque a veces no mejora |

La tabla resume la [guía de Claude Code](https://code.claude.com/docs/en/model-config) y la [de la API](https://platform.claude.com/docs/en/build-with-claude/effort). Los ejemplos de `xhigh` y `max` son criterio nuestro. La primera avisa que `max` puede dar mejoras cada vez menores y pensar de más, y pide probarlo antes de usarlo para todo.

**Regla corta:** empieza en `medium`, comprueba el resultado y sube un nivel solo si falla. Si subir no lo arregla, el problema suele ser el encargo: falta contexto o no está claro qué es «terminado».

## Cambiarlo en Claude Code

- `/effort medium` lo fija para el modelo activo. `/effort` sin nada abre el selector.
- `claude --effort high` lo cambia solo en esa sesión.
- En una skill o un subagente se pone `effort:` en su encabezado, así cada trabajo lleva el suyo.
- `ultrathink` dentro de un mensaje pide pensar más en ese turno, sin cambiar el nivel de la sesión.

El mismo nombre no significa lo mismo en dos modelos distintos. Al cambiar de modelo, vuelve a medir.

## Medirlo en tu proyecto

1. Elige dos tareas reales: una fácil y una que ya te haya dado problemas.
2. Escribe **antes** cómo se sabe que quedó bien: un comando que pasa o falla. Guárdalo fuera de la carpeta que ve el agente.
3. Haz una copia limpia del proyecto para cada intento. No reutilices una carpeta ya tocada.
4. Corre cada tarea en `medium` y en el nivel que quieras comparar, con el mismo mensaje. Al menos tres veces por nivel: una sola corrida puede ser suerte.

   ```sh
   claude -p "TU TAREA" --effort medium --output-format json --max-budget-usd 5 > medium-1.json
   ```

   El archivo trae la duración (`duration_ms`), el costo (`total_cost_usd`) y la respuesta (`result`).
5. Corre tu comprobación sobre cada copia y anota si pasó.
6. Compara la mediana de tiempo y costo de los intentos, y cuántos pasaron.

Si los dos niveles pasan lo mismo, quédate con el más bajo. Si el más alto pasa más veces, ya sabes para qué tipo de tarea vale la pena.

## Lo que salió en el video

| Tarea | Nivel | Intentos correctos | Tiempo: mediana (mínimo a máximo) | Costo: mediana |
| --- | --- | --- | --- | --- |
| Cambiar el color de un botón | `medium` | 5 de 5 | 9,8 s (8,7 s a 16,0 s) | 0,06 USD |
| Cambiar el color de un botón | `max` | 5 de 5 | 45,4 s (38,4 s a 1 min 20 s) | 0,21 USD |
| Arreglar una tienda que a veces cobra doble | `medium` | 5 de 5 | 1 min 14 s (1 min 7 s a 1 min 22 s) | 0,29 USD |
| Arreglar una tienda que a veces cobra doble | `max` | 5 de 5 | 10 min 3 s (8 min 39 s a 14 min 21 s) | 2,15 USD |

`max` sí hizo algo de más en la tarea difícil. En sus cinco intentos simuló entre 4,000 y 20,000 pedidos para confirmar su arreglo y avisó de otro error que nadie le pidió buscar. En `medium` no reportó ninguna de las dos cosas. Los dos arreglos aguantaron después la misma clase de simulación, sin cobrar de más.

Es una prueba chica: dos tareas, un solo modelo y un proyecto pequeño. No dice que `max` nunca ayude. En [las pruebas de Anthropic](https://claude.dev/blog/spending-your-effort/) con tareas mucho más difíciles, Fable 5.1 resolvió 140 de 370 intentos en `low` y 214 en `max`, en buena parte porque se le escaparon menos casos raros.

## Al terminar, el agente entrega

1. La tabla de tiempo, costo y aciertos por nivel.
2. El nivel que recomienda para cada tipo de tarea y por qué.
3. Qué no se pudo comprobar.
