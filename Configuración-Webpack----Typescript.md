 ## Configuración Webpack
 
En la carpeta **config** se encuentran los archivos de configuración por ambiente 
>### Desarrollo
> webpack.dev.js

Contiene toda la configuración para el ambiente desarrollo.
En las configuraciones más destacadas se encuentran las siguientes:
> ####  DevServer
```javascript
    devServer: {
        historyApiFallback: true,
        static: {
          directory: path.join(ROOT,'/dist/'),
        },
        open: true,
        hot: true,
        port: 9000
      },
```
> ####  ESLint 

```javascript
 plugins: [
        new CleanWebpackPlugin(),
        new HtmlWebpackPlugin({
          template: path.resolve(__dirname, "../public", "index.html"),
          favicon: './public/favicon.ico'
        }),
        new HotModuleReplacementPlugin(),
        new ForkTsCheckerWebpackPlugin({
          async: false,
        }),
        new ESLintPlugin({
          extensions: ["js", "jsx", "ts", "tsx"],
        }),

        new CopyWebpackPlugin({
          patterns: [{ from: './src/assets/img/*.*', to: 'assets/img/[name][ext]'}]
          }  )
      ]
```
Ejemplo 

  <img src="https://github.com/alexismr/ML/blob/main/doc/img/webpackconfig.gif" width="800" height="350" />

>### Configuración Producción
> webpack.prod.js
```javascript
   plugins: [
       new CleanWebpackPlugin(),
        new HtmlWebpackPlugin({
          template: path.resolve(__dirname, "../public", "index.html"),
          favicon: './public/favicon.ico'
        }),

        new MiniCssExtractPlugin({    
          filename: '[name].css',
          chunkFilename: '[id].css'
        }),
        new HotModuleReplacementPlugin(),
        new ForkTsCheckerWebpackPlugin({
          async: false,
        }),
        new ESLintPlugin({
          extensions: ["js", "jsx", "ts", "tsx"],
        }),
        new CopyWebpackPlugin({
          patterns: [{ from: './src/assets/img/*.*', to: 'assets/img/[name][ext]'}]
          }
        )


      ],

      optimization: {
        minimize: true,
        minimizer: [ new CssMinimizerPlugin() ],
      },
```
 ## Configuración TypeScript

>### Configuración Base
> tsconfig.json.json
```json
{
  "compilerOptions": {
    "target": "es5",                          
    "module": "esnext",                     
    "lib": [
      "dom",
      "es6",
      "esnext"
    ],                             
    "jsx": "react-jsx",                               
    "importHelpers": true,     
    "strict": true,    
    "moduleResolution": "node",
    "esModuleInterop": true,
  },
 "include": ["./src/**/*" ,"./modules.d.ts" ]
}
```
>### Desarrollo
> tsconfig.dev.json
```json
{
  "extends": "../tsconfig.json",
  "compilerOptions": {
      "baseUrl": ".",
      "jsx": "react-jsxdev",
      "sourceMap": true,   
  }
}
```

>### Producción
> tsconfig.prod.json
```json
{
    "extends": "../tsconfig.json",
    "compilerOptions": {
      "sourceMap": false, 
      "baseUrl": ".",
      "jsx": "react-jsx"
    }
  }
```
