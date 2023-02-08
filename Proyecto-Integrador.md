# Proyecto Integrador

## Integrantes:

* Camilo López
* Jhandry Solórzano
* Abraham Ayala


|Datos|Tipo de dato|Cantidad de valores|Contenido|
|---|---|---|---|
|index|Entero   |   |   |
|budget|Entero   |   |   |
|genre|Texto   |   |   |
|homepage|Texto   |   |   |
|id|Entero   |   |   |
|keywords|Texto   |   |   |
|original_language|Texto   |   |   |
|original_title|Texto   |   |   |
|overview|Texto   |   |   |
|popularity|Real   |   |   |
|production_companies|Texto-Json   |   |   |
|production_countries|Texto-Json   |   |   |
|release_date|Entero-date   |   |   |
|revenue|Entero   |   |   |
|runtime|Real   |   |   |
|spoken_languages|Texto-Json   |   |   |
|status|Texto   |   |   |
|tagline|Texto   |   |   |
|title|Texto   |   |   |
|vote_average|Real   |   |   |
|vote_count|Entero   |   |   |
|cast|Texto-Json   |   |   |
|crew|Texto-Json   |   |   |
|director|Texto   |   |   |

## 1. Tabla de datos:
* index: Cantidad de valores = 4803
* budget: Cantidad de valores = 436
* genre: Cantidad de valores = 1169
* homepage: Cantidad de valores = 1169
* id: Cantidad de valores = 4803 (todos tienen un id se asigna para reconocerlos)
* keywords: Cantidad de valores = 4220
* original_language: Cantidad de valores = 37 (ingles es el idioma mas recurrente)
* original_title: Cantidad de valores = 4801
* overview: Cantidad de valores 4800 = (espacio en blanco 4)
* popularity: Cantidad de valores = 4802
* production_companies: Cantidad de valores = 3697
* release_date: Cantidad de valores = 3281
* revenue: Cantidad de valores = 3297
* runtime: Cantidad de valores = 157
* spoken_languages: Cantidad de valores = 544
* status: Cantidad de valores = 3
* tagline: Cantidad de valores = 3945
* title: Cantidad de valores = 4800
* vote_average: Cantidad de valores = 71
* vote_count: Cantidad de valores = 1609
* cast: Cantidad de valores = 4742
* crew: Cantidad de valores = 4776
* director: Cantidad de valores = 2350


## 2. Análisis de columnas:

* budget = numérico
* genero = texto
* homepage = texto
* id = numérico
* keywords = texto
* original_language = texto
* original_title = texto
* overview = texto
* popularity = texto
* production_countries = json
* production_companies = json
* release_date = numérico
* revenue = numérico
* runtime = numérico
* spoken_languages = json
* status: texto
* tagline = texto
* title = texto
* vote_average = numérico
* vote_count = numérico
* cast = texto
* crew = json
* director = texto
* parsing errors = espacios en blanco 4797 

## 3. Análisis Exploratorio completo:

El análisis Exploratorio se realizo mediante codificación usando diferentes funciones que vimos a lo largo del ciclo, como muestra de una ellas aquí tenemos el análisis de la columna "Budget", esta columna contiene los datos del presupuesto ocupado en las diferentes pelicular, cuenta con un valor de 436

```Scala
 val budget = data.flatMap(elem => elem.get("budget")).map(_.toInt)
  val min0Budget = budget.min
  val minBudget = budget.filter(_ > 0).min
  val PromBudget = budget.sum.toDouble / budget.size
  val maxBudget = budget.max
```

## Limpieza de datos columna Json 

Para las columnas que cuentan con información tipo JSon se le debe dar un tratamiento diferente, en el caso de la columna "Crew" primero tenemos que limpiar para que al momento de compilar no nos salte un erros.

A continuación tenemos una función que los datos de errores de la columna y los usas para tratar de limpiar la mayoría de datos
```Scala
def replacePatternFull(original: String) : String = {
    var txtOr = original
    val pattern1: Regex = "(\\s\"(.*?)\",)".r
    val pattern2: Regex = "([a-z]\\s\"(.?)\"\\s[A-Z])".r
    val pattern3: Regex = "(:\\s'\"(.*?)',)".r

    txtOr = pattern2.replaceAllIn(txtOr, m => m.toString().replace("\"", "-u0022"))
    txtOr = pattern1.replaceAllIn(txtOr, m => m.toString().replace("'", "-u0027"))
    txtOr = pattern3.replaceAllIn(txtOr, m => m.toString().replace("\"", "-u0022"))
    txtOr
  }
```
Aquí tenemos la variable que se conecta con la base de datos y reemplaza los datos para limpiar las base de datos. 
```Scala
 val crew = data
    .map(row => row("crew"))
    .map(replacePatternFull)
    .map(text => text.replace("'", "\""))
    .map(text => text.replace("-u0027", "'"))
    .map(text => text.replace("-u0022", "\\\""))
    .map(text => Try(Json.parse(text)))
    .filter(_.isSuccess)
    .size
```
Para la columna "Cast" por otro lado vamos a hacer uso de una Api para el procesamiento de datos como lo es MeaningCloud(meaningcloud.com/developer/) y hacemos uso del siguiente código para el procesamiento de datos: 
```Scala
def actorsNames(dataRaw: String): Option[String] = {
    val response: Response = requests
      .post("http://api.meaningcloud.com/topics-2.0",
        data = Map("key" -> "Aqui el ApiKey",
          "lang" -> "en",
          "txt" -> dataRaw,
          "tt" -> "e"),
        headers = Map("content-type" -> "application/x-www-form-urlencoded"))
    Thread.sleep(500)
    if(response.statusCode == 200) {
      Option(response.text)
    } else
      Option.empty
  }

 val cast = data
    .map(row => row("cast"))
    .filter(_.nonEmpty)
    .map(StringContext.processEscapes)
    .take(4803) //Use un número limitado para hacer sus pruebas, pero, al final debe analizar todos los datos.
    .map(actorsNames)
    .map(json => Try(Json.parse(json.get)))
    .filter(_.isSuccess)
    .map(_.get)
    .flatMap(json => json("entity_list").as[JsArray].value)
    .map(_("form"))
    .map(data => data.as[String])
```

## 4. Distribución de frecuencias 

### Tabla con los datos del Status. 
![Status](https://user-images.githubusercontent.com/92592810/217130198-68ddeeda-f72c-4ed8-a9db-90c2e85ba29b.jpg)

### Tabla con los datos del tiempo de duración. 
![Runtime](https://user-images.githubusercontent.com/92592810/217130274-073cd04b-b88a-4ad7-b52a-775e48eafe31.jpg)

### Tabla con los datos del presupuesto.
![Presupuesto](https://user-images.githubusercontent.com/92592810/217130346-9ea2eed9-6aaa-457e-a6c7-6531172a2875.jpg)

### Tabla con los datos del voto promedio. 
![Voto promedio](https://user-images.githubusercontent.com/92592810/217130397-75e926a2-9053-4034-9fda-06949c06809a.jpg)

### Tabla con los datos de la popularidad. 
![Popularidad](https://user-images.githubusercontent.com/92592810/217130447-504fa2c7-7c76-4696-a231-8fe7c24b7679.jpg)

### Tabla con los datos la ganancias. 
![Ganancias](https://user-images.githubusercontent.com/92592810/217130515-0d965577-ea60-474c-a432-5f87a09073db.jpg)

### Tabla con los datos del conteo de votos. 
![Conteo de votos](https://user-images.githubusercontent.com/92592810/217130566-36817a97-d53b-4538-b291-83bcfc00f637.jpg)

### Tabla con los datos del top 10 de las compañías. 
![Compañias ](https://user-images.githubusercontent.com/92592810/217130728-6f0b99ff-9a41-4f6d-a719-b9f71ed6db9a.jpg)

### Tabla con los datos de los años de lanzamientos. 
![años de lanzamiento](https://user-images.githubusercontent.com/92592810/217130800-94807dc5-1479-48e8-a756-c4ae0ce4af26.jpg)

