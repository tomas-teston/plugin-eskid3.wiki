En este apartado se define el proceso para poder crear un plugin para Kibana de principio a fin.

# Estructura

Todos los plugins son módulos npm por lo tanto, necesitamos al menos dos archivos:

## [Package.json](https://github.com/tomas-teston/plugin-eskid3/blob/master/package.json)

Es necesario colocar un archivo con nombre [package.json](https://github.com/tomas-teston/plugin-eskid3/blob/master/package.json) en la raíz del proyecto ya que es un archivo frecuente en proyectos que funcionan bajo npm. En él se especifica el nombre del plugin y también es aconsejable colocar una versión.

El valor del atributo “name” debe ser igual al nombre de la carpeta donde se encuentra el plugin. Esto no es obligatorio, pero es una buena práctica para que no se confunda cuando utilizar el nombre de la carpeta y cuando el nombre del package. Además, la instalación de plugins que no siguen estas reglas podría complicarse y confundirse.

Dentro del apartado “scripts” se encuentran las palabras reservadas de npm que nos permite realizar ciertas acciones sobre el plugin.

Las dependencias necesarias para que el plugin funcione correctamente son la especificadas en el apartado “devDependencies” en el [package.json](https://github.com/tomas-teston/plugin-eskid3/blob/master/package.json).

## [Index.js](https://github.com/tomas-teston/plugin-eskid3/blob/master/index.js)

El segundo archivo que es obligatorio es el index.js el cual contiene el módulo principal a menos que se especifique otra cosa en el package.json. Este módulo recibe una referencia a un objeto Kibana y deberá crear una instancia de un plugin Kibana.

>Además de estos dos archivos que forman la estructura básica de un plugin en Kibana, también se suele incorporar una carpeta con nombre “public” en el que se incluyen todos los archivos que no se ejecutarán en el servidor pero que son transferidos al navegador del cliente.

### Yeoman Generator

Este sistema es capaz de generar un nuevo proyecto de [multiples tipos](http://yeoman.io/generators/) de una forma fácil e intuitiva con una [simple configuración](http://yeoman.io/learning/) en nuestro sistema. Entre los posibles proyectos que podemos generar se encuentra [plugins para kibana](https://github.com/elastic/generator-kibana-plugin#readme) que es realmente útil para crear con una estructura básica de un plugin en muy poco tiempo.

### Tipos de plugin

Los plugins pueden extender de Kibana de varias maneras. Es importante saber que un plugin puede conectarse a uno o varios puntos de extensión para ofrecer nuevas funcionalidades. Los puntos más importantes son los siguientes:
* **visTypes:** Añade nuevos tipos de visualización a Kibana.
* **Apps:** Kibana nos permite añadir aplicaciones completamente independientes que ofrecen nuevas funcionalidades. Un famoso ejemplo de este tipo de plugin es timelion.
* **FieldFormats:** Añade nuevos formatos de datos para Kibana.
* Y muchos más.

Este tutorial se centra principalmente en el estudio de nuevas visualizaciones (visTypes) para Kibana.