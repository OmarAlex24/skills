---
name: cuando-usar-astra
description: "Choose between GPT-6.2 Sol and GPT-6.3 Astra for a coding task, turn a sketch into a working screen, investigate a bug from a recording and estimate the API cost. Use when picking an OpenAI model, planning a long agentic task or comparing Astra with Neon and Fable."
license: MIT
compatibility: "Works with any agent that can read skills. No external dependencies."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/cuando-usar-astra
  install: npx skills add OmarAlex24/skills --skill cuando-usar-astra
  agents: claude-code, codex, cursor, opencode, antigravity
  video: "031-astra-presentacion"
  tags: openai, astra, model-selection, agents, testing
  date: "2026-12-12"
  description_es: "Elige entre GPT-6.2 Sol y GPT-6.3 Astra según el trabajo, convierte un boceto en una pantalla que funciona, investiga una falla con una grabación y calcula el costo."
  summary_es: "Cuándo usar Astra, cuándo basta con Sol y cómo preparar un encargo que se pueda probar."
---

# Cuándo usar GPT-6.3 Astra

Para un cambio puntual, como ajustar el color de un botón, empieza con GPT-6.2 Sol. Usa Astra si el encargo combina varias decisiones de diseño, programación y pruebas, o si necesitas investigar una falla que cruza distintas partes de la aplicación.

## Pasar de un boceto a una pantalla

1. Revisa el boceto y localiza en el proyecto los componentes que ya resuelven parte de la interacción. Aclara qué debe pasar al tocar el botón.
2. Implementa el flujo y pruébalo en la app. Para la reserva del ejemplo, un solo toque debe producir una sola confirmación para el número elegido de pasajeros.
3. Si falla, revisa una grabación con audio cuando la interfaz lo permita. Ubica el momento del toque, escucha la explicación y cuenta las confirmaciones. Distingue una vista duplicada de dos operaciones reales antes de cambiar el código.
4. Reproduce la falla en un entorno de prueba. Corrige la causa y vuelve a ejecutar el recorrido. Entrega evidencia de la pantalla y del resultado.

## Capacidad y costo

A 12 de diciembre de 2026, la [API de Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) ofrece 1,050,000 tokens de contexto total y hasta 128,000 de salida. En la Responses API hay cinco niveles fijos de esfuerzo. Si una tarea exige probar soluciones durante horas, el [modo persistente](https://developers.openai.com/api/docs/guides/model-selection) admite hasta 24 horas como alternativa al esfuerzo fijo. Define antes un criterio de éxito y un límite de gasto.

Para texto en la tarifa estándar de hasta 272,000 tokens de entrada, calcula 8 USD por millón de tokens de entrada sin caché, 0.40 por millón leído de caché y 40 por millón de salida. Si se supera el umbral, consulta la tarifa de contexto largo para la solicitud completa.

En [Terminal-Bench 4.1 según OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/), Astra resolvió el 67.3 % de las tareas a 4.40 USD por tarea, Neon el 61.2 % a 5.82 USD y Fable el 65.8 % a 49.98 USD. Para estimar tu propio gasto, mide una tarea representativa de tu aplicación.
