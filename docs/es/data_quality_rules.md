# Reglas de calidad de datos

[Inicio en español](../../README.es.md) · [Referencia detallada en inglés](../data_quality_rules.md)

La carga conserva los datos originales. Las marcas de calidad permiten medir las anomalías y aplicar criterios de inclusión diferentes según la métrica. Un viaje puede tener varias marcas y seguir siendo apto para ciertos análisis.

## Reglas en staging

| Condición | Tratamiento |
| --- | --- |
| Falta una fecha u hora de origen | Marca de incidencia operativa. |
| La duración es cero o negativa | Marca de incidencia operativa. Se excluye del análisis de velocidad. |
| La duración supera 24 horas | Se marca como condición sospechosa. |
| La distancia es negativa | Marca de incidencia operativa. |
| La distancia es cero | Se marca como condición sospechosa y se excluye del análisis de velocidad. |
| La recogida cae fuera del mes de ingesta | Se conserva en bruto y se excluye de las vistas analíticas del período. |
| Falta el número de pasajeros, el código tarifario o el indicador de envío diferido | Se activa `has_missing_trip_attributes`. |
| La tarifa o el importe total es negativo | Se marca como transacción negativa. Los importes negativos se conservan para conciliar el total neto. |
| Código de categoría fuera de los valores reconocidos | Se mantiene el valor y se marca como no reconocido. Un valor ausente y un código documentado como desconocido se distinguen. |

El cálculo de velocidad requiere distancia y duración positivas. Los importes del origen se estandarizan a `NUMERIC(12,2)` en SQL. El indicador `has_any_quality_flag` supervisa las condiciones detalladas sin convertirlas en categorías excluyentes.

## Atributos faltantes en Flex Fare

En enero se encontraron **540.149** filas con `payment_type = 0` y sin número de pasajeros, código tarifario ni indicador de almacenamiento y envío diferido. Se incluyen en la tasa general de marcas y aparecen como condición separada en [Power BI](power_bi_report.md). Por sí sola, la ausencia de esos atributos no activa la marca de condición sospechosa.

## Casos exploratorios y límites

La detección de duplicados exactos, velocidades superiores a 80 mph, distancias superiores a 100 o 1.000 millas, importes mayores que 1.000, límites de pasajeros y validación de zonas todavía no son reglas definitivas. Las observaciones de la exploración inicial y las validaciones del mes completo tienen universos distintos. Consulta el [perfil SQL](sql_raw_data_profile.md) y el [modelo intermedio](staging_model.md) para ver sus respectivos conteos.
