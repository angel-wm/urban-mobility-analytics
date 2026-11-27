# Vistas analíticas y marts

[Inicio en español](../../README.es.md) · [Referencia detallada en inglés](../analytics_and_marts.md)

Las vistas de `analytics` calculan resultados a partir de staging y sirven de referencia independiente. Las vistas de `marts` presentan resultados de consumo y su implementación optimizada consulta la tabla de hechos y sus dimensiones.

| Vista | Grano principal | Propósito |
| --- | --- | --- |
| `analytics.daily_trip_metrics` | Ejecución y fecha de recogida | Métricas y controles diarios. |
| `analytics.hourly_trip_metrics` | Ejecución, fecha y hora de recogida | Métricas por hora de cada día. |
| `marts.daily_mobility_summary` | Ejecución y fecha de recogida | Comparaciones diarias, acumulados y promedios móviles. |
| `marts.hourly_demand_profile` | Ejecución y hora de recogida | Perfil horario del período con participación, clasificación y métricas de viaje. |

## Elegibilidad y conciliación

Se incluyen cargas completadas y recogidas dentro del mes esperado. Cada ejecución se analiza por separado, para que la muestra y el archivo completo no se sumen como si fueran viajes diferentes. Las métricas de importes negativos y de calidad conservan las condiciones necesarias para la conciliación. Los criterios de las medidas de velocidad se aplican por separado.

La validación del mes completo reconcilió **3.475.204** viajes y **USD 89.004.415,50** en importe neto. El modelo de Power BI documenta su propio denominador para los [promedios diarios y por día de la semana](power_bi_report.md#definiciones-de-métricas).

## Orden y repetición

Crea staging, las [vistas de referencia](../../sql/analytics), los [marts base](../../sql/marts) y el [modelo dimensional](dimensional_model.md). Aplica después las [definiciones optimizadas](../../sql/optimization). Repite las comprobaciones de grano y conciliación después de cambiar la fuente de una vista o su filtro. La [guía local](local_setup.md) reúne los comandos en orden y la [guía de optimización](query_optimization.md) describe las mediciones.
