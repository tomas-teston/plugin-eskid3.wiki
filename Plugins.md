En este apartado se define el proceso para poder crear un plugin para Kibana de principio a fin.

## Estructura

Todos los plugins son módulos npm por lo tanto, necesitamos al menos dos archivos:

### [Package.json](https://github.com/tomas-teston/plugin-eskid3/blob/master/package.json)

Es necesario colocar un archivo con nombre [package.json](https://github.com/tomas-teston/plugin-eskid3/blob/master/package.json) en la raíz del proyecto ya que es un archivo frecuente en proyectos que funcionan bajo npm. En él se especifica el nombre del plugin y también es aconsejable colocar una versión.

El valor del atributo “name” debe ser igual al nombre de la carpeta donde se encuentra el plugin. Esto no es obligatorio, pero es una buena práctica para que no se confunda cuando utilizar el nombre de la carpeta y cuando el nombre del package. Además, la instalación de plugins que no siguen estas reglas podría complicarse y confundirse.

Dentro del apartado “scripts” se encuentran las palabras reservadas de npm que nos permite realizar ciertas acciones sobre el plugin.

Las dependencias necesarias para que el plugin funcione correctamente son la especificadas en el apartado “devDependencies” en el [package.json](https://github.com/tomas-teston/plugin-eskid3/blob/master/package.json).

### [Index.js](https://github.com/tomas-teston/plugin-eskid3/blob/master/index.js)

El segundo archivo que es obligatorio es el index.js el cual contiene el módulo principal a menos que se especifique otra cosa en el package.json. Este módulo recibe una referencia a un objeto Kibana y deberá crear una instancia de un plugin Kibana.

>Además de estos dos archivos que forman la estructura básica de un plugin en Kibana, también se suele incorporar una carpeta con nombre “public” en el que todos los archivos que no se ejecutarán en el servidor pero que son transferidos al navegador del cliente van dentro de esta carpeta. Para comprobar que nuestro plugin está funcionando correctamente bastaría con ejecutar el siguiente comando en la carpeta del proyecto: “npm start”.