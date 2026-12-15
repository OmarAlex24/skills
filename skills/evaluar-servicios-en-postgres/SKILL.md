---
name: evaluar-servicios-en-postgres
description: "Review a PostgreSQL shop before adding separate services for catalog data, full-text search, vector search or background jobs. Compare typed tables with JSONB, check indexes and task locking, and decide when a read replica could help."
license: MIT
compatibility: "Works with agents that can read project files. The initial review requires no database connection."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/evaluar-servicios-en-postgres
  install: npx skills add OmarAlex24/skills --skill evaluar-servicios-en-postgres
  agents: claude-code, codex, cursor, opencode, antigravity
  tags: postgresql, jsonb, pgvector, sql, backend
  date: "2026-12-15"
  video: "032-postgres-cuatro-servicios"
  description_es: "Revisa qué partes de una tienda puedes resolver con Postgres. Compara tablas con JSONB, evalúa las búsquedas por texto y por significado, revisa la cola de tareas y decide cuándo conviene una réplica de lectura."
  summary_es: "Evalúa si necesitas servicios separados para el catálogo, las búsquedas y las tareas de una tienda en Postgres."
---

# ¿Qué puede quedarse en Postgres?

Sigue una operación completa, por ejemplo buscar unos audífonos, comprarlos y recibir el comprobante. Identifica qué servicios intervienen, quién escribe cada dato y qué sucede si una parte falla.

## Prompt para tu agente

```text
Revisa cómo mi tienda guarda productos, busca por palabras o por significado
y procesa pedidos. Empieza por el código, el esquema y las migraciones.
No ejecutes SQL ni cambies datos durante esta revisión.

Para cada función, cita los archivos que respaldan tu diagnóstico.
Dime qué dejarías en Postgres, qué cambiarías ahora y qué medirías
antes de añadir otro servicio. Si faltan datos, explica cómo obtenerlos.
Incluye dos casos de prueba: dos procesos que intentan enviar el mismo
recibo y una réplica que todavía muestra la última unidad ya vendida.
```

## Revisa las cuatro decisiones

1. **Catálogo.** Compara las fichas de un teclado, unos audífonos y un monitor. ¿Qué campos usas para ordenar, cobrar o validar todas las ventas? Mantén el nombre y el precio en columnas tipadas. Si agregas una columna por cada característica, tendrás que cambiar la tabla cada vez que llegue una nueva. Para datos específicos como el idioma, la autonomía o las pulgadas, evalúa una columna de [atributos JSONB](https://www.postgresql.org/docs/current/datatype-json.html#JSON-DOC-DESIGN). Define las claves, las unidades y los tipos por categoría. Si un dato necesita restricciones o filtros frecuentes, compara con una columna propia o una tabla por categoría.
2. **Búsqueda por palabras.** Prueba la [búsqueda de texto de Postgres](https://www.postgresql.org/docs/current/textsearch-tables.html) con consultas y documentos en el idioma del catálogo. Evalúa un índice GIN sobre los términos normalizados. Compara los primeros resultados, incluye faltas de ortografía y revisa qué sucede si no hay coincidencias.
3. **Búsqueda por significado.** Comprueba la disponibilidad de [pgvector](https://github.com/pgvector/pgvector). Identifica qué modelo genera los vectores de la pregunta y del producto, sus dimensiones, la métrica de distancia y cuándo se recalculará el catálogo. Prueba «quiero dejar de oír al vecino» y revisa si aparecen productos que realmente ayuden. Compara varias consultas y mide la relevancia de las primeras sugerencias.
4. **Trabajo pendiente.** Guarda el pedido y las tareas de recibo y envío en una transacción. Cada proceso puede reclamar una fila disponible con [FOR UPDATE SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE), marcarla como asignada y confirmar la transacción antes de contactar al proveedor. Define cómo recuperar una tarea abandonada y cómo reintentarla sin duplicar recibos o envíos. Prueba el caso en que el proveedor acepte la operación y el proceso falle antes de guardar el resultado.

## Prueba las cuatro funciones

Este primer ejemplo muestra qué se guarda en cada fila. Al incorporar el monitor, solo cambia el contenido de la última columna. El precio sigue siendo numérico y permite ordenar los tres productos.

```sql
SELECT nombre, precio, atributos
FROM (VALUES
  ('Teclado',   1290.00, '{"idioma": "es", "switch": "rojo"}'::jsonb),
  ('Audífonos', 2490.00, '{"bateria_h": 30, "microfono": true}'::jsonb),
  ('Monitor',  6490.00, '{"pulgadas": 27, "panel": "IPS"}'::jsonb)
) AS productos(nombre, precio, atributos)
ORDER BY precio;
```

Si necesitas validar las pulgadas en cada ficha de monitor, considera una tabla relacionada. Este ejemplo supone que `productos.id` es una clave primaria de tipo `bigint`. El monitor con ID 3 en `productos` conserva ese mismo ID en `monitores`. La clave compartida permite una sola ficha de monitor por producto. La aplicación debe asegurarse de crearla para cada monitor.

```sql
CREATE TABLE monitores (
  id bigint PRIMARY KEY REFERENCES productos(id),
  pulgadas numeric NOT NULL CHECK (pulgadas > 0)
);
```

Prueba con 0 y con 27. La restricción rechaza el primero y acepta el segundo. `NOT NULL` exige un valor. También puedes [validar campos de JSONB mediante restricciones](https://www.postgresql.org/docs/current/ddl-constraints.html). La elección depende de qué datos deban ser obligatorios, cómo cambien y qué consultas necesites hacer.

Para buscar por palabras, supón que `texto` es un `tsvector` del catálogo generado con la configuración `spanish`. [plainto_tsquery](https://www.postgresql.org/docs/current/textsearch-controls.html) normaliza los términos y requiere que aparezcan ambos. Un [índice GIN](https://www.postgresql.org/docs/current/textsearch-indexes.html) sobre `texto` puede acelerar esa coincidencia. Piensa en dos listas de productos, una por término. Unos audífonos con cable y un teclado inalámbrico solo aparecen en una lista cada uno. Los audífonos inalámbricos aparecen en las dos.

```sql
SELECT nombre
FROM productos
WHERE texto @@ plainto_tsquery('spanish', 'audífonos inalámbricos');
```

Ahora prueba «quiero dejar de oír al vecino». Sustituye el texto de búsqueda por esa frase. Si ninguna ficha contiene el término «vecino», la consulta se queda sin resultados. Para probar la búsqueda por significado, calcula los vectores de la pregunta y las fichas con el mismo modelo. En el ejemplo se usa [pgvector](https://github.com/pgvector/pgvector#querying) dentro de Postgres. La aplicación envía en `$1` el vector de la pregunta. El operador `<=>` mide distancia coseno. Los primeros cinco resultados son los de menor distancia entre los candidatos que tienen un vector válido.

```sql
SELECT nombre
FROM productos
WHERE embedding IS NOT NULL
ORDER BY embedding <=> $1
LIMIT 5;
```

En la cola, la siguiente selección forma parte de una transacción. El proceso intenta bloquear una tarea y omite las filas que ya tienen un bloqueo incompatible. Debe marcar la tarea como asignada antes de confirmar. Si no obtiene filas, la cola puede estar vacía o las tareas pendientes pueden estar bloqueadas. Prueba a reclamar el envío desde un segundo proceso mientras el primero mantiene el bloqueo del recibo.

```sql
SELECT id, tipo
FROM tareas
WHERE estado = 'pendiente'
ORDER BY id
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

## Revisa las extensiones disponibles

- Con [pg_cron](https://github.com/citusdata/pg_cron) puedes programar la actualización nocturna del reporte de ventas. Comprueba el horario, la zona horaria y el comportamiento si falla una ejecución.
- Con [PostGIS](https://postgis.net/workshops/postgis-intro/knn.html) puedes ordenar las sucursales por distancia al cliente. Verifica que las coordenadas usen un sistema compatible. La sucursal más cercana en línea recta puede quedar más lejos por carretera.

Confirma que el proveedor de tu base admite cada extensión antes de depender de ella.

## Antes de separar el buscador

Empieza con reglas de integridad, índices adecuados y métricas desde la primera venta. Si el precio debe ser positivo, compruébalo también al escribir el producto. Si las lecturas del catálogo compiten con las compras, revisa primero el plan de las consultas y sus índices.

Evalúa una [réplica de solo lectura de Postgres](https://www.postgresql.org/docs/current/hot-standby.html#HOT-STANDBY-USERS) para búsquedas que admitan datos algo atrasados. La aplicación debe dirigir esas consultas a la réplica. Reserva el inventario en la principal mediante una actualización condicional dentro de la transacción del pedido. Si no hay unidades suficientes, informa al comprador sin cobrar ni generar tareas.

En una prueba controlada, vende la última unidad y comprueba qué ocurre si la réplica aún muestra una disponible. Verifica también el caso de dos compras simultáneas. Mide el retraso de la réplica y define qué hará la tienda si se retrasa demasiado o deja de responder. Ten en cuenta el costo de otra instancia.

## Decide con una prueba de carga

Usa un entorno de prueba autorizado y datos de ejemplo. Mide la latencia de las compras con una carga de referencia y repite con más búsquedas y el mismo volumen de pedidos. Revisa el percentil 95 de las compras, la relevancia de las sugerencias, el tiempo de espera de las tareas y el consumo de recursos. Si la búsqueda deteriora los objetivos de compra, compara optimizar la consulta, añadir una réplica y aislar el buscador.

Entrega una fila por función con el servicio actual, la evidencia, el requisito que debe conservarse, la recomendación y la prueba pendiente. Si propones separar un servicio, explica cómo sincronizar los cambios y cómo volver atrás sin perder pedidos.
