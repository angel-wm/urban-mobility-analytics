# Integración continua

[Inicio en español](../../README.es.md) · [Referencia detallada en inglés](../continuous_integration.md)

El [workflow de GitHub Actions](../../.github/workflows/ci.yml) se ejecuta en pushes a `main`, en pull requests hacia `main` y bajo demanda mediante `workflow_dispatch`. Ambos trabajos usan Ubuntu 24.04 y Python 3.12.10. La imagen se fija para que la instalación de esa versión de Python no dependa de qué Ubuntu esté usando `ubuntu-latest`. Las dependencias se instalan desde `requirements-lock.txt`.

## Trabajos

- **Calidad y pruebas unitarias.** Instala dependencias, revisa código y formato con Ruff y ejecuta las 33 pruebas unitarias.
- **Integración con PostgreSQL.** Arranca PostgreSQL 17, crea esquemas y tablas crudas, carga la muestra versionada de 5.000 filas, construye staging, vistas analíticas, marts y dimensiones. Aplica las optimizaciones y ejecuta las 9 pruebas de integración.

La reconstrucción automatizada comprueba que el modelo se puede crear desde cero con la muestra. El archivo mensual completo, la actualización visual de Power BI y el despliegue de infraestructura quedan fuera de ese flujo. Para reproducir las comprobaciones en tu equipo, consulta la [instalación local](local_setup.md) y las [pruebas automatizadas](automated_tests.md). [Ejecuciones de CI en GitHub](https://github.com/angel-wm/urban-mobility-analytics/actions/workflows/ci.yml)
