# Urban Mobility Analytics Pipeline

[English](README.md) · **Español**

[![Integración continua en main](https://github.com/angel-wm/urban-mobility-analytics/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/angel-wm/urban-mobility-analytics/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush) [![Última versión publicada](https://img.shields.io/github/v/release/angel-wm/urban-mobility-analytics?logo=github)](https://github.com/angel-wm/urban-mobility-analytics/releases/latest) [![Python 3.12 comprobado en CI](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](.github/workflows/ci.yml) [![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-blue)](LICENSE)

Proyecto de portafolio de ingeniería y análisis de datos de principio a fin. Usa registros de viajes de taxis amarillos de Nueva York, Python, PostgreSQL, Docker, SQL, pytest, GitHub Actions y Power BI.

**Estado: terminado y publicado.** El análisis de los viajes de enero de 2025 incluye ingesta, modelado y optimización en SQL, pruebas con pytest, GitHub Actions y el panel de Power BI.

[Inicio rápido](#inicio-rápido) · [Dashboard de Power BI](#dashboard-de-power-bi) · [Arquitectura](#arquitectura)

## Qué demuestra el proyecto

- Ingesta idempotente de archivos Parquet con registro de ejecuciones y conciliación de filas.
- Conservación de los datos originales y clasificación explícita de anomalías.
- Vistas analíticas en PostgreSQL, vistas de consumo y un esquema estrella con un registro por fila de origen.
- Optimización medida de consultas y validación independiente de los resultados.
- Pruebas unitarias y de integración, tanto localmente como en GitHub Actions.
- Un informe de tres páginas en formato Power BI Project (`.pbip`).

## Alcance de los datos

| Elemento | Alcance |
| --- | --- |
| Fuente | Taxis amarillos de NYC TLC, enero de 2025 |
| Registros del archivo mensual | 3.475.226 |
| Muestra de desarrollo versionada | 5.000 filas |
| Tabla de hechos | 3.480.226 filas, incluida la muestra y la carga mensual |
| Pruebas | 33 unitarias y 9 de integración con PostgreSQL |

El Parquet mensual completo se descarga por separado. La muestra permite reconstruir las capas SQL y ejecutar la integración con un volumen reducido.

## Dashboard de Power BI

El informe de enero de 2025 cubre **3.475.204 viajes** y **USD 89,00 millones en importe neto registrado**. El máximo por hora de recogida se observó a las **18:00**, con un promedio de **8.644 viajes por día calendario** en esa franja.

### Resumen ejecutivo

Volumen, importes, medianas de distancia, duración y velocidad, y desglose por proveedor y tipo de pago.

![Resumen ejecutivo](docs/Images/dashboard_executive_overview.png)

### Patrones de demanda

Recogidas según la hora local y el día de la semana. Los promedios por día de la semana usan el número de veces que ese día aparece en el período seleccionado.

![Patrones de demanda](docs/Images/dashboard_demand_patterns.png)

### Ingresos y calidad

Importes por tipo de pago y código tarifario, junto con indicadores de calidad. Los atributos faltantes afectaron a **540.149 viajes Flex Fare**, alrededor del **80 %** de los registros con alguna marca.

![Ingresos y calidad](docs/Images/dashboard_revenue_quality.png)

Consulta [la guía del informe](docs/es/power_bi_report.md) para abrir el [proyecto de Power BI](powerbi/urban_mobility_analytics.pbip), refrescarlo y entender cada métrica. Las capturas conservan los rótulos del informe en inglés.

## Arquitectura

```text
Parquet de NYC TLC → Ingesta en Python → PostgreSQL raw → staging
                                                            │
                         ┌──────────────────────────────────┴────────────────┐
                         ▼                                                   ▼
               Vistas analytics                               Modelo dimensional
             (conciliación diaria y horaria)                              │
                                                                          ▼
                                                            Vistas marts → Power BI
```

La capa `staging` estandariza valores y añade indicadores de calidad. Las vistas de `analytics` sirven de referencia independiente para conciliar los resultados de las vistas de consumo optimizadas. Power BI aplica filtros y medidas sobre el modelo dimensional.

## Inicio rápido

Para ejecutar las pruebas unitarias, usa Git, PowerShell y Python 3.12 (la versión comprobada en CI). Este paso no requiere Docker ni PostgreSQL.

```powershell
git clone https://github.com/angel-wm/urban-mobility-analytics.git
cd urban-mobility-analytics
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements-lock.txt
python -m pytest -v
```

Las pruebas unitarias deberían terminar sin fallos. Esta ejecución excluye las pruebas de integración con PostgreSQL. Para reconstruir la base de datos y ejecutar esas pruebas, sigue la [guía de instalación local](docs/es/local_setup.md).

## Documentación en español

Las guías en español cubren todos los temas del índice. Las referencias en inglés enlazadas en cada guía conservan el detalle adicional, como los perfiles completos, los planes de ejecución y las especificaciones de diseño.

| Tema | Guía |
| --- | --- |
| Reconstrucción de la base y comandos | [Instalación local](docs/es/local_setup.md) |
| Parámetros, métricas y capturas | [Informe de Power BI](docs/es/power_bi_report.md) |
| Diseño visual reutilizable | [Plantilla visual de Power BI](docs/es/powerbi_design_template/README.md) |
| Carga del Parquet y manejo de fallos | [Ingesta de datos](docs/es/ingestion_pipeline.md) |
| Anomalías y criterios de inclusión | [Reglas de calidad](docs/es/data_quality_rules.md) |
| Exploración y resultados del archivo mensual | [Perfil SQL de los datos crudos](docs/es/sql_raw_data_profile.md) |
| Transformaciones e indicadores | [Modelo de staging](docs/es/staging_model.md) |
| Agregados diarios y horarios | [Vistas analíticas y marts](docs/es/analytics_and_marts.md) |
| Grano, dimensiones y tabla de hechos | [Modelo dimensional](docs/es/dimensional_model.md) |
| Planes de ejecución y mediciones | [Optimización de consultas](docs/es/query_optimization.md) |
| Cobertura y ejecución de pruebas | [Pruebas automatizadas](docs/es/automated_tests.md) |
| Reconstrucción en GitHub Actions | [Integración continua](docs/es/continuous_integration.md) |

## Estructura del repositorio

| Ruta | Contenido |
| --- | --- |
| `src/` | Ingesta y utilidades de transformación en Python |
| `sql/` | Creación de esquemas, perfilado, transformaciones, modelos y validaciones |
| `data/sample/` | Muestra de desarrollo |
| `notebooks/` | Exploración inicial |
| `powerbi/` | Informe PBIP y modelo semántico |
| `tests/` y `.github/workflows/` | Pruebas y flujo de CI |
| `docs/` y `docs/es/` | Documentación en inglés y español |

## Licencia y atribución

El código y la documentación originales del proyecto se publican bajo la [licencia MIT](LICENSE). Los recursos de terceros conservan sus propios términos. La [muestra](data/sample/yellow_tripdata_2025-01_sample.parquet) procede de los viajes de enero de 2025 publicados por la Comisión de Taxis y Limusinas de Nueva York. [Fuente y diccionario de NYC TLC](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) · [Términos de NYC Open Data](https://data.cityofnewyork.us/stories/s/Terms-of-Use/k9k7-3cje)

## Autor

Angel Miller · [@angel-wm](https://github.com/angel-wm)
