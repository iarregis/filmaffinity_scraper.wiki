![](https://i2.wp.com/codigopublico.com/wp-content/uploads/2018/12/top-10-2018.png?fit=1024%2C601&ssl=1)

Nos hallamos ante un proyecto en el que se ha implementado una web crawler o araña, basado en la técnica de web scraping, para la obtención de un número de películas o series introducido por el usuario que ejecuta el programa, de la sección Top Filmaffinity de la página web homonima. Este proyecto ha sido realizado por **Iñigo Arregui** en el marco de la asignatura **Tipologia i cicle de vida de les dades**. 

Filmaffinity es una conocida página web en el mundo hispanohablante que reune información sobre el mundo audivisual relacionado con el cine y las series. Entre los diferentes servicios que ofrece existe el comentado **Top Filmaffinity** donde las películas o series son clasificadas en función de la valoración que los usuarios de la página hacen de ellas al calificar su calidad con un numero comprendido entre 0 y 10. De esta manera este Top nos da la oportunidad de acceder a un gran número de películas ordenadas en función de su calidad de acuerdo con la valoración de los usuarios de la página, y de esta manera poder decidir contenidos audiovisuales que visualizar y disfrutar.

Más allá de una primera funcionalidad como es el hecho de disponer de un archivo con un número determinado de películas con la que poder descubrir diferentes productos audiovisuales introduciendo filtros, otra razón que **ha inspirado** la realización de este proyecto es poder analizar diferentes tendencias en el cine a partir de su evolución a través del tiempo, como puede ser la variación en duración y genero en función del año de producción, u otros fenómenos como la vinculación de diferentes productoras a determinado tipo de cine, directores y demás elenco, así como el origen nacional de las diferentes peliculas y la importancia de cada país en cuanto a aportación al cine de calidad.

# Dataset

El dataset que se obtiene fruto del proceso de web scraping se guarda en la carpeta _filmaffinity/Output Scraper Csv_ con el siguiente formato de nombre **{número de peliculas/series scrapeadas}_ TopFilmaffinity _{fecha}-{hora}.csv**. De esta manera se pretende identificar el número de productos audiovisuales de los que dispone información cada fichero, así como la fecha y hora en la que se ha realizado el scrapeo. Esto se debe al hecho de que el programa desarrollado permite determinar el número de películas cuya información obtener, de manera que se puede disponer de diferentes ficheros csv con distinto número de películas/series.

Por otro lado, cada instancia del dataset se caracteriza por los siguientes atributos:

 - **titulo** _(string)_: título del producto audiovisual.
 - **genero** _(string)_: género del producto audiovisual
 - **anyo** _(integer)_: año de publicación del producto audiovisual.
 - **duracion** _(string)_: duración de la película o de cada capitulo de serie en minutos.
 - **pais** _(string)_: país de realización del producto audivisual.
 - **direccion** _(string)_: director del producto audiovisual.
 - **guion** _(string)_: responsable(s) de la elaboración del guión del producto audiovisual. 
 - **musica** _(string)_: responsable(s) de la composición de la banda sonora del producto audiovisual. 
 - **fotografia** _(string)_: responsable(s) del apartado fotográfico del producto audiovisual. 
 - **reparto** _(string)_: actores y actrices que participan en el produto audivisual.
 - **productor** _(string)_: compañía(s) responsable de la producción del producto audiovisual.
 - **puntuacion** _(integer)_: nota media del conjunto de valoraciones realizadas por los usuarios.
 - **numVal** _(integer)_: número de valoraciones que dispone cada producto audivisual presente en la clasificación.

Como puede observarse se ha evitado el empleo de acentos y carácteres propios del lenguaje castellano como la letra ñ para evitar errores en la codificación de nombres de los atributos.

# Proceso de Extracción de datos

El proceso de adquisición de datos de la página web de Filmaffinity ha sido dividido a grandes rasgos en dos fases. En una primera fase se han obtenido las diferentes URLs del número de peliculas del que se quiere obtener información, para en un segundo paso obtener la información desea de cada url. 

A continuación se procederá a explicar con detalle las diferentes fases del proyecto, incluida una fase 0 en la cual se determina la cantidad de películas o series sobre las que obtener información.

## Fase 0

## Extracción de Links

## Extracción Atributos de Películas/Series

# Trabajo futuro

En cuanto a mejoras potenciales a incorporar al scraper desarrollado, éstas pasarían por incorporar a la étapa de extracción de atributos tanto la **rotación de proxies**, como la **rotación de user-agent**, de cara a evitar el bloqueo de la extracción de información. Dada las características de las información se ha pensado en realizar cambios tanto de proxies como de user-agent cada 500 peticiones, de manera que no sean necesarias grandes cantidades de user-agent y proxies alternativos. Por último, cabe destacar que aunque en un primer momento se había considerado la incorporación de estas funcionalidades al código, dado que el número de instancias extraidas ha sido de 4500, no ha sido necesaria su incorporación. Sin embargo, en caso de realizar extracciones de mayor tamaño si que será necesario incluir ambas funcionalidades con tal de reducir la posibilidad de bloqueo.

# Agradecimientos

A través de la siguiente se pretende agradecer a los responsables y personas que hay detrás de la existencia de un proyecto como Filmaffinity, dado el servicio que dan a todos los enamorados del séptimo arte y de las series en nuestro eterno proceso de descubrimiento de joyas audiovisuales que disfrutar, así como por ser la plataforma que he empleado para la puesta en práctica y desarrollo de un proyecto de web scraping.

# Licencia

Released Under CC BY-NC-SA 4.0 License

https://creativecommons.org/licenses/by-nc-sa/3.0/es/

https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.es
