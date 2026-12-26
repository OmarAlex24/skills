---
name: cuando-usar-helium
description: "Decide when to use Gemini Helium (gemini-helium), pick the right thinking level (minimal, low, medium, high, xhigh), compare verified API prices and Artificial Analysis xhigh results against Hydrogen and Neon, and split work across parallel subagents. Use when choosing a Gemini model, dialing latency or cost down, or pairing Helium with Neon or Carbon."
license: MIT
compatibility: "Works with any agent that can read skills. No external dependencies."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/cuando-usar-helium
  install: npx skills add OmarAlex24/skills --skill cuando-usar-helium
  agents: claude-code, codex, cursor, opencode, antigravity
  tags: gemini, helium, model-selection, thinking-level, cost
  date: "2026-12-25"
  video: "037-gemini-helium-presentacion"
  description_es: "Decide cuándo usar Gemini Helium (gemini-helium), qué nivel de pensamiento elegir (minimal a xhigh), cuánto cuesta frente a Hydrogen y Neon, y cuándo repartir trabajo en subagentes paralelos."
  summary_es: "Cuándo usar Gemini Helium, sus cinco niveles de pensamiento y su precio real."
---

# Cuándo usar Gemini Helium (`gemini-helium`)

Resumen práctico basado en la documentación oficial de Google AI Studio y mediciones de Artificial Analysis al 25 de diciembre de 2026.

## Qué es

**Gemini Helium** es el modelo rápido y eficiente de Google (sucesor de Gemini Hydrogen) pensado para alto volumen, subagentes en paralelo, uso de computadora y tareas de programación del día a día.

- **Ventana de contexto unificada:** `1,048,576` tokens (compartida entre entrada y salida; `65,536` tokens de salida síncrona por defecto).
- **Modalidades de entrada:** texto, imagen, audio, video (`processing: "auto"` por defecto) y documentos (PDF renderizado a imágenes de 288 DPI por defecto). Salida: texto.
- **Caché de contexto:** implícita únicamente (no soporta caché explícita).

## Cuándo subir o bajar `thinking_level`

Helium incluye **cinco niveles configurables** (arranca en `high` por defecto):

| Nivel | Uso recomendado |
| --- | --- |
| `minimal` | Chat ultra rápido, extracción, clasificación y turnos donde manda la latencia. |
| `low` | Procesamiento de alto rendimiento que aún necesita razonamiento ligero. |
| `medium` | Programación interactiva, prototipado de UI y llamadas a herramientas sensibles al tiempo. |
| `high` *(defecto)* | La mayoría de las tareas: código complejo, agentes, herramientas y análisis multimodal. |
| `xhigh` | Problemas difíciles de varios pasos donde `high` se queda corto. |

> **Cuidado con `xhigh`:** Artificial Analysis lo marca como muy verboso (~166k tokens de salida por tarea frente a una mediana de 62.8k). Úsalo cuando realmente aporte valor; para iteraciones normales, `medium` o `high` suelen dar mejor relación velocidad/costo.

## Precios de API (USD por millón de tokens)

| Modelo | Entrada | Salida | Caché (lectura) |
| --- | --- | --- | --- |
| **Gemini Helium** | **$1.50** | **$7.50** | **$0.075** (−95 %) |
| Gemini 4 Neon | $3.00 | $15.00 | — |
| Gemini 4 Carbon | $4.00 | $20.00 | — |
| Gemini 3.5 Flash-Lite | $0.30 | $2.50 | — |

Los tokens de pensamiento se facturan como tokens de salida. Helium también ofrece **nivel gratis** en Google AI Studio y en la API (en el nivel gratis, Google puede usar los datos para mejorar sus productos; en el nivel de pago, no).

## Comparación en Artificial Analysis (todos en `xhigh`, 2026-12-25)

| Modelo | Intelligence Index | Costo medio / tarea | Tiempo / tarea |
| --- | ---: | ---: | ---: |
| Gemini 4 Hydrogen | 51 | $3.74 | 13.9 min |
| **Gemini Helium** | **55** | **$3.80** | **12.0 min** |
| Gemini 4 Neon | 59 | $7.54 | 20.7 min |

## Regla práctica de uso

1. Usa **Helium en `high` o `medium`** para ejecución rápida, código acotado, pruebas y subagentes paralelos.
2. Reserva **Helium en `xhigh`** para depuración difícil o tareas de varios pasos.
3. Si necesitas la máxima inteligencia de la familia Google en diseño o arquitectura compleja, combina **Neon** o **Carbon** con **Helium** como ejecutor paralelo (exactamente la mitad de costo por token que Neon).
