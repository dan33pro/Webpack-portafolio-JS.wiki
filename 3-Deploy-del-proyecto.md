### Variables de Entorno

Es importante considerar las variables de entorno va 
a ser un espacio seguro donde podemos guardar datos sensibles.

1. Instalamos la dependencia necesaría con

    ```npm
    npm install dotenv-webpack -D
    ```
2. Añadimos la configuración necesaría

    - Creamos un archivo `.env` donde van a estar las variables de entorno

    > Este archivo no se sube al repositorio, y es secreto, el unico que
    va a ser publico es un archivo llamado `.env-example`, que también
    crearemos ahora.

3. Nos vamos al archivo [webpack.config.js](https://github.com/dan33pro/Webpack-portafolio-JS/blob/main/webpack.config.js) y agregamos:

    ```javascript
    const Dotenv = require('dotenv-webpack');
    ```

    También en el arreglo de `plugins` vamos a introducri

    ```javascript
    new Dotenv(),
    ```

4. Ya configurada la dependencia, vamos al archivo [getData.js](https://github.com/dan33pro/Webpack-portafolio-JS/blob/main/src/utils/getData.js) que esta dentro de `src/utils/`.

    - Reemplazamos la linea

    ```javascript
    const API = 'https://randomuser.me/api/';
    ```

    Por

    ```javascript
    const API = process.env.API;
    ```

5. Por ultimo compilamos `npm run build`

### Webpack en modo desarrollo

1. Vamos a crear un nuevo archivo de configuración para separar las de
desarrollo de las de producción, el archivo lleva el nombre de
`webpack.config.dev.js`, en el copiamos todo lo de nuestro archivo
[webpack.config.js](https://github.com/dan33pro/Webpack-portafolio-JS/blob/main/webpack.config.js) pero removemos las siguientes lineas:

    ```javascript
    const CssMinimizerPlugin = require('css-minimizer-webpack-plugin');
    const TerserPlugin = require('terser-webpack-plugin');
    ```

    ```javascript
    optimization: {
        minimize: true,
        minimizer: [
            new CssMinimizerPlugin(),
            new TerserPlugin(),
        ]
    }
    ```

    Esto porque, en el modo desarrollo no nos intereza optimizar ni el `css`, ni el `JavaScript`, también añadimos la siguiente propiedad al `module.exports` 

    ```javascript
    mode: 'development',
    ```

2. Ahora nos movemos a nuestro archivo [package.json](https://github.com/dan33pro/Webpack-portafolio-JS/blob/main/package.json) y reemplazamos el `script` : 

    ```json
    "dev": "webpack --mode development"
    ``` 

    Por 

    ```json
    "dev": "webpack --config webpack.config.dev.js"
    ```
3. compilamos

    ```npm
    npm run dev
    ```

### Webpack en modo producción

Ahora vamos a configurar el `Modo Producción` que ya esta separado, pero ahora queremos limpiar los archivos que van quedando en la carpeta `dist` tras cada compilación, para esto necesitamos añadir una linea a nuestro archivo de configuración `clean: true`

```javascript
output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
    assetModuleFilename: 'assets/images/[hash][ext][query]',
    clean: true,
},
```

#### Antes de Webpack 5

Anteriormente teniamos que instalar una dependencia con

```npm
npm install clean-webpack-plugin -D
```

Y en el archivo de [webpack.config.js](https://github.com/dan33pro/Webpack-portafolio-JS/blob/main/webpack.config.js) y agregabamos la siguiente constante

```javascript
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
```

Con el siguiente plugin en el arreglo `plugins` ademas de los que ya estaban

```javascript
new CleanWebpackPlugin(),
```

Y por ultimpo se reemplazaba la linea 

```json
"build": "webpack --mode production",
```

Por 

```json
"build": "webpack --mode production --config webpack.config.js",
```

### Webpack Watch

Este modo nos permite estar escuchando los cambios de nu proyecto y 
compilar segun cuando es necesario, para activarlo necesitamos configurar
nuestra archivo [webpack.config.dev.js](https://github.com/dan33pro/Webpack-portafolio-JS/blob/main/webpack.config.dev.js), añadiendo la linea
    
    ```javascript
    watch: true,
    ```

Con esto veremos que al correr `npm run dev` se quedara esperando en 
la consola cambios. Otra forma de activarlo es en [package.json](https://github.com/dan33pro/Webpack-portafolio-JS/blob/main/package.json) donde
podemos añadir el siguiente script, con la configuarción que queramos:

```json
"build:watch": "webpack --watch --config webpack.config.js"
```

### Deploy a Neltify

Para hacer este despliegue agregamos un nuevo archivo `netlify.toml` donde agregaremos
la carpeta que quermos subir y el comando de compilación a produción, quedaría así:

```toml
[build]
    publish = "dist"
    command = "npm run build"
```

Subimos cambios a la nube, al cargar el proyecto en `Netlify` veremos que el archivo `.env` no se carga
porque no tiene permisos para hacerlo, en su lugar creamos un archivo `create-env.js` dentro de un folder `scripts` con lo siguiente:

```javascript
const fs = require('fs');
fs.writeFileSync('./.env', `API = ${process.env.API} \n`);
```

Y en `Netlify` en la sección de `enviroment` podemos editar las `variables de entorno`
acá agregamos `API`, y en nuestro script de `build` de [package.json](https://github.com/dan33pro/Webpack-portafolio-JS/blob/main/package.json) lo reemplasamos por:

```json
"build": "node ./scripts/create-env.js && webpack --mode production --config webpack.config.js",
```

Netlify reconocera los cambios en enl repositorio y volvera a compilar y publicar, [Resultado](https://6340110bd130450009ad8414--legendary-entremet-fcbcbc.netlify.app/)
