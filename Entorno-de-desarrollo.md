# **Configuración**
Para este proyecto se utilizo la siguiente configuración:
* Hardware: MacBook Air 13’  (v.2013 - 1.7GHz Intel Core I5, 8GB DDR3 SDRAM, 256GB SSD)
* Sistema operativo: Mac OS Mavericks (v. 10.9.5)
* Gráficos: Intel HD Graphics 5000 1536 MB
* Editor de texto: Sublimetext 3
* Peticiones HTTP: curl (v. 7.49.0) o POST-MAN
* Java: (v. 1.8) 
* NodeJS (v 6.9.1)
* Node Package Manager [NPM] (v. 3.10.9)
* Git (2.10.1)
* Elasticsearch (v. 6.0.0)
* Kibana (v. 6.0.0)

***
>__NOTA IMPORTANTE:__ Añadir a las variables del sistema la variable JAVA_HOME cuyo valor sea la dirección donde se encuentre instalado Java Development Kit (JDK) ([Ver instrucciones](https://github.com/tomas-teston/plugin-eskid3/wiki/Configuración-de-la-variable-de-entorno-JAVA_HOME)).
***
>__NOTA IMPORTANTE:__ Si tenemos una máquina de 32 bits es posible que tengamos que modificar el heap máximo y mínimo de Java. Para realizar esto añadimos a las variables del sistema una variable con nombre _JAVA_OPTIONS y la asociamos el valor: -Xmx512m -Xms512m.
***

# **Preparación del entorno**
En este apartado se describe que procedimientos hay que seguir para tener listo todo lo necesario para comenzar a desarrollar plugins en Kibana.

***
>__NOTA IMPORTANTE:__ El nombre del plugin utilizado es plugin-eskid3. Si desea cambiarlo sustituya en TODOS los archivos que aparezca por el que desee.
***

## Descargar Kibana
Para poder desarrollar plugins es necesario tener una instancia local de Kibana instalada en local. La versión de Kibana que se utiliza en este proyecto para desarrollar las pruebas es la 6.0.0 disponible en el repositorio GitHub de [elastic/kibana](https://github.com/elastic/kibana/). Clonamos el proyecto utilizando Git (`git clon [URL PROYECTO GITHUB]`) o descargando el .zip directamente.

## Instalar las dependencias en Kibana
Después de descargar Kibana se instalan las dependencias descritas en el archivo 'package.json' en el apartado `devDependencies` utilizando Node Package Manager (NPM) para que Kibana funcione correctamente. Para ello ejecutamos el siguiente comando: `npm install`

***
>NOTA: Hay que instalar aparte la dependencia con la librería D3.js con el comando `npm install d3v4 --save`.
***

## Poniendo en marcha la versión de Elasticsearch apropiada
El proyecto de Kibana descargado permite descargar la versión de Elasticsearch adecuada. Para poder descargarla basta con situarse con la terminal en la carpeta del proyecto y ejecutar el siguiente comando: `npm run elasticsearch`.

Este comando no solo descarga Elasticsearch si no que lo ejecuta. Para comprobar que todo está funcionando correctamente accedemos a la siguiente dirección con nuestro navegador: http://localhost:9200. Si todo ha ido bien devolverá lo siguiente:

```JSON
 {
  "name" : "REZ6-tC",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "5jVe9FVKQSyzWphXbkJA1Q",
  "version" : {
    "number" : "6.0.0-alpha1",
    "build_hash" : "32e6fcf",
    "build_date" : "2016-11-23T15:57:31.884Z",
    "build_snapshot" : true,
    "lucene_version" : "6.3.0"
  },
  "tagline" : "You Know, for Search"
 }
```

## Cargar datos en Elasticsearch
Antes de introducir datos en Elasticsearch se necesita crear un índice (índex) en el que se introducirán los datos. Para hacer esto se realiza una asignación del esquema de los datos que tendrá el índice (en este caso se mapea de forma explícita los siguientes campos: “speaker” y “play_name”) realizando una petición HTTP a Elasticsearch (se da por hecho que está lanzado Elasticsearch) con CURL ejecutando el siguiente comando:

```JSON
curl -H 'Content-Type: application/json' -XPUT http://localhost:9200/shakespeare -d '
{
 "mappings" : {
  "_default_" : {
   "properties" : {
    "speaker" : {"type": "string", "index" : "not_analyzed" },
    "play_name" : {"type": "string", "index" : "not_analyzed" },
    "line_id" : { "type" : "integer" },
    "speech_number" : { "type" : "integer" }
   }
  }
 }
}
';
```

A continuación, se carga la muestra de ejemplo que nos proporciona Kibana ([Shakespeare.json](https://download.elastic.co/demos/kibana/gettingstarted/shakespeare.json)). Para eso se realiza una petición HTTP a Elasticsearch con los datos que se han descargado ejecutando el siguiente comando en la terminal: `curl -H 'Content-Type: application/x-ndjson' -XPOST 'localhost:9200/shakespeare/_bulk?pretty' --data-binary @shakespeare.json `

Para comprobar que todo ha ido correctamente se ejecuta el siguiente comando en la terminal: `curl 'localhost:9200/_cat/indices?v'`. Debería devolver lo siguiente (en el que aparece el index shakespeare creado):

```
health status index               pri rep docs.count docs.deleted store.size pri.store.size
yellow open   bank                  5   1       1000            0    418.2kb        418.2kb
yellow open   shakespeare           5   1     111396            0     17.6mb    
```

## Seleccionando un index en Kibana.
Para poder seleccionar un index en Kibana se tiene que lanzar Kibana. Para ello, se selecciona la carpeta Kibana/bin y se ejecuta el archivo con nombre “Kibana” (Se da por hecho que Elasticsearch está lanzado antes de ejecutar Kibana). Debería devolver lo siguiente (Nota: es un proceso que suele tardar varios minutos):

```
  log   [18:52:02.469] [info][optimize] Optimizing and caching bundles for kibana, timelion, sense-tests and status_page. This may take a few minutes
  log   [18:53:32.898] [info][optimize] Optimization of bundles for kibana, timelion, sense-tests and status_page complete in 90.42 seconds
  log   [18:53:32.955] [info][status][plugin:kibana@6.0.0-alpha1] Status changed from uninitialized to green - Ready
  log   [18:53:33.038] [info][status][plugin:elasticsearch@6.0.0-alpha1] Status changed from uninitialized to yellow - Waiting for Elasticsearch
  log   [18:53:33.076] [info][status][plugin:console@6.0.0-alpha1] Status changed from uninitialized to green - Ready
  log   [18:53:33.404] [info][status][plugin:timelion@6.0.0-alpha1] Status changed from uninitialized to green - Ready
  log   [18:53:33.412] [info][listening] Server running at http://localhost:5601
  log   [18:53:33.414] [info][status][ui settings] Status changed from uninitialized to yellow - Elasticsearch plugin is yellow
  log   [18:53:33.430] [info][status][plugin:elasticsearch@6.0.0-alpha1] Status changed from yellow to green - Kibana index ready
  log   [18:53:33.431] [info][status][ui settings] Status changed from yellow to green - Ready
```

Para arrancar Kibana se accede a la siguiente URL: `localhost:5601`. Se muestra el panel de Kibana en el navegador. Para definir el índice en Kibana se accede a la opción `management` en el menú situado en la parte izquierda del panel. Dentro de `management` se selecciona `Index Patterns` y posteriormente el botón `add new`. Se coloca en `Index name or pattern` el nombre del `index` que se creo anteriormente y se deshabilita la opción `Index contains time-based events`.

***
>NOTA: Cuando se define un índice debe coincidir con el nombre que se le dio en Elasticsearch (y por lo tanto debe existir). Además, el índice debe contener datos.



