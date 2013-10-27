Para optimizar el performance http y poder construir una webApp razonablemente rápida Cirrus.js incluye:

* Caché de rutas: las rutas solo se construyen en el primer request y de ahi en adelante solo se parsean.
* HTML, Js y Css desde tablas en Memoria: Para que la lectura de los templates desde disco no sea un obstáculo  los templates y assets se sirve desde una tabla en memoria que toma los contenidos en disco y los cachea.
* Cirrus Workers: Es la posibilidad de levantar Cirrus.js en varios puertos al mismo tiempo y mediante un load balancer aumentar la capacidad de concurrencia.

## Cirrus.js vs vModApache:

Lo primero sería indicar que ambos productos apuntan a scopes diferentes, Cirrus.js esta pensando para aplicaciones pequeñas o medianas, pues este server fue implementado con el objeto TCP de v7 que aunque muy funcional no tiene toda la flexibilidad necesaria para manejar concurrencia a alto nivel, así que Cirrus.js toma el enfoque de hacer fork, es decir, levantar varias veces el mismo procesos sobre varios puertos y con ello incrementar la capacidad de concurrencia.

vModApache por su parte además de ser una implementación nativa sobre el servidor web Apache tiene la grandísima ventaja de contar con 2 importantes caracteristicas: caché y refresco terciario, por lo que correr vModApache con pre-fork sobre un vServer el tiempo de accesso a disco es minimizado por la cache y además esta se mantiene actualizada gracias al refresco terciario, con lo que pueden lograr esquemas muchos más robustos y por supuesto potentes.

**pros y contras**

## Cirrus.js

**Pros**:
* Implementación de MVC, que permite estructurar mejor el código en cuento a los controladores y vistas, generando aplicaciones REST y API's de una forma más sencilla.
* Router más flexible para definir estructuras REST y rutas como parámetros personalizados
* Manejo de sesiones directamente directamente en los controladores.
* Implementación de templates dinámicos usando Handlebars.
* Cirrus.js workers atendiendo requests desde distintos puertos
* Editor visual de código para las vistas sin necesidad de parsear cadenas de texto en procesos.
* Muy buen rendimiento considerando el tipo de implementación.

**Contras**
* Proyecto Joven aún no tiene muchas implementaciones.
* Solo podrá soportar HTTP 1.0, dado que las versiones 1.1 y superiores requieren de un uso más flexible y complejo del protoco TCP y el objeto no tiene dicha flexibilidad y probablemente no la tenga.
* Al ser open-source su crecimiento y soporte depende del tiempo y voluntad de sus manteiners.


