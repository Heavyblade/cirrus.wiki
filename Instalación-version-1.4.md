La version 1.4 de cirrus.js esta enfocada ser embebida directamente dentro de otras aplicaciones sin usar el sistema de herencia que soporta velneo v7, para ello deben copiarse sus componentes desde la solución de Cirrus.js hacia la aplicación de destino, en el siguiente orden:

### 1. Pasar carpeta de datos:

Copia la carpeta "Cirrusjs" dentro de la caja de datos de la solución a la que vas a importar Cirrus.js.



![caja_datos](https://s3.amazonaws.com/cirrusjsassets/caja_datos.png)

### 2. Exportar e importar carpeta de scripts.

Exporta la carpeta scripts de la solución de cirrus core e importala de nuevo en tu proyecto, cuida que al importar de nuevo la estructura se mantenga pues al importar el vDevelop pondra los archivos dentro de una carpeta que representa la carpeta desde donde importaste, debe de quedar algo asi:

![caja_datos](https://s3.amazonaws.com/cirrusjsassets/estructura.png)

### 3. Copia los objetos visuales.
Dentro de la caja de objetos de Cirrus copia la carpeta "Cirrusjs" que tiene todo la UI y logica para la ejeución y administración de cirrus y pegala en la caja de objetos de tu solución, deberias de ver un mapeo uno a uno de los objetos de datos de los que se depende.


![caja_datos](https://s3.amazonaws.com/cirrusjsassets/mapeo.png)

### 4. Dale un lugar a Cirrus dentro de tu app.
Ahora que ya tienes todos lo componentes puedes llamar la acción "CIRRUS_PANEL_PPAL" desde donde mejor te convenga y desde allí podras ejecutar la parte visual y de configuración de Cirrus.


### 5. Configura Cirrus.

#### 5.1 Descarga los archivos web.

Finalmente, dado que Cirrus ahora no guarda sus archivos web dentro de la base de datos sino en un directorio externo deberás indicar en la configuraión, en donde esta este directorio, este directorio sigue las mismas convenciones que se describen en las [vistas](https://github.com/Heavyblade/cirrus/wiki/Vistas) solo que estas se aplican a una carpeta en disco en concreto, por ello Cirrus llega con una seria de templates y funcionalidades de base para que puedas iniciar tu desarrollo.

![caja_datos](https://s3.amazonaws.com/cirrusjsassets/web.png)

#### 5.2 Asigna contraseñas para CirrusDat y CirrusRest:

Si compraste los plugins de CirrusDat o CirrusRest en el boton de "configurar" podrás configurar el valor de los tokens y contraseñas para el acceso al cliente de datos (CirrusDat) o el API rest (CirrusRest).



![config](https://s3.amazonaws.com/cirrusjsassets/cirrus_config.png)

