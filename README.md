# Informe de Ventas – Power BI

Dashboard interactivo para analizar las ventas inmobiliarias, los empleados y la planilla de una empresa con operaciones en Arequipa, Cusco, Lima y Piura.

> Proyecto de portafolio elaborado con datos de práctica. Los nombres se ocultaron en las capturas para proteger los datos personales.

## Vista previa

### Inicio
![Inicio](img/inicio.png)

### Empleados y planilla
![Empleados y planilla](img/empleado.png)

### Ventas
![Ventas](img/ventas.png)

### Análisis
![Análisis](img/analisis.png)

## Preguntas que responde

- ¿Cómo evolucionaron las ventas mes a mes y frente al año anterior?
- ¿Qué ciudad y qué tipo de inmueble generan más ventas?
- ¿Quiénes son los 10 vendedores con mejores resultados?
- ¿Cuánto cuesta la planilla y cómo se distribuye por área?

## Resultados principales

- Se registraron **1,641 ventas** por **S/ 1,960.4 millones**, con un promedio de S/ 1.19 millones por venta.
- Las ventas crecieron **47.8 %** en 2012 frente a 2011, aunque 2012 no registra ventas en diciembre.
- **Piura** es la ciudad con más ventas (S/ 523.4 millones) y Arequipa la que menos vende (S/ 447.8 millones).
- Los 10 mejores vendedores, de un total de 35, concentran el **34 %** de las ventas.
- La planilla neta es de **S/ 258,516.50** para 110 empleados.

Los años 2010, 2013 y 2014 solo tienen ventas en un mes, por lo que no son comparables con 2011 y 2012.

## Medidas DAX principales

```dax
Número de ventas = COUNTROWS ( VENTAS )

Ticket promedio = DIVIDE ( [Total de Ventas], [Número de ventas] )

Ingresos año anterior =
CALCULATE ( [Total de Ingresos], SAMEPERIODLASTYEAR ( VENTAS[Fecha Venta].[Date] ) )

% Variación = DIVIDE ( [Variación de Ingresos], [Ingresos año anterior] )

Ventas Top 10 =
IF (
    RANKX ( ALLSELECTED ( Empleados[Código Empleado] ), [Total de Ventas],, DESC ) <= 10,
    [Ventas en millones]
)
```

## Calidad de los datos

- **Ventas contadas como empleados:** un gráfico contaba ventas, pero su título decía empleados. Se separaron las medidas de ventas, vendedores y empleados.
- **Variación del primer año:** 2010 no tiene un año anterior para comparar, así que ya no muestra una variación.
- **Datos personales:** se retiraron del modelo el DNI y la fecha de nacimiento, porque el análisis no los necesita.

## Herramientas utilizadas

- **Power Query:** conexión a PDF y Excel, unión de tablas y limpieza de datos
- **Modelo de datos:** relación de uno a varios entre Empleados y Ventas
- **DAX:** inteligencia de tiempo, ranking, títulos dinámicos y columnas calculadas
- **Visualización:** mapa, columnas, anillos, tablas con formato condicional, segmentadores y botones de navegación

## Cómo abrirlo

1. Descarga el archivo `Informe_Ventas.pbix`.
2. Ábrelo con [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (gratuito, para Windows).

Los datos ya están incluidos en el archivo. El botón **Actualizar** requiere los archivos de origen.

## Autor

**William Yaranga Paquiyauri**
