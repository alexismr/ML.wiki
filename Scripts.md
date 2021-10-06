## Cliente
```
    "start": "concurrently \"npm run build \" \"webpack serve  --env environment=dev\"",
    "start-prod": "concurrently \"npm run webpack-production \" \"webpack serve  --env environment=prod\"",
    "build": "npm run webpack-dev",
    "test": "jest",
    "ject": "jest --watchAll",
    "ject:coverage": "jest --coverage",
    "webpack-dev": "webpack --env environment=dev",
    "build-dev": "npm run webpack-dev",
    "build-production": "npm run webpack-production",
    "watch-webpack-dev": "webpack --env environment=dev --watch --color",
    "webpack-production": "webpack --env environment=prod",
    "lint": "eslint src --ext tsx ",
    "lint-report":"eslint src --ext tsx  --format html -o ./eslint/report.html",
    "lint-and-fix": "eslint . --ext .tsx --fix"
```

#### Compila y ejecuta el proyecto  en ambiente Desarrollo
```sh
npm run start
```
#### Compila y ejecuta el proyecto  en ambiente produccion
```sh
npm run start-prod
```
#### Compila el proyecto  en ambiente desarrollo
```sh
npm run build 
```

#### Ejecuta test
```js
npm run test //ejecuta set de pruebas
npm run ject//ejecuta set de pruebas y permite opciones de desarrollo
npm run ject:coverage //genera reporte de coverage 
```
## Servidor
```
    "build": "tsc",
    "start": "concurrently \"tsc --watch\" \"nodemon dist/src/index.js\"",
    "test": "tsc && mocha dist/**/*.spec.js",
    "lint": "eslint src --ext ts",
    "lint-and-fix": "eslint . --ext .ts --fix",
    "tsc": "tsc"

```
#### Compila el proyecto 
```sh
npm run build
```
#### Ejecuta el servidor y queda escuchando cambios
```sh
npm run start
```

#### Ejecuta test
```sh
npm run test
```