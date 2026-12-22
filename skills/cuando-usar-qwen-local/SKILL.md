---
name: cuando-usar-qwen-local
description: "Decide when a local open-weights model such as Qwen4-35B-A3B is enough and when to use a frontier model. Check which quantization fits your RAM or VRAM, start it with llama.cpp, connect a coding agent and compare both on the same task. Use when someone asks whether to run an LLM locally, if Qwen 4 fits their Mac or GPU, or if a local model can replace a paid API."
license: MIT
compatibility: "Works with any agent that can read skills. No external dependencies."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/cuando-usar-qwen-local
  install: npx skills add OmarAlex24/skills --skill cuando-usar-qwen-local
  agents: claude-code, codex, cursor, opencode, antigravity
  video: "029-qwen-4-presentacion"
  tags: qwen, local-ai, llama-cpp, quantization, model-selection
  date: "2026-12-08"
  description_es: "Decide cuándo te basta un modelo local como Qwen4-35B-A3B y cuándo conviene uno de frontera. Revisa qué versión cabe en tu memoria, arráncalo con llama.cpp, conéctalo a tu agente y compara los dos con la misma tarea."
  summary_es: "Cuándo te basta Qwen 4 en tu computadora, cómo correrlo y cómo compararlo con un modelo de pago."
---

# Cuándo usar Qwen 4 en tu computadora

Un modelo local no cobra por token y tus datos no salen de tu máquina. A cambio, ocupa memoria y rinde menos en trabajos complejos. Decide por la tarea y comprueba el resultado con una prueba tuya.

| Tarea | Empieza con |
| --- | --- |
| Resumir, clasificar o extraer datos que no deben salir de tu equipo | Modelo local |
| Funciones pequeñas, scripts y borradores fáciles de revisar | Modelo local |
| Trabajar sin conexión | Modelo local |
| Cambios que cruzan muchas partes de un proyecto | Modelo de frontera |
| Diseño visual con mucho detalle o tareas largas sin supervisión | Modelo de frontera |

## Revisa si cabe

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) tiene 35 mil millones de parámetros y activa 3 mil millones por token. Suma una tabla de 20 mil millones que solo se consulta, llamada Engram, y esa parte se puede leer desde el SSD. La licencia es Apache 2.0.

Con la tabla en el SSD, la [guía de Unsloth](https://unsloth.ai/docs/models/qwen4) pide esta memoria. Cuenta RAM más VRAM, o la memoria unificada en una Mac.

| Versión | Memoria | Acierto en su prueba |
| --- | ---: | ---: |
| 2 bits | 12–16 GB | 93,6–94,8 % |
| 3 bits | 17–19 GB | 94,0–94,8 % |
| 4 bits | 21–25 GB | 94,4–95,2 % |
| 8 bits | 41 GB | 94,8 % |
| Sin comprimir | | 95,3 % |

- Deja memoria libre para el sistema y para el contexto. En una tarjeta de 32 GB, empieza con 4 bits. En una Mac de 32 GB, que comparte la memoria con el sistema, empieza con 3.
- La misma guía avisa que las versiones más pequeñas a veces se quedan repitiendo texto. Una prueba general no detecta todos esos fallos, así que prueba con tu tarea.

## Arráncalo

Necesitas una compilación reciente de `llama.cpp`. Este comando de la guía lee la tabla Engram desde el SSD:

```bash
./llama.cpp/llama-server \
    -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_XL \
    --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU \
    --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0
```

La primera vez descarga unos 36 GB: 24,7 de pesos y 11,5 de la tabla. El servidor es compatible con la API de OpenAI, así que puedes conectar un agente que acepte una URL propia. Qwen tiene cuatro niveles de razonamiento: `off`, `low`, `high` (por defecto) y `xhigh`.

## Compara los dos con la misma tarea

1. Elige un trabajo que ya sepas revisar y escribe cómo se comprueba.
2. Dale a cada modelo el mismo encargo, los mismos archivos y las mismas pruebas.
3. Anota si pasó la prueba, cuántas correcciones pidió, cuánto tardó y cuánto costó.
4. Quédate con el local si pasa la prueba sin que tengas que rehacer su trabajo.

## Prompt para tu agente

```text
Quiero saber qué tareas de este proyecto puede resolver un modelo local.
Revisa mi memoria disponible y dime qué versión de Qwen4-35B-A3B cabe.
No descargues ni instales nada todavía.

Elige tres tareas reales del repositorio: una fácil, una media y una difícil.
Para cada una, escribe el encargo y el comando que comprueba el resultado.
Después dame una tabla para comparar el modelo local con el que uso hoy:
pasó o no, correcciones, tiempo y costo.
```

## Qué pasó en el video

Qwen4-35B-A3B escribió el guion y programó los primeros 46 segundos en una Mac M4 Pro con 48 GB. Tardó 21 minutos y 31 segundos en cuatro pasadas, sin gasto de API. El final lo hizo Claude Opus 5.5 para comparar.

La conclusión de esa prueba: para cosas básicas va muy bien, pero en algo tan complejo como un video se nota la diferencia. Es un solo caso, no una medición general.

Datos consultados el 21 de diciembre de 2026. Las guías y las versiones cambian, vuelve a abrirlas antes de instalar.
