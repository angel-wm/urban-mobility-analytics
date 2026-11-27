# Modelo dimensional

[Inicio en español](../../README.es.md) · [Referencia detallada en inglés](../dimensional_model.md)

El esquema `marts` organiza los registros de `staging.taxi_trips` en un esquema estrella. `marts.fact_trip` tiene **una fila por `raw_trip_id`**. Conserva medidas de viaje, importes, identificadores de zonas e indicadores de calidad. Las fechas y horas de recogida y llegada tienen roles separados sobre las mismas dimensiones.

| Dimensión | Papel |
| --- | --- |
| `dim_ingestion` | Archivo, período, estado y trazabilidad de carga. |
| `dim_date` | Fecha del calendario y atributos para agrupar por día, mes y año. |
| `dim_hour` | Hora del día y franja horaria. |
| `dim_vendor` | Proveedor registrado. |
| `dim_rate_code` | Código tarifario y su descripción. |
| `dim_payment_type` | Tipo de pago. |
| `dim_store_and_fwd` | Indicador de almacenamiento y envío diferido. |

## Población y categorías

La validación original encontró 3.480.226 filas de hechos, con 5.000 de la muestra y 3.475.226 del mes completo. La tabla incluye registros fuera del período y registros con anomalías para poder conciliarlos con staging. Los filtros de elegibilidad se aplican en las capas de consumo. Los valores faltantes se distinguen de un código explícitamente desconocido y de los códigos no reconocidos. Las zonas se conservan mediante sus identificadores del origen.

## Construcción y validación

Ejecuta los [scripts dimensionales](../../sql/dimensional) en orden: crear tablas, cargar dimensiones, cargar hechos y validar. Las comprobaciones comparan conteos entre staging y hechos, evalúan unicidad del grano, verifican vínculos a dimensiones y reconcilian medidas e indicadores. Sigue la [reconstrucción local](local_setup.md) para preparar las capas previas.

Los [marts optimizados](analytics_and_marts.md) agregan desde hechos y dimensiones. El [informe de Power BI](power_bi_report.md) aplica su selección de archivo y período sobre el modelo.
