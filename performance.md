Para optimizar el performance http y poder construir una webApp razonablemente rápida Cirrus.js incluye:

* Caché de rutas: las rutas solo se construyen en el primer request y de ahi en adelante solo se parsean.
* HTML, Js y Css desde tablas en Memoria: Para que la lectura de los templates desde disco no sea un obstáculo  los templates y assets se sirve desde una tabla en memoria que toma los contenidos en disco y los cachea.
* Cirrus Workers: Es la posibilidad de levantar Cirrus.js en varios puertos al mismo tiempo y mediante un load balancer aumentar la capacidad de concurrencia.