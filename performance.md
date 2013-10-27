Para optimizar el performance http y poder construir una webApp razonablemente rápida Cirrus.js incluye:

* Caché de rutas: las rutas solo se construyen en el primer request y de ahi en adelante solo se parsean.
* HTML, Js y Css desde tablas en Memoria: Para que la lectura de los templates desde disco no sea un obstáculo  los templates y assets se sirve desde una tabla en memoria que toma los contenidos en disco y los cachea.
* Cirrus Workers: Es la posibilidad de levantar Cirrus.js en varios puertos al mismo tiempo y mediante un load balancer aumentar la capacidad de concurrencia.

### Medición del performance:

Para tener una idea de hasta donde se puede llevar a Cirrus.js  se ha realizado un prueba de load testing usando la app de demostración vPedidos y Blitz.io:

**Maquina**
El servidor a user fue un Droplet de DigitalOcean con 2Gb de Ram, 2 Cores y 40Gb de disco SSD, corriendo Ubuntu 12.04 LTS y un vServer 7.14.

**Aplicación**
Se usó la applicación vPedidos [Pedidos](http://velneo.es/velneo-open-app/pedidos/), que tiene una base de 22.000 registros de pedidos y 34 clientes.