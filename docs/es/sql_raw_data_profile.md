# Perfil SQL de los datos crudos

[Inicio en español](../../README.es.md) · [Referencia detallada en inglés](../sql_raw_data_profile.md)

El perfil describe el archivo completo de taxis amarillos de enero de 2025. En la base usada para la validación, correspondía a la ejecución `ingestion_id = 7`. Usa el registro de ingesta para encontrar la ejecución equivalente en tu base. Los scripts están en [sql/analysis](../../sql/analysis).

## Distribuciones y datos faltantes

| Tipo de pago registrado | Código | Filas |
| --- | --- | ---: |
| Flex Fare | 0 | 540.149 |
| Tarjeta de crédito | 1 | 2.444.393 |
| Efectivo | 2 | 390.429 |
| Sin cargo | 3 | 23.773 |
| En disputa | 4 | 76.481 |
| Desconocido | 5 | 1 |

Las 540.149 filas Flex Fare presentan conjuntamente valores nulos en la cantidad de pasajeros, el código tarifario y el indicador de almacenamiento y envío diferido. El código tarifario 99, presente en 41.963 filas, se documenta como desconocido. Se analiza aparte de los nulos.

## Valores extremos y período

| Condición | Filas |
| --- | ---: |
| Distancia cero | 90.893 |
| Tarifa negativa | 144.118 |
| Importe total negativo | 63.037 |
| Duración no positiva | 2.051 |
| Duración superior a 24 horas | 20 |
| Recogida anterior al mes | 21 |
| Recogida posterior al mes | 1 |
| Recogida dentro del mes | 3.475.204 |

Hay 62.716 filas con ambos importes negativos, 81.402 con tarifa negativa e importe total no negativo y 321 con tarifa no negativa e importe total negativo. Las condiciones se pueden superponer, así que sus conteos individuales no se suman para obtener el número de filas marcadas.

Estas observaciones se usan para definir [reglas de calidad](data_quality_rules.md) y comprobar [staging](staging_model.md). El perfil corresponde a un mes y no permite generalizar frecuencias a otros períodos.
