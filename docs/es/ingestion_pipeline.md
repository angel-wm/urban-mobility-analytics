# Ingesta de datos crudos

[Inicio en español](../../README.es.md) · [Referencia detallada en inglés](../ingestion_pipeline.md)

## Flujo de carga

1. Descarga el archivo mensual de NYC TLC y guarda el Parquet en `data/raw/`.
2. Lee los metadatos del archivo y comprueba si ya existe una ejecución completada.
3. Registra el intento en `raw.ingestion_log` y obtiene su `ingestion_id`.
4. Lee los grupos de filas del Parquet, prepara las columnas e inserta los registros en `raw.taxi_trips` mediante transacciones.
5. Concilia el total declarado por el Parquet, las filas leídas y las filas guardadas en PostgreSQL. Registra el resultado de la ejecución.

`raw.ingestion_log` guarda el archivo, tipo de taxi, período, tamaño, estado y conteos de la carga. `raw.taxi_trips` guarda una fila por registro y conserva el vínculo con esa ejecución. La preparación de columnas adapta nombres y tipos al esquema SQL. El procesamiento por grupo reduce la memoria necesaria al cargar el mes.

## Idempotencia y fallos

Una carga cuenta como ya completada si coinciden nombre de archivo, tipo de taxi, año, mes y tamaño en bytes. La nueva ejecución queda como `skipped`, con cero filas cargadas, y señala la carga existente. El tamaño sirve para esta comprobación operativa y no identifica el contenido con la fuerza de un checksum.

Si falla una inserción, se revierte la transacción del grupo, se eliminan las filas de los grupos ya guardados para ese mismo `ingestion_id` y se registra el estado `failed` junto con el error. La excepción original vuelve al operador. Un apagado abrupto puede dejar una ejecución en estado `started` y requiere revisión.

## Conciliación y alcance

Para enero de 2025, el Parquet declaró **3.475.226 filas**. Se leyeron e insertaron las mismas **3.475.226**, con cero rechazos. La muestra añade 5.000 filas en una ejecución separada. Los conteos de carga no equivalen a controles de calidad de negocio. Por ejemplo, los viajes fuera del período se conservan en `raw` y se marcan en [staging](staging_model.md).

Usa la [instalación local](local_setup.md) para crear las tablas y ejecutar la carga. Los comandos de comprobación de conexión, lector, muestra y carga mensual están en esa guía.
