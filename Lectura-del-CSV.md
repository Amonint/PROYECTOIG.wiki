# Lectura del CSV 

Previo a inicio del segundo bimestre se no fue entregado una base de datos que contiene los datos antes descritos, esta misma debido a la peculiaridad de los sistemas operativos, no podía ser abierta por que el sistema operativo cambiaria la sintaxis de algunos caracteres haciendo que nos sea imposible trabajar con ella. 

Es por eso que se recomienda descargas dos veces el mismo archivo y al primero tenerlo sin abrirlo y al segundo abrirlo para poder trabajar y ver las columnas y filas que ocupemos.
 
Una ves echo esto podemos comenzar con la lectura del archivo. 

1. Creamos un proyecto SBT. 
![image](https://user-images.githubusercontent.com/92592810/217673392-665caabe-05ba-42e6-bf72-294b685bb14c.png)


Es importante que las versiones sean las actualizadas pero para el caso de nosotros vamos a ocupar las que se ven en la imagen. 

2.Creamos un objeto que herede de App. 


![image](https://user-images.githubusercontent.com/92592810/217674004-6744b283-9d3d-418b-af3b-72f89d5e7999.png)


Este mismo va a ser dónde trabajamos. 

3.Agregamos las dependencias en build.sbt

![image](https://user-images.githubusercontent.com/92592810/217674361-c6c66fb4-7f96-45f3-96c2-653f1a18dd3c.png)

Una ves agreguemos las dependencias tenemos que darle a actualizar para que se descargen y agreguen a nuestro proyecto. 

4. Luego en el Main tenemos que hacer los imports. 

```Scala
import com.github.tototoshi.csv._
import java.io.File
```
5. Agregamos las siguientes líneas de código que nos van a permitir leer el CSV.
```Scala
val reader = CSVReader.open(new File("<ruta del archivo>/nombre del archivo con el .csv"))
val data = reader.allWithHeaders()
reader.close()
```
Siguiendo estos pasos ya podremos leer el CSV 