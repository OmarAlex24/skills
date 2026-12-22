---
name: cuando-usar-opus
description: "Decide when a task deserves Claude Opus 5.6 and at which effort level, write a brief that makes the agent test and fix its own work, choose when to split it across subagents, and estimate the API cost. Use when picking a Claude model, planning a long agentic coding task or comparing Opus with Fable, Astra and Neon."
license: MIT
compatibility: "Works with any agent that can read skills. No external dependencies."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/cuando-usar-opus
  install: npx skills add OmarAlex24/skills --skill cuando-usar-opus
  agents: claude-code, codex, cursor, opencode, antigravity
  tags: claude, opus, model-selection, subagents, testing
  date: "2026-12-21"
  video: "033-opus-presentacion"
  description_es: "Decide cuándo encargarle un trabajo a Claude Opus 5.6, con qué nivel de esfuerzo, cómo pedirle que pruebe y corrija su propio resultado, cuándo repartirlo entre subagentes y cuánto cuesta."
  summary_es: "Cuándo usar Opus 5.6, cómo pedirle que pruebe su trabajo y cuánto cuesta."
---

# Cuándo usar Claude Opus 5.6

Usa Opus 5.6 si el trabajo toca varias partes del proyecto, dura mucho o necesita que el agente pruebe lo que hizo. Para un cambio acotado basta un modelo más barato.

| Trabajo | Empieza con |
| --- | --- |
| Corregir un error localizado o generar una función concreta | Claude Sonnet 5.6 |
| Refactor grande, sistema con varias piezas, tarea autónoma de horas | Claude Opus 5.6 |
| Opus en `xhigh` o `max` sigue sin alcanzar en tus pruebas | Claude Fable 5.2 |
| Muchas tareas simples donde importan el precio y la rapidez | Claude Haiku 5.5 |

Es la [recomendación de Anthropic](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) al 21 de diciembre de 2026. Compruébala con una tarea tuya antes de cambiar de modelo.

## Nivel de esfuerzo

Empieza en `medium`, que es el valor por defecto. Baja a `low` si la calidad se mantiene y sube solo cuando la mejora justifique el gasto. Consulta la [guía de esfuerzo](https://platform.claude.com/docs/en/build-with-claude/effort).

## Pedir que pruebe y corrija

1. Escribe en el encargo cómo se sabe que terminó: un comando que debe pasar, una pantalla que debe verse de cierta forma o un número que debe coincidir.
2. Dale una forma de ejecutarlo. Sin acceso a las pruebas o a la aplicación, solo puede opinar sobre su código.
3. Ante una falla, pide reproducirla primero. Después, que encuentre la causa, la corrija y repita **la misma** prueba que falló.
4. Pide la evidencia: la salida del comando o la captura, y qué quedó sin comprobar.

Ejemplo de encargo:

> Al pagar dos veces seguidas se crean dos pedidos. Escribe una prueba que lo reproduzca y enséñame que falla. Corrige la causa, vuelve a correr esa prueba y después la suite completa. Dime qué no pudiste comprobar.

## Repartir entre subagentes

Cada [subagente](https://code.claude.com/docs/en/sub-agents) trabaja en su propio contexto y devuelve un resumen.

- **Reparte** si las partes son independientes, por ejemplo investigar tres módulos, o si la salida es larga y solo necesitas la conclusión.
- **No repartas** un cambio pequeño ni pasos que dependen unos de otros.
- Cada subagente empieza sin conocer la conversación. Pásale el objetivo, los archivos y lo que ya se descartó.
- Cada uno gasta sus propios tokens. Diez subagentes no cuestan lo mismo que uno.

## Calcular el gasto

Cuesta 4 USD por millón de tokens de entrada y 20 USD por millón de salida. La lectura de caché cuesta 0,20 USD por millón. La salida incluye lo que el modelo piensa.

Una sesión con 200 000 tokens de entrada sin caché y 20 000 de salida cuesta 0,80 + 0,40 = **1,20 USD**.

## Comparar con otros modelos

| Prueba | Opus 5.6 | Fable 5.2 | GPT-6.3 Astra | Gemini 4 Neon |
| --- | ---: | ---: | ---: | ---: |
| Terminal-Bench 4.1 (tareas en terminal) | **73,0 %** | 68,0 % | 67,3 % | 65,2 % |
| AutomationBench 1.5 (procesos de negocio) | 63,0 % | 45,0 % | 45,0 % | **71,0 %** |

Son cifras [publicadas por Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), con cada modelo en su esfuerzo más alto disponible. Otros laboratorios publican números distintos para la misma prueba. Elige con la prueba que más se parezca a tu trabajo: para automatizar procesos de negocio, mide también Neon.
