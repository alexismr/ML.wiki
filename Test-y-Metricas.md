 ## Test y Metricas

 
Para ejecutar las pruebas debe estar en la raíz de cada proyecto (Client y Server) y ejecutar el siguiente comando 

```bash
npm run test
```

Ejemplo:

  <img src="https://github.com/alexismr/ML/blob/main/doc/img/test.gif" width="800" height="350" />

### Coverage test
Para generar el reporte con el coverage se debe ejecutar el siguiente comando 
```bash
npm run ject:coverage
```
El anterior comando genera una carpeta dentro de la siguiente ruta client\coverage

  <img src="https://github.com/alexismr/ML/blob/main/doc/img/coverage.JPG" width="800" height="350" />

### Eslint reporte  
 En los proyectos se configuro Eslint para todo lo que tiene que ver con código limpio y buenas practicas

 El siguinete comando genera el reporte de Eslint 
 ```bash
  npm run lint-report
 ```
   <img src="https://github.com/alexismr/ML/blob/main/doc/img/eslint.JPG" width="800" height="350" />
  


  ## Para las pruebas se usaron las siguientes tecnologías 
  > #### front-end
  >  @testing-library/jest-dom
  >
  >  @testing-library/react
  >  @testing-library/react-hooks
  >  @testing-library/user-event
  >
  >  enzyme

  > #### back-end
  > chai ,  mocha  , supertest