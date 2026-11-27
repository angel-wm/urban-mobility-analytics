# Modelo intermedio de viajes

[Inicio en español](../../README.es.md) · [Referencia detallada en inglés](../staging_model.md)

`staging.taxi_trips` combina `raw.taxi_trips` con `raw.ingestion_log` por `ingestion_id`. Conserva el grano de una fila por registro original, añade información de procedencia y expone transformaciones SQL reutilizables.

## Transformaciones

- Conserva los atributos originales y la referencia al archivo, la ejecución y su período.
- Convierte importes a `NUMERIC(12,2)` y conserva los signos originales.
- Deriva `pickup_date`, `pickup_hour` y `trip_duration_minutes`. Calcula `average_speed_mph` únicamente con distancia y duración positivas.
- Traduce códigos a descripciones operativas. Distingue valores ausentes, códigos desconocidos previstos y códigos sin reconocimiento.
- Mantiene marcas separadas para incidencias operativas, condiciones sospechosas, atributos faltantes y transacciones negativas. [Detalle de las reglas](data_quality_rules.md)

## Validación

| Población | Filas en bruto | Filas en staging |
| --- | ---: | ---: |
| Muestra | 5.000 | 5.000 |
| Enero de 2025 | 3.475.226 | 3.475.226 |
| Total de ambas cargas | 3.480.226 | 3.480.226 |

En la carga mensual sin filtrar hubo 2.051 incidencias operativas, 130.003 condiciones sospechosas, 144.439 transacciones negativas y 674.526 registros con alguna marca. El total de Power BI difiere porque el informe excluye las 22 recogidas fuera del período. En staging, 3.382.974 filas calificaron para calcular velocidad y el mismo número obtuvo un valor de velocidad.

El orden de creación está en [instalación local](local_setup.md). Los [scripts de staging](../../sql/staging) contienen la definición de la vista y las consultas de validación de tipos, categorías y marcas. Las capas [analítica](analytics_and_marts.md) y [dimensional](dimensional_model.md) consumen esta vista.
