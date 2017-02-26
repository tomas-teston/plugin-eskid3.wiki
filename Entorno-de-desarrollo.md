## **Configuración**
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

## **Preparación del entorno**
En este apartado se describe que procedimientos hay que seguir para tener listo todo lo necesario para comenzar a desarrollar plugins en Kibana.

###Descargar Kibana
Para poder desarrollar plugins es necesario tener una instancia local de Kibana instalada en local. La versión de Kibana que se utiliza en este proyecto para desarrollar las pruebas es la 6.0.0 disponible en el repositorio GitHub de [elastic/kibana](https://github.com/elastic/kibana/). Clonamos el proyecto utilizando Git (`git clon [URL PROYECTO GITHUB]`) o descargando el .zip directamente.

###Instalar las dependencias en Kibana
Después de descargar Kibana se instalan las dependencias descritas en el archivo 'package.json' en el apartado 'devDependencies' utilizando Node Package Manager (NPM) para que Kibana funcione correctamente. Para ello ejecutamos el siguiente comando: `npm instalo`

###Poniendo en marcha la versión de Elasticsearch apropiada
El proyecto de Kibana que nos hemos descargado nos permite descargar la versión de Elasticsearch adecuada. Para poder descargarla basta con situarse con la terminal en la carpeta del proyecto y ejecutar el siguiente comando: `npm run elasticsearch`.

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

