# Plantilla visual de Power BI

[Inicio en español](../../../README.es.md) · [Referencia detallada en inglés](../../powerbi_design_template/README.md)

La plantilla reúne recursos extraídos del informe de taxis amarillos. Consulta el [manifiesto](../../powerbi_design_template/manifest.json), el [tema JSON](../../powerbi_design_template/theme/nyc_taxi_theme.json) y las [definiciones de referencia](../../powerbi_design_template/reference).

## Identidad visual y navegación

El amarillo taxi identifica la navegación activa y la demanda. La barra lateral usa tonos oscuros y el lienzo un gris claro. El verde identifica los importes, el ámbar las tasas de calidad y el rojo las condiciones de calidad. Los tonos amarillos del mapa de calor expresan intensidad.

El lienzo mide 1920 × 1080 y se organiza en tres páginas. Reutiliza la jerarquía tipográfica, el espaciado, los bordes sutiles y el orden de lectura. Fecha, proveedor y tipo de pago son filtros sincronizados entre páginas.

## Tarjetas y gráficos

- **Executive Overview** reúne el total de viajes, el importe neto y las medianas de distancia, duración y velocidad.
- **Demand Patterns** muestra el volumen por franja y usa promedios por día para comparar horas y días de la semana. El mapa de calor conserva los valores de las celdas y aclara la dirección de la escala.
- **Revenue & Quality** agrupa importes, tasas y condiciones que se pueden superponer. El gráfico de tasas por tipo de pago muestra el número de viajes al pasar el cursor. [Definiciones de métricas](../power_bi_report.md)

## Reutilización

Los archivos JSON guardan referencias a campos, medidas, filtros, páginas y recursos del informe original. Adapta esas referencias al modelo de destino y comprueba medidas, navegación y filtros antes de exportar capturas. La referencia en inglés conserva los valores de color, las especificaciones tipográficas y las medidas de cada elemento.
