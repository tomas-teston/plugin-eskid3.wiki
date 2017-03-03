Comenzamos a detallar cómo crear y desarrollar la estructura de un plugin para Kibana. Los pasos a seguir son los siguientes:

# 1. Registar la visualización

Todos los plugins son módulos npm por lo tanto, necesitamos al menos dos archivos: [package.json](https://github.com/tomas-teston/plugin-eskid3/blob/master/package.json) e [index.js](https://github.com/tomas-teston/plugin-eskid3/blob/master/index.js)



## Package.json

Es necesario colocar un archivo con nombre [package.json](https://github.com/tomas-teston/plugin-eskid3/blob/master/package.json) en la raíz del proyecto ya que es un archivo frecuente en proyectos que funcionan bajo npm. En él se especifica el nombre del plugin y también es aconsejable colocar una versión.

El valor del atributo “name” debe ser igual al nombre de la carpeta donde se encuentra el plugin. Esto no es obligatorio, pero es una buena práctica para que no se confunda cuando utilizar el nombre de la carpeta y cuando el nombre del package. Además, la instalación de plugins que no siguen estas reglas podría complicarse y confundirse.

Dentro del apartado “scripts” se encuentran las palabras reservadas de npm que nos permite realizar ciertas acciones sobre el plugin.

Las dependencias necesarias para que el plugin funcione correctamente son la especificadas en el apartado “devDependencies” en el [package.json](https://github.com/tomas-teston/plugin-eskid3/blob/master/package.json).

## Index.js

El segundo archivo que es obligatorio es el index.js el cual contiene el módulo principal a menos que se especifique otra cosa en el package.json. Este módulo recibe una referencia a un objeto Kibana y deberá crear una instancia de un plugin Kibana.

El objeto uiExports describe qué extensión se utiliza para nuestro plugin. En este caso solo se utiliza una visualización  (visTypes) pero se pueden registrar varios tipos de visualización. La cadena que se introduce dentro de la matriz se pasará a RequireJS para la resolución de dependencias. RequireJs las resolverá dentro de nuestra carpeta public del plugin donde se puede hacer referencia a cualquier archivo que se desee.

```javascript
 uiExports: {
     visTypes: ['plugins/plugin-eskid3/plugin-eskid3']
 }
```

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

Se programa el filtrado que se utiliza para localizar el contenido de los datos dentro de la respuesta que devuelve Elasticsearch ya que devuelve un objeto con más contenido y solo nos interesa (por el momento) los datos ofrecidos por las agregaciones. Se guarda en la variable **$scope.vis.aggs.bySchemaName['tags'][0]** la clave donde se encuentran estos datos dentro de nuestro array de objetos.

```javascript
$scope.filter = function(tag) {
	// Añadir un nuevo filtro a través del gestor de filtros
	filterManager.add(
		// El campo para filtrar, podemos obtenerlo desde la configuración
		$scope.vis.aggs.bySchemaName['tags'][0].params.field,
		// The value to filter for, we will read out the bucket key from the tag
		// El valor para filtrar, leeremos la clave del cubo de la etiqueta
		tag.label,
		// Whether the filter is negated. If you want to create a negated filter pass '-' here
		null,
		// The index pattern for the filter
		$scope.vis.indexPattern.title
	);
};
```

El siguiente paso es programar la recogida de datos que devuelve Elasticsearch al realizar una consulta. Para realizar esto se dispone de un método especial de Angular llamado **$watch** proporcionado por **$scope**. Este método espera a que haya una modificación de una variable y si esta variable es la que proporciona Kibana para devolver los datos de Elasticsearch (**“esResponse”**) tendremos localizados los datos dentro del controlador. En esta función se utiliza el filtro programado anteriormente para localizar la posición del bucket y acceder a los datos:

```javascript
$scope.$watch('esResponse', function(resp) {
	if (!resp) {
		$scope.tags = null;
		return;
	}
	// Retrieve the id of the configured tags aggregation
	var tagsAggId = $scope.vis.aggs.bySchemaName['tags'][0].id;
	// Retrieve the metrics aggregation configured
	var metricsAgg = $scope.vis.aggs.bySchemaName['tagsize'][0];
	// Get the buckets of that aggregation
	var buckets = resp.aggregations[tagsAggId].buckets;

	var min = Number.MAX_VALUE,
	max = - Number.MAX_VALUE;
	// Transform all buckets into tag objects
	/*$scope.tags*/ var data = buckets.map(function(bucket) {
	// Use the getValue function of the aggregation to get the value of a bucket
		var value = metricsAgg.getValue(bucket);
		// Finding the minimum and maximum value of all buckets
		min = Math.min(min, value);
		max = Math.max(max, value);
		return {
			label: bucket.key,
			value: value
		};
	});
	vs.updateData(data);
	vs.render(this);
	// Calculate the font size for each tag
	/*$scope.tags = $scope.tags.map(function(tag) {
		tag.fontSize = (tag.value - min) / (max - min) * (maxFontSize - minFontSize) + minFontSize;
		return tag;
	});*/
});
```

Una vez se tienen los datos cargados podemos dárselos a un objeto de visualización para que se encargue de imprimirla por pantalla.

```javascript
vs.updateData(data);
vs.render(this);
```

# 4. Objeto para visualizar con D3.js

Una vez se hacen los pasos anteriores se tendrían cargados los datos en un objeto el cual tiene disponible la librería D3.js: **[lib/vis_bar.js](https://github.com/tomas-teston/plugin-eskid3/blob/master/public/lib/vis_bar.js)**.

Para poder realizar la visualización se **da formato a los datos** y se pasan a la función **"data"** que D3 utiliza para enlazarlos con la visualización.


# 5. Ejecutando el plugin en Kibana

Para probar que todo funciona correctamente utilizando una terminal nos posicionamos en la carpeta del proyecto y ejecutamos el comando: `npm start` (Se da por hecho que Elasticsearch está ejecutandose antes de lanzar el comando).

A continuación, se coloca en la URL de nuestro navegador la siguiente dirección: `localhost:5601`. Debería devolver lo siguiente:

```
> plugin-eskid3@6.0.0 start /Users/Tomas/Desktop/Organizador/TFG/plugin-eskid3
> plugin-helpers start

 watching for changes  (295 files)
  log   [21:06:52.234] [info][listening] basePath Proxy running at https://localhost:5601/dgh
optmzr    log   [21:06:56.352] [info][status][ui settings] Status changed from uninitialized to disabled - uiSettings.enabled config is set to `false`
server    log   [21:06:56.392] [info][optimize] Waiting for optimizer completion
optmzr    log   [21:06:56.464] [info][optimize] Lazy optimization of bundles for kibana, timelion, sense-tests and status_page ready
optmzr    log   [21:06:56.509] [info] Plugin initialization disabled.
optmzr    log   [21:06:56.573] [info][optimize] Lazy optimization started
server    log   [21:06:56.584] [info][status][plugin:kibana@6.0.0-alpha1] Status changed from uninitialized to green - Ready
server    log   [21:06:56.643] [info][status][plugin:elasticsearch@6.0.0-alpha1] Status changed from uninitialized to yellow - Waiting for Elasticsearch
server    log   [21:06:56.691] [info][status][plugin:console@6.0.0-alpha1] Status changed from uninitialized to green - Ready
server    log   [21:06:57.137] [info][status][plugin:timelion@6.0.0-alpha1] Status changed from uninitialized to green - Ready
server    log   [21:06:57.157] [info][listening] Server running at https://localhost:5603
server    log   [21:06:57.159] [info][status][ui settings] Status changed from uninitialized to yellow - Elasticsearch plugin is yellow
server    log   [21:06:57.187] [info][status][plugin:elasticsearch@6.0.0-alpha1] Status changed from yellow to green - Kibana index ready
server    log   [21:06:57.188] [info][status][ui settings] Status changed from yellow to green - Ready
```

Se accede al apartado de visualizaciones en el menú de Kibana. Dentro de este panel debería aparecer la visualización que se acaba de crear.

![Imagen plugin ejemplo](https://github.com/tomas-teston/plugin-eskid3/blob/master/public/img/plugin_ejemplo.png)

Se selecciona el index "Shakespeare" y en el siguiente panel se introduce un tipo de métrica y dos agregaciones dentro de los "buckets" de tipo "terms":

1. Field: speaker.
2. Field: line_id.

El resultados debería enseñar una gráfica en la que se muestra los 5 "Speakers" en la que más lineas aparecen.

![Solución plugin 1](https://github.com/tomas-teston/plugin-eskid3/blob/master/public/img/solucion_ejemplo_1.png)

