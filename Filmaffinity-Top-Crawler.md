![](https://i2.wp.com/codigopublico.com/wp-content/uploads/2018/12/top-10-2018.png?fit=1024%2C601&ssl=1)

Nos hallamos ante un proyecto en el que se ha implementado una web crawler o araña, basado en la técnica de web scraping, para la obtención de un número de películas o series introducido por el usuario que ejecuta el programa, de la sección Top Filmaffinity de la página web homonima. Este proyecto ha sido realizado por **Iñigo Arregui** en el marco de la asignatura **Tipologia i cicle de vida de les dades**. 

Filmaffinity es una conocida página web en el mundo hispanohablante que reune información sobre el mundo audivisual relacionado con el cine y las series. Entre los diferentes servicios que ofrece existe el comentado **Top Filmaffinity** donde las películas o series son clasificadas en función de la valoración que los usuarios de la página hacen de ellas al calificar su calidad con un numero comprendido entre 0 y 10. De esta manera este Top nos da la oportunidad de acceder a un gran número de películas ordenadas en función de su calidad de acuerdo con la valoración de los usuarios de la página, y de esta manera poder decidir contenidos audiovisuales que visualizar y disfrutar.

Más allá de una primera funcionalidad como es el hecho de disponer de un archivo con un número determinado de películas con la que poder descubrir diferentes productos audiovisuales introduciendo filtros, otra razón que **ha inspirado** la realización de este proyecto es poder analizar diferentes tendencias en el cine a partir de su evolución a través del tiempo, como puede ser la variación en duración y genero en función del año de producción, u otros fenómenos como la vinculación de diferentes productoras a determinado tipo de cine, directores y demás elenco, así como el origen nacional de las diferentes peliculas y la importancia de cada país en cuanto a aportación al cine de calidad.

# Dataset

El dataset que se obtiene fruto del proceso de web scraping se guarda en la carpeta _filmaffinity/Output Scraper Csv_ con el siguiente formato **{número de peliculas/series scrapeadas}_TopFilmaffinity_{fecha}-{hora}.csv**. De esta manera se pretende identificar el número de productos audiovisuales de los que dispone información cada fichero, así como la fecha y hora en la que se ha realizado el scrapeo. Esto se debe al hecho de que el programa desarrollado permite determinar el número de películas cuya información obtener, de manera que se puede disponer de diferentes ficheros csv con distinto número de películas/series.

Por otro lado, cada instancia del dataset se caracteriza por los siguientes atributos:

 - **titulo**: título del producto audiovisual.
 - **genero**: género del producto audiovisual
 - **anyo**: año de publicación del producto audiovisual.
 - **duracion**: duración de la película o de cada capitulo de serie en minutos.
 - **pais**: país de realización del producto audivisual.
 - **direccion**: director del producto audiovisual.
 - **guion**: responsables de la elaboración del guión del producto audiovisual. 
 - **musica**
 - **fotografia**
 - **reparto**
 - **productor**
 - **puntuacion**
 - **numVal**:

Como puede observarse se ha evitado el empleo de acentos y carácteres propios del lenguaje castellano como la letra ñ para evitar errores en la codificación de nombres de los atributos.

# Proceso de Extracción de datos

## Extracción de Links

## Extracción Atributos de Películas/Series



# Agradecimientos

A t

# Licencia