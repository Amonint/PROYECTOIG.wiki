# Análisis Exploratorio completo:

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