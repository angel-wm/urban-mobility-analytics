# Instalación local y comandos

[Inicio en español](../../README.es.md) · [English](../local_setup.md)

Los comandos usan PowerShell. Para reconstruir el proyecto necesitas Docker Compose, un entorno de Python y la configuración local de PostgreSQL.

## Reconstrucción completa de PostgreSQL

### 1. Clonar el repositorio

```powershell
git clone https://github.com/angel-wm/urban-mobility-analytics.git
cd urban-mobility-analytics
```

### 2. Crear el archivo de entorno

Copia la plantilla y configura las credenciales locales de PostgreSQL en `.env`.

```powershell
Copy-Item .env.example .env
```

### 3. Crear y activar el entorno de Python

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 4. Instalar las dependencias

Usa el archivo de dependencias con versiones fijadas.

```powershell
python -m pip install --upgrade pip
pip install -r requirements-lock.txt
```

### 5. Iniciar PostgreSQL

Arranca el servicio y comprueba el estado del contenedor.

```powershell
docker compose up -d
```

```powershell
docker compose ps
```

### 6. Crear los esquemas y las tablas crudas

Si cambiaste el usuario o la base de datos en `.env`, ajusta también los argumentos de `psql`.

```powershell
Get-Content -Raw .\sql\init\01_create_schemas.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db

Get-Content -Raw .\sql\ddl\01_create_raw_tables.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db
```

### 7. Cargar los datos

La muestra basta para validar la base. Para reproducir las capturas, descarga y carga también el archivo mensual antes de construir las capas SQL.

```powershell
python -m src.ingestion.load_sample
```

```powershell
python -m src.ingestion.download_data
python -m src.ingestion.load_month
```

### 8. Crear la capa de staging

```powershell
Get-Content -Raw .\sql\staging\01_create_staging_taxi_trips.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db
```

### 9. Crear las vistas analíticas

```powershell
Get-Content -Raw .\sql\analytics\01_create_daily_trip_metrics.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db

Get-Content -Raw .\sql\analytics\03_create_hourly_trip_metrics.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db
```

### 10. Crear los marts base

```powershell
Get-Content -Raw .\sql\marts\01_create_daily_mobility_summary.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db

Get-Content -Raw .\sql\marts\03_create_hourly_demand_profile.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db
```

### 11. Construir el modelo dimensional

```powershell
Get-Content -Raw .\sql\dimensional\01_create_dimensional_tables.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db

Get-Content -Raw .\sql\dimensional\02_load_dimensions.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db

Get-Content -Raw .\sql\dimensional\03_load_fact_trip.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db
```

### 12. Aplicar las optimizaciones

Aplica estos scripts después de crear el modelo dimensional. Las vistas finales consultan la tabla de hechos.

```powershell
Get-Content -Raw .\sql\optimization\01_create_query_optimization_indexes.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db

Get-Content -Raw .\sql\optimization\02_optimize_mart_views.sql |
    docker compose exec -T db psql `
        -v ON_ERROR_STOP=1 `
        -U mobility_user `
        -d mobility_db
```

### 13. Validar el modelo completo

La integración verifica los esquemas, el grano, la conciliación de conteos y la integridad referencial.

```powershell
python -m pytest -m integration -v
```

## Comandos principales

**Comprobar la conexión**

```powershell
python -m src.check_connection
```

**Descargar enero de 2025**

```powershell
python -m src.ingestion.download_data
```

**Comprobar el lector Parquet**

```powershell
python -m src.ingestion.check_parquet_reader
```

**Cargar la muestra**

```powershell
python -m src.ingestion.load_sample
```

**Cargar el mes completo**

```powershell
python -m src.ingestion.load_month
```

**Verificar la ingesta mensual**

```powershell
python -m src.ingestion.check_month_ingestion
```

**Ejecutar pruebas unitarias**

```powershell
python -m pytest -v
```

**Ejecutar pruebas de integración**

```powershell
python -m pytest -m integration -v
```

**Ejecutar controles de calidad de código**

```powershell
ruff check src tests
ruff format --check src tests
```

## Documentación relacionada

- [Pruebas automatizadas](automated_tests.md)
- [Integración continua](continuous_integration.md)
- [Ingesta de datos](ingestion_pipeline.md)
- [Parámetros y actualización de Power BI](power_bi_report.md#abrir-y-actualizar)
