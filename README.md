# Análisis del PIB Mundial con Power BI

![Dashboard](/Imagenes/1%20Dashboard.png)

## Introducción

Ejercicio de creación de un dashboard basado en informacion del PIB por país y por sector económico, en Millones de Dólares Americanos. Utilizando Wikipedia como fuente de datos.

## Habilidades:

- **Transformación de la Data (ETL) Utilizando Power Query:**
    - Se utilizó Power Query para duplicar la información de la tabla obtenida desde la web, para luego modificarla, eliminando columnas y después "unpivot" la tabla para poder agruparla.
- **Visualizaciones:**
    - Se utilizaron visualizaciones de Columnas, Barras, Mapas y Donas los distintos análisis.
- **Analisis geografico:**
    - Se utilizaron mapas para visualizar los paises y el valor de su PIB.
- **Diseño de Dashboard:**
    - Se diseñó un dashboard intuitivo y atractivo, utilizando visualizaciones comunes y otras menos comunes con el fin de contar la historia a través de la data de la mejor manera.
- **Origen de Datos WEB:** 
    - Se utilizó la capacidad de Power BI para seleccionar una página web como la fuente de datos (DataSource) del reporte.

## Analisis del Dashboard 

![Dashboard](/Imagenes/1%20Dashboard.png)


Se diseñó el dashboard buscando que sea untuitivo y fácil de visualizar y tener una imagen clara de la data que se está analizando así como los análisis realizados.


## Visualizaciones

- **PIB por País en Mapa**

![Mapa](/Imagenes/2%20Mapa.png)

Se utilizó la visualización de Mapa ya que tenemos la información por país, para ver muy claramente los paises que tienen el mayor PIB a nivel mundial.

- **PIB Por Sector** Utilizando una gráfica de Dona

![Dona](/Imagenes/3%20Dona.png)

Utilizando una gráfica de Dona, analizamos los sectores de la económia que componen el PIB según el origen de Datos, evidenciando que los servicios son casi el 70% del PIB mundial, seguido por la Industria con un casi 30%, siendo la agricultura solo un 4%.

- **TOP 10 PIB por Sector por País** Utilizando una gráfica de columnas agrupadas.

![Columnas Agrupadas](/Imagenes/4%20Columnas%20Agrupadas.png)


Se utilizó una gráfica de columnas agrupadas para observar el comportamiento de los distintos sectores económicos en el PIB de cada país (TOP 10) y se puede observar que el comportamiento es muy parecido a el que vimos en la gráfica de dona.

- **TOP 10 PIB en el Mundo** Utilizando una gráfica de barras.

![Barras](/Imagenes/5%20Barras.png)

En esta gráfica sencilla podemos ver que paises son los top 10 de PIB mundial.

## Power Query

- **Data Source:**

Se utilizó como mencionado anteriormente la página web Wikipedia como la fuente de datos, que nos dió la tabla e información con la que trabajamos.

![DataSource](/Imagenes/6%20DataSource.png)

- **Transformación de Datos**

Se utilizó power query para copiar la tabla (query) para después mediante la función de Unpivot Columns transformar este nuevo query en una tabla agrupada por país y por sector económico, para lograr generar las visualizaciones adecuadas en el dashboard.

La tabla antes de la transformación:

![Antes Unpivot](/Imagenes/7%20Antes%20Unpivot.png)

La tabla después de la transformación:

![Despues Unpivot](/Imagenes/8%20Despues%20Unpivot.png)

