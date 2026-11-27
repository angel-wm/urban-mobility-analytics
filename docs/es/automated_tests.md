# Pruebas automatizadas

[Inicio en español](../../README.es.md) · [Referencia detallada en inglés](../automated_tests.md)

El proyecto tiene **33 pruebas unitarias** y **9 pruebas de integración con PostgreSQL**. El comando predeterminado ejecuta las unitarias sin conexión a la base. Las pruebas de integración tienen el marcador `integration` y requieren una base ya reconstruida.

## Cobertura

| Grupo | Qué comprueba |
| --- | --- |
| Unitarias | Comportamiento de la descarga, lector Parquet, preparación de columnas, utilidades de base de datos y lógica de carga y verificación. |
| Integración del modelo | Presencia de esquemas y objetos, grano de hechos, conciliación de filas y vínculos con dimensiones. |
| Integración analítica | Grano y coherencia de marts diarios y horarios, conciliación con las referencias analíticas y comprobación de las definiciones optimizadas. |

Las pruebas de integración están en [tests/integration](../../tests/integration). Consulta [instalación local](local_setup.md) para preparar la base. Las pruebas trabajan con el esquema configurado en el entorno local o con la base limpia que prepara [GitHub Actions](continuous_integration.md).

```powershell
ruff check src tests
ruff format --check src tests
python -m pytest -v
python -m pytest -m integration -v
```

La suite valida la lógica programática y las capas SQL. La actualización y la apariencia del dashboard se verifican por separado según la [guía de Power BI](power_bi_report.md).
