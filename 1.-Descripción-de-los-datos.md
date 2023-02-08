# Descripción de los datos.  

## 1. Tabla de datos:
|Datos|Tipo de dato|Cantidad de valores|Contenido|
|---|---|---|---|
|index|Entero   |4803   |Número que corresponde a cada película   |
|budget|Entero   |436   |Presupuesto en dólares de cada película  |
|genre|Texto   |1169   |Generó de cada película   |
|homepage|Texto   |1692   |Página web de cada película   |
|id|Entero   |4803   |identificador de cada película   |
|keywords|Texto   |4220   |Palabras clave que describen la película   |
|original_language|Texto   |37   |Idioma original en que fue grabada la película   |
|original_title|Texto   |4801   |Titulo original de las películas  |
|overview|Texto   |4800   |Descripción general de la película    |
|popularity|Real   |4802   |Popularidad de la película   |
|production_companies|Texto-Json   |3697   |Compañía que grabo la pelicular   |
|production_countries|Texto-Json   |469   |Países de donde se rodó la pelicular   |
|release_date|Entero-date   |3281   |Fecha de lanzamiento   |
|revenue|Entero   |3297   |Recaudación de la película   |
|runtime|Real   |157   |Duración en minutos de la película   |
|spoken_languages|Texto-Json   |544   |Lenguaje hablado en la película   |
|status|Texto   |3   |Estatus de la película   |
|tagline|Texto   |3945   |Eslogan de la pelicula   |
|title|Texto   |4800   |Título que se uso a nivel del mundo   |
|vote_average|Real   |71   |voto promedio de las películas   |
|vote_count|Entero   |1609   |Conteo de votos    |
|cast|Texto-Json   |4742   |Casting de las películas   |
|crew|Texto-Json   |4776   |Resumen de director, actores, productores y demas   |
|director|Texto   |2350   |Director de la película   |

Podemos evidenciar que esta base de datos contiene varios tipo de elementos, unos mas fácil de tratar y otros con un nivel mas alto de complejidad. Esta misma como vemos contiene datos entero, reales y de tipo texto que este ultimo se divide en dos, texto normal y texto tipo Json. 

El texto tipo Json en un columna de caracteres que contiene mucha información compilada en una sola, es decir, comprime datos que pueden relacionarse en una sola columna para a nivel visual la tabla no se vea tan grande. 



