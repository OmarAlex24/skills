---
name: cdn-backend-audit
description: "Audit a web app's static frontend assets, HTTP Cache-Control headers, and backend/database latency so you separate what belongs in a CDN (static frontend files and public repeatable reads with s-maxage / stale-while-revalidate) from private or transactional routes (sessions, carts, checkouts, mutations) that must bypass shared caches (Cache-Control: private, no-store) and be accelerated at the origin (region placement, database indexes, N+1 query fixes, and application-side caching next to the DB). Use when someone puts a CDN in front of their app expecting checkout/API routes to speed up, wants to prevent cross-user cache leaks, or needs a prioritized CDN vs backend performance audit."
license: MIT
compatibility: "No external dependencies required. Works with Claude Code, Codex, Cursor, OpenCode, and Antigravity."
metadata:
  author: Omar Espinosa
  version: "0.2.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/cdn-backend-audit
  install: npx skills add OmarAlex24/skills --skill cdn-backend-audit
  agents: claude-code, codex, cursor, opencode, antigravity
  tags: cdn, caching, http, cache-control, frontend, backend, database, performance, security
  date: "2026-12-07"
  video: "028-mito-del-cdn"
  description_es: "Audita los archivos fijos de tu frontend, las cabeceras Cache-Control y los cuellos de botella de tu backend para dejar en el CDN solo lo público y repetible, blindar sesiones y carritos con private/no-store contra fugas entre usuarios, y acelerar de verdad tu servidor (región cercana, índices/N+1 y caché junto a tu base de datos)."
  summary_es: "Prompt y skill para separar qué sí va en el CDN (copias públicas), qué nunca debe tocar caché compartida (private, no-store) y cómo acelerar tu backend y base de datos."
---

# CDN vs Backend Audit (El mito del CDN)

Versión accionable del video **«Poner un CDN enfrente no acelera tu servidor»** (`omaralex.dev/es/videos`).

> **Language rule:** answer in the language the user writes in. Keep HTTP header names, directives, file paths, route paths, and source citations as they are.

---

## Modelo mental rápido

Piensa en un CDN como **una fotocopiadora en tu esquina** (un «servidor tonto»):
- **Qué SÍ hace de maravilla:** guarda copias de los archivos fijos de tu frontend (fotos, estilos, bloques de interfaz) y lecturas públicas repetibles, y reparte la misma copia al instante a todos los usuarios.
- **Qué NO hace:** no piensa ni ejecuta tu lógica de negocio, no sabe tu inventario real y **nunca** debe guardar datos privados (sesión, carrito, perfil) porque le entregaría la copia de un usuario a otro.
- **Por qué tu compra sigue lenta:** cada petición privada o escritura hace bypass en el CDN, viaja por la red hasta tu backend, espera a tu base de datos y regresa pasando por el CDN hasta el usuario.

---

## Prompt listo para copiar y pegar a tu agente

Pega esto directo en Claude Code, Cursor o Codex dentro de tu repositorio:

```text
Audita el rendimiento y las cabeceras de caché de este proyecto separando claramente capa CDN (copias públicas en el borde) vs capa Backend (lógica de servidor y base de datos). Hazlo en este orden:

1. Clasifica rutas y activos en 3 grupos:
   - (A) Archivos fijos del frontend (imágenes, estilos CSS, bundles JS, fuentes) versionados con hash → deben servirse con caché larga en CDN (`Cache-Control: public, max-age=31536000, immutable`).
   - (B) Lecturas públicas repetibles (catálogo, landings, artículos sin estado de usuario) → candidatas a caché compartida con `s-maxage` y/o `stale-while-revalidate`, verificando que NO incluyan `Set-Cookie` ni datos de sesión.
   - (C) Rutas privadas o escrituras (login, sesión, carrito, checkout, perfil, `POST`/`PUT`/`PATCH`/`DELETE`) → NUNCA deben guardarse en caché compartida y deben devolver `Cache-Control: private, no-store`.

2. Busca fugas entre usuarios (riesgo crítico): revisa middlewares, handlers y configuración de borde (`next.config.*`, `vercel.json`, `wrangler.*`, `_headers`, `nginx.conf`, reglas de Cloudflare/CloudFront) para detectar cualquier ruta autenticada o personalizada que pudiera terminar cacheada en el CDN por error.

3. Detecta dónde tarda de verdad el backend (viaje de ida + DB + regreso): en las rutas del grupo (C) y lecturas dinámicas frecuentes, identifica los 3 mayores cuellos de botella en el código:
   - Distancia física / región: verifica si el despliegue separa geográficamente a tus usuarios, tu backend y tu base de datos.
   - Consultas lentas: detecta queries `N+1` dentro de loops, filtros (`WHERE`, `JOIN`, `ORDER BY`) sin índice en el esquema/migraciones y lecturas excesivas (`SELECT *`).
   - Caché junto a los datos: señala lecturas repetitivas que convenga guardar en caché de aplicación (Redis o memoria) junto a la base de datos con invalidación controlada.

Devuélveme una tabla priorizada (1. Riesgos de fuga de datos privados, 2. Mayor reducción de espera con menor cambio) y pregúntame qué bloque implementamos primero.
```

---

## Procedimiento para el agente (cuando se invoca como skill)

Ejecuta esta auditoría sin asumir mejoras mágicas del CDN y validando el código real del proyecto:

### 1. Auditar la capa CDN (lo público y repetible)
- **Activos fijos del frontend con hash en el nombre:** confirma `Cache-Control: public, max-age=31536000, immutable`. Si no tienen hash en el nombre de archivo, evita `immutable` y usa TTL corto con revalidación (`ETag` / `Last-Modified`).
- **Lecturas públicas repetibles (sin estado de usuario):** antes de recomendar `public, s-maxage=...` o `stale-while-revalidate`, comprueba que la respuesta sea idéntica para cualquier visitante y que no envíe `Set-Cookie` ni dependa de `Authorization` / cookies de sesión.

### 2. Blindar rutas privadas contra caché compartida
- Revisa todas las rutas con autenticación, cookies de sesión, carrito, inventario transaccional o mutaciones (`POST`, `PUT`, `PATCH`, `DELETE`).
- Confirma que respondan con `Cache-Control: private, no-store` (RFC 9111 §5.2.2) y que ninguna regla global del proxy/CDN (como *Cache Everything* o headers sobrescritos en middleware) las guarde en caché compartida.
- Reporta cualquier coincidencia como **Severidad Crítica (fuga entre usuarios)**.

### 3. Atacar la espera real del viaje al Backend + DB
Cuando una petición pasa de largo por el CDN (`BYPASS` / `DYNAMIC`), la espera depende de la ida, el trabajo en origen y el regreso:
1. **Región y cercanía:** inspecciona archivos de infraestructura (`Dockerfile`, `fly.toml`, `vercel.json`, `render.yaml`, Terraform, variables de conexión de DB) para detectar si backend y base de datos viven lejos de los usuarios o en regiones distintas entre sí (multiplicando cada ida y vuelta de SQL).
2. **Consultas e índices:** busca `await` dentro de `.map()` / `for` (patrón `N+1`), columnas usadas en `WHERE`/`JOIN`/`ORDER BY` sin índice en el esquema o migraciones, y operaciones externas en serie que puedan paralelizarse o sacarse del camino crítico.
3. **Caché junto a la base de datos:** para lecturas dinámicas muy repetidas que no pertenecen a una caché compartida pública (catálogos filtrados, sesiones, permisos, agregaciones), propone caché de aplicación (Redis / memoria) pegada a la DB con política clara de invalidación o TTL.

---

## Matices técnicos verificados (qué NO afirmar)

- **Diferencia `BYPASS` vs `DYNAMIC` (Cloudflare `cf-cache-status`):** peticiones no elegibles por defecto (como un `POST /api/cart`) suelen marcarse `DYNAMIC`; peticiones elegibles donde el origen impidió cachear (p. ej. `Cache-Control: private, no-store`) se marcan `BYPASS`. En ambos casos viajan hasta el origen.
- **`Cache-Control: no-store` no sustituye autenticación ni autorización:** únicamente impide que cachés compartidas o clientes almacenen copias reutilizables de la respuesta.
- **Un CDN sigue aportando valor en apps dinámicas** (terminación TLS más cerca del usuario, absorción de tráfico estático y protección DDoS/WAF), pero **no acelera el cómputo de tu backend ni tus consultas a la base de datos**.

## Fuentes primarias verificadas (2026-12-07)

| Qué | Dónde |
|---|---|
| Cloudflare Cache Docs — *Default Cache Behavior* | https://developers.cloudflare.com/cache/concepts/default-cache-behavior/ |
| Cloudflare Cache Docs — *Origin Cache Control* | https://developers.cloudflare.com/cache/concepts/cache-control/ |
| Cloudflare Cache Docs — *Cloudflare cache responses* | https://developers.cloudflare.com/cache/concepts/cache-responses/ |
| MDN Web Docs — *HTTP caching* | https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching |
| MDN Web Docs — *Cache-Control header* | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control |
| IETF — *RFC 9111: HTTP Caching* | https://www.rfc-editor.org/rfc/rfc9111.html |
