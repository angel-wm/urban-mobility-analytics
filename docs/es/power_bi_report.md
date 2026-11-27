# Informe de Power BI

[Inicio en español](../../README.es.md) · [English](../power_bi_report.md)

El [proyecto de Power BI](../../powerbi/urban_mobility_analytics.pbip) se abre en Power BI Desktop e importa datos desde PostgreSQL.

## Abrir y actualizar

1. Sigue la [reconstrucción de PostgreSQL](local_setup.md#reconstrucción-completa-de-postgresql) hasta **Aplicar las optimizaciones**. Elige el archivo antes de construir el modelo dimensional.
2. En el `.pbip`, abre **Transformar datos → Editar parámetros** y selecciona `ReportSourceFile`. El valor predeterminado corresponde al archivo mensual completo.
3. Ajusta `PostgreSQLServer` y `PostgreSQLDatabase` si difieren de `localhost:5433` y `mobility_db`. Aplica los parámetros y actualiza el informe. Si se piden credenciales, usa las que configuraste en `.env`.

| Opción | Comandos de carga | `ReportSourceFile` |
| --- | --- | --- |
| Reproducir las capturas | `python -m src.ingestion.download_data`, luego `python -m src.ingestion.load_month` | `yellow_tripdata_2025-01.parquet` |
| Comprobar el informe con la muestra | `python -m src.ingestion.load_sample` | `yellow_tripdata_2025-01_sample.parquet` |

El modelo selecciona la última ingesta completada del archivo. Si no la encuentra en el modelo dimensional, Power Query muestra un error y detiene la actualización. Si cargas otro archivo después de la instalación, vuelve a construir el modelo dimensional antes de actualizar el informe. La vista predeterminada abarca el mes de origen. Los filtros de fecha, proveedor y pago se sincronizan entre páginas.

## Definiciones de métricas

| Etiqueta del informe | Definición |
| --- | --- |
| Total Trips | Filas de hechos del archivo seleccionado con recogida dentro del mes esperado. |
| Net Recorded Trip Amount | Suma de `total_amount` en USD, incluidos los importes negativos. |
| Recorded Tips | Suma de `tip_amount` en USD. |
| Average Recorded Trip Amount | Importe neto registrado dividido entre el total de viajes. |
| Median Trip Distance | Mediana en millas de las distancias registradas no negativas. |
| Median Trip Duration | Mediana en minutos de los viajes con duración positiva. |
| Median Trip Speed | Mediana de la velocidad por viaje en mph, calculada con distancia y duración positivas. |
| Average Daily Trips | Viajes divididos por el número de fechas del calendario dentro de la selección. Cada día de la semana y cada celda del mapa de calor usa el número de apariciones de ese día. |
| Quality Flag Rate | Proporción de viajes con al menos una condición de calidad. |
| Negative Transaction Rate | Proporción de viajes con tarifa o importe total negativo. |

Las condiciones de calidad pueden coincidir. **Missing Trip Attributes** agrupa viajes sin cantidad de pasajeros, código tarifario o indicador de almacenamiento y envío diferido. Los 540.149 registros de enero que cumplen esa condición son Flex Fare. Al pasar el cursor sobre el gráfico por tipo de pago se muestra el tamaño del grupo. Por ejemplo, `Unknown` contiene un solo viaje en enero. Consulta las [reglas de calidad](data_quality_rules.md).

## Comprobaciones con el mes completo

- **Executive Overview** muestra 3.475.204 viajes, USD 89.004.415,50 de importe neto registrado y una distancia mediana de 1,67 mi.
- En **Demand Patterns**, las 267.951 recogidas de las 18:00 divididas entre 31 días dan alrededor de 8.644 viajes diarios a esa hora.
- **Revenue & Quality** muestra un 19,41 % de viajes con alguna marca, un 4,16 % de transacciones negativas y 540.149 viajes con atributos faltantes.

## Renovar las capturas del README

Actualiza el mes completo, restablece los filtros y revisa las tres páginas. En Power BI Desktop usa **Archivo → Exportar → Exportar a PDF**. Convierte las páginas a PNG y recorta cada una hasta el límite del lienzo 16:9, con la barra oscura y el fondo gris pegados a los bordes. Sustituye los archivos en [docs/Images](../Images) y comprueba que las etiquetas sean legibles al ancho del README.
