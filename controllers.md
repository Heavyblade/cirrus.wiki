## Controladores - Añade tu código

Al igual que en el modelo MVC, los controladores son los mediadores entre las peticiones y el acceso a los datos, asi tu definirás controladores para manejar tu lógica de negocios y el acceso a los datos del vServer.


### Crear controladores:

Para definir el controlador debes de añadir a wApp un objeto javascript con el nombre del controlador seguido de "Controller", dentro de el definiras metodos que contendran la lógica de negocios y que tendrán acceso a la lista de parametros de la petición y finalmente el objeto JSON que representa la respuesta.

Definición del controlador

```javascript
wApp.usersController = {
	index: function(params){
		// tu lógica
		return(algun_objeto_json);
	},
	show: function(params){
		// tu lógica
		return(algun_objeto_json);
	}
}
```

### Filtros (version >= 1.4)

Si deseas ejecutar una acción antes de que se ejecute el código del controlador puedes añadir un key "before" en el controller y la salida de esta función seran los parámetros de controlador, asi:

```javascript
wApp.usersController = {
     show: function(params) {
            // El objeto params corresponderá a la salida de la función "before"
            // params.hola => "mundo"
     },
     before: function(params) {
             params.hola = "mundo";
             return(params);
     }
}
```