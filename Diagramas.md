

## Diagrama de Secuencia 

> Obtener Items
 <img src="https://github.com/alexismr/ML/blob/main/doc/wiki/detalleitems.png" width="800" height="500" />

> Obtener Detalle Item
 <img src="https://github.com/alexismr/ML/blob/main/doc/wiki/obteneritems.png" width="800" height="500" />

## Diagrama de Componentes
 <img src="https://github.com/alexismr/ML/blob/main/doc/wiki/componentes.png" width="500" height="100" />


>codigo https://www.websequencediagrams.com/
```
Client->Server: GET /items/:id
Server->API-MELI: GET: api.mercadolibre.com/items/:id
Server->API-MELI: GET: api.mercadolibre.com/items/:id/description
opt Connection Success
note over Server,API-MELI: async
API-MELI-->Server:response item
API-MELI-->Server:response description
Server->Server:generate DTO
Server-->Client:response HttpStatus:200
else connection failed
Server->Server:generate custom error
Server-->Client:response HttpStatus:500
end

```