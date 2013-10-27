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
