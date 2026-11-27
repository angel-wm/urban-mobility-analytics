# Optimización de consultas SQL

[Inicio en español](../../README.es.md) · [Referencia detallada en inglés](../query_optimization.md)

El objetivo era acelerar las vistas diaria y horaria del esquema `marts` y conservar una referencia independiente para verificar el resultado. Las mediciones corresponden a la base local con la muestra y la carga completa de enero de 2025. Los valores de tiempo dependen del equipo, de la caché y del plan elegido por PostgreSQL.

## Cambios evaluados

- El flujo inicial calculaba los agregados a partir de staging. Los planes mostraban un trabajo considerable sobre filas de viaje para devolver pocas filas agregadas.
- Se evaluó el índice de `marts.fact_trip.ingestion_id`. Un subconjunto pequeño puede beneficiarse de un índice aunque una consulta que lee casi toda la tabla siga usando un recorrido secuencial.
- Las vistas de consumo quedaron basadas en hechos y dimensiones. Las vistas de `analytics` conservan la ruta basada en staging para la conciliación.

## Resultados de las mediciones

| Vista | Promedio previo | Promedio optimizado | Reducción |
| --- | ---: | ---: | ---: |
| Resumen diario | 10.930,485 ms | 3.326,081 ms | 69,6 % |
| Perfil horario | 9.643,195 ms | 3.131,517 ms | 67,5 % |

## Cómo reproducir la comprobación

1. Reconstruye la base siguiendo la [guía local](local_setup.md), con la muestra y el archivo mensual para comparar cargas de tamaños distintos.
2. Mide los planes de las vistas base con `EXPLAIN (ANALYZE, BUFFERS)`, filtrando por la ejecución correspondiente.
3. Aplica los [scripts de optimización](../../sql/optimization) después de cargar el modelo dimensional. Repite las consultas con el mismo criterio.
4. Concilia filas elegibles, importes y totales con las [vistas analíticas independientes](analytics_and_marts.md). Las mediciones detalladas y los planes se conservan en la referencia en inglés enlazada arriba.
