
# Análisis de ventas de Tienda Andina

Análisis de 600 ventas de e-commerce del año 2024, con Python, pandas y Plotly, para responder 5 preguntas de negocio.

## Preguntas de negocio

1. ¿Qué canal genera más ingreso?
2. ¿Qué categoría tiene el mejor margen?
3. ¿Qué segmento de clientes concentra más ingreso?
4. ¿Qué productos están en riesgo de quiebre de stock?
5. ¿Cómo evoluciona el ingreso mes a mes?

## Hallazgos principales

- El canal web generó 70,443 en ingresos, 34% más que marketplace y 41% más que app.
- Electrónica tiene el margen promedio más alto (77.82 por unidad).
- El segmento recurrente concentra más ingreso que nuevo y vip.
- Tres productos están en riesgo real de quiebre de stock: Botella térmica deportiva, Zapatillas urbanas y Audífonos inalámbricos.
- El ingreso mensual varió entre 9,190.90 (abril) y 20,466.58 (mayo), con una caída fuerte en abril y un crecimiento sostenido de agosto a diciembre.

## Gráficos

![Ingreso total por canal](imagenes/ingreso_por_canal.png)

![Evolución mensual](imagenes/evolucion_mensual.png)

## Limitaciones

- El dataset cubre solo 2024, por lo que no confirma si la caída de abril o el crecimiento de agosto a diciembre se repiten en otros períodos.
- 26 ventas quedan sin categoría asignada.
- El margen por categoría es un promedio, sin ponderar por volumen de ventas.

## Herramientas

Python · pandas · Plotly · Jupyter Notebook

## Contenido

- `analisis_ventas_tienda_andina.ipynb`: análisis completo con gráficos y resumen ejecutivo.

Proyecto desarrollado durante el curso de Python de Unicorn Academy.
