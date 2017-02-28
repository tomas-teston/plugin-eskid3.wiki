En esta parte se detalla cómo crear y desarrollar un primer plugin básico. En este plugin se realiza una visualización de barras con la ayuda de D3.js con los datos almacenados en Elasticsearch. En este caso se muestran los 5 primeros actores que más hablan en las obras de Shakespeare.

# 1. Registar la visualización

Para comenzar se crean los dos archivos [package.json](https://github.com/tomas-teston/plugin-eskid3/blob/master/package.json) e [index.js](https://github.com/tomas-teston/plugin-eskid3/blob/master/index.js)

El objeto uiExports describe qué extensión se utiliza para nuestro plugin. En este caso solo se utiliza una visualización  (visTypes) pero se pueden registrar varios tipos de visualización. La cadena que se introduce dentro de la matriz se pasará a RequireJS para la resolución de dependencias. RequireJs las resolverá dentro de nuestra carpeta public del plugin donde se puede hacer referencia a cualquier archivo que se desee.

```javascript
 uiExports: {
     visTypes: ['plugins/plugin-eskid3/plugin-eskid3']
 }
```

# 2. Definir la visualización

Se crea un nuevo archivo javascript dentro de la carpeta /public con nombre [plugin-eskid3.js](https://github.com/tomas-teston/plugin-eskid3/blob/master/public/plugin-eskid3.js). **Todos** los archivos javascript que se coloquen en esta carpeta deberán ser de tipo "RequireJS" (AMD) por eso el último paso será registrar la **función proveedor**.

Este archivo comienza incluyendo el controlador Angular que se encarga de sincronizar la vista con la lógica de negocio y los archivos que proporcionan estilos a nuestra plantilla HTML donde se visualiza el gráfico.

```javascript
require('plugins/plugin-eskid3/plugin-eskid3-Controller');
require('plugins/plugin-eskid3/plugin-eskid3.css');
``` 

El módulo **“ui/modules”** tiene un método llamado GET, que se utiliza para crear (o conseguir) módulos Angular.

El **controlador** [plugin-eskid3-Controller](https://github.com/tomas-teston/plugin-eskid3/blob/master/public/plugin-eskid3-Controller.js) es el encargado de sincronizar la vista con la lógica de negocio establecida en nuestro plugin mediante Angular y la variable **$scope** que nos proporciona.

Después, se define una **función proveedora** para la visualización. Esta es una función Angular cuyos parámetros son “auto-inyectados” por Angular. En este caso le pasamos los parámetros de servicios privados los cuales se utilizan para crear una instancia o cargar los servicios de los proveedores de Angular. Dentro de la función proveedora se utiliza el argumento Private pasado como parámetro para cargar un proveedor externo de tipo **“TemplateVisType”**. Es una forma sencilla de cargar módulos Angular a través de RequireJS.

Para poder **incluir agregaciones** en el proyecto se pide al proveedor externo un objeto de la clase **“Schemas”**. Para ello, se utiliza un Require tal y como hemos nombrado para los templates.

Después definimos la configuración de la visualización en la función proveedor:

* El campo **“name”** es el identificador interno utilizado para hacer referencia a dicha visualización. Este identificador debe ser único a nivel mundial por eso es importante meterle prefijos al nombre.

* Los campos **“tittle”** y **“description”** , como su propio nombre índica, son el título y la descripción que aparecerán en el panel de Kibana.

* El campo **“icon”** es el icono que se muestra en el panel de Kibana. Debe ser un nombre de clase de entre el listado que nos proporciona la fuente [Font awesome](http://fontawesome.io/icons/).

* El campo “Template” es el HTML encargado de realizar la visualización "[plugin-eskid3.html](https://github.com/tomas-teston/plugin-eskid3/blob/master/public/plugin-eskid3.html)". 

* **Params - Editor:** se encarga de incorporar una plantilla HTML para poder definir parámetros externos a nuestra visualización (**En este ejemplo no se utiliza**).

* **Schemas:** Se divide en dos grupos: metrics y buckets. En el grupo de ["metrics"](https://www.elastic.co/guide/en/kibana/current/metric-chart.html) y [buckets](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-filters-aggregation.html) se colocan las agregaciones para filtrar disponibles en Kibana.

Y, por último, registrar la función proveedora en el registro de vis_types: 
```javascript
(“require('ui/registry/vis_types').register(ClockProvider);”)
```

# 3. Programar el controlador

En este ejemplo el controlador se desliga de la parte de configuración. Recordar que se realiza el Require de este controlador en la parte de [configuración](https://github.com/tomas-teston/plugin-eskid3/blob/master/public/plugin-eskid3.js).

El primer paso que se realiza en el controlador es crear un módulo Angular para nuestro plugin: 

```javascript
var module = require('ui/modules').get('plugin-eskid3');
```

El siguiente paso es muy importante ya que incorporamos la librería D3.js encargada de realizar las visualizaciones: 

```javascript
var d3 = require('d3v4');
```

Después, se llama al método "controller" del módulo recogido anteriormente para instanciar un nuevo controlador que recibe como parámetros el nombre del controlador que vamos a colocar en nuestro html con la etiqueta Angular **NG-CONTROLLER** y una función anónima que recibe a su vez como parámetros, entro otras, la variable $scope proporcionada por Angular (más adelante se explica para que se utiliza): 

```javascript
module.controller('plugin-eskid3-Controller', function($scope, $element, $rootScope, Private) {
```

Al comienzo del controlador se realiza una petición de un filterManager con RequireJS. Se solicita un acceso a la factoría que se creo anteriormente para las visualizaciones con D3.js y traemos un objeto del tipo de la visualización (de esta manera se tiene el código más ordenado). 

```javascript
var filterManager = Private(require('ui/filter_manager'));
var vsFactory = Private(require('./lib/vis_bar'));
var vs = vsFactory.createVis("bar");
```


