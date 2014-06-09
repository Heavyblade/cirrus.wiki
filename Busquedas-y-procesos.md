A partir de la versión 1.2 Cirrus.js es capaz de mapear rutas no solo a controladores sino tambien a objetos v7 Busqueda y Proceso, por lo que en tu router podrás crear rutas que Cirrus.js apuntará a la ejecución de algún proceso o búsqueda.

```javascript
	wApp.router.addRoutes({
                   "GET /mi_proceso.pro": "aliascaja/PROCESO",
                   "GET /mi_busqueda.bus"; "aliascaja/BUSQUEDA"
    })
```

### Que sucede cuando un ruta es enlazada a un proceso:

Cuando una ruta se enlaza a un proceso, Cirrus.js instanciará dicho proceso en 3er plano y le serán pasados **como texto** todos los parámetros que se envíen en el query string excepto el parametro 'fields', posteriormente será ejecutado; si el proceso tiene definida la variable **RESULT** el contenido de esta será entregado como respuesta, si dicha variable no esta definida o si su valor es una cadena vacia "" y el proceso tiene definida la salida como ficha o lista,  automáticamente Cirrus.js intentara mapear la lista de registros resultante del proceso a un JSON equivalente y este será devuelto en el response.

### Que sucede cuando un ruta es enlazada una búsqueda:

Cuando una ruta se enlaza a una búsqueda, Cirrus.js instanciará la misma en 3er plano y le serán pasados **como texto** todos los parámetros que se envíen en el query string excepto el parametro 'fields', posteriormente será ejecutada y automáticamente Cirrus.js intentara mapear la lista de registros resultante de la búsqueda a un JSON equivalente y este será devuelto en el response.


### Como acceder a las procesos o búsquedas:

Para acceder a tus procesos o búsquedas desde el navegador o debes añadir la extensión para ser explicitos en cuanto al recurso que se solicita:

procesos:

/mi_proceso.pro

busquedas:

/mi_busqueda.bus

### Indicando explicitamente los campos.

Por defecto Cirrus.js mapeará todos los campos de la tabla de salida de la búsqueda o proceso, pero si solo necesitas ciertos campos puedes indicarlos explícitamente mediante el parametro **fields** separando los campos en comas.

/my_busqueda.bus?fields=id,name,valor

```javascript
[{id: 1, name: 'primero', valor: 10}, {id: 2, name: 'segundo', valor: 20}, {id: 3, name: 'tercero', valor: 5}]
```
/my_proceso.pro?fields=id,clientes

```javascript
[{id: 1, clientes: 20}, {id: 2, clientes: 30}, {id: 3, clientes: 40}]
```

### Detección del tipo de dato y entrega al proceso o búsqueda.

Cirrus.js automáticamente intentará detectar el tipo de dato que viene en los parametros y aplicará la conversión correspondiente antes de realizar la asignación al proceso o búsqueda:

string | Tipo detectado |conversion | 
--- | --- | ---
"12345" | integer | 12345
"123,45" | float | 123.45
"123.45" | float | 123.45
"112,890.90" | float | 112890.90
"112.890,90" | float | 112890.90
"true" | Boolean | true
"01/12/2012" | Date |  new Date(2012, 12, 1)
"01-12-2012" | Date |  new Date(2012, 12, 1)
"1/12/12" | Date | new Date(2012, 12, 1)
"1-12-12" | Date | new Date(2012, 12, 1)
"2012/12/01" | Date | new Date(2012, 12, 1)
"5/25/2014 9:05:34 PM" | DateTime | new Date(2014, 4, 25, 21, 5, 34)
"Mon, 26 May 2014 02:05:34 GMT" | DateTime | new Date(2014, 4, 26, 2, 5, 34)
""2014-05-26T02:25:07.850Z"" | DateTime | new Date(2014, 4, 26, 2, 25, 7) 