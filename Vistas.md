## Estructura

Las vistas corresponde a archivos html asociados con acciones de controladores o archivos Javascript y Css,que siguen la siguiente estructura:

* views
  * controlador
    * action_1
    * action_2
* layouts
  * application
  * another_layout
* public
   * css
    * style.css
   * javascripts
    * javascript.js

en el caso de la app de Demo vPedidos se vé asi:

## Handlebars Templates:

Como se puede ver en el modo de edición en el tipo de archivo existe el tipo "template", esto implica que al momento de leer el codigo html para servirlo en lugar de servirlo directamente será pre-procesado usando [Handlebars](http://handlebarsjs.com/) lo que permite inducir el response JSON que sale del return de los controllers y procesar el archivo html como una plantilla, haciendo entonces el contenido HTMl dinámico, ejemplo:
