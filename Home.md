# Bienvenidos a el proyectos archivos

Este proyecto tiene la intención de adentrase al mundo de los archivos utilizando FILESTREAM en SQL Server 2014 (en este caso el express).
Es decir guardar los archivos que se suben al servidor vía Web directamente en la base de datos.

### Requerimientos
* .NET 4.5.1
* MVC5
* WebApi2
* AngularJs
* Ui.Bootstrap
* SqlServer 2014 (Hay que activar el FilesTream, no viene activado por defecto)

### Capas
La forma en que organizo el código es por capas, y para eso tengo tres capas:
* Presentación
* Application
* Domain

**En la capa de presentación** esta el MVC5 y el WebApi, ademas del HTML, las librerías de Angular y demás librerias Javascript.

**En la capa de Application**, coloque los Dto, que serian los objetos que utilizo para enviar y recibir datos desde el BackEnd hacia el FronEnd y viceversa.

**En la capa de Domain**, coloco todo lo que tiene que ver con la base de datos, es decir el CONTEXT manejado por EntityFramework y los Managers donde coloco la INTELIGENCIA  y los cálculos relacionados con la modificación a los datos.
