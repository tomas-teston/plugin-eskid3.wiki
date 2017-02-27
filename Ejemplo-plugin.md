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


 