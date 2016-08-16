La version 1.4 de cirrus.js esta enfocada ser embebida directamente dentro de otras aplicaciones sin usar el sistema de herencia que soporta velneo v7, para ello deben copiarse sus componentes desde la solución los componentes a la aplicación que la contendrá, en el siguiente orden:

### 1 Pasar carpeta de datos:

Copia la carpeta "Cirrusjs" dentro de la caja de datos de la solución a la que vas a importar Cirrus.js.

![caja_datos](https://s3.amazonaws.com/cirrusjsassets/caja_datos.png)

## 2 exportar e importar carpeta de scripts.

Exporta la carpeta scripts de la solución de cirrus core e importala de nuevo en tu proyecto, cuida que al importar de nuevo la estructura se mantenga pues al importar el vDevelop pondra los archivos dentro de una carpeta que representa la carpeta desde donde importaste, debe de quedar algo asi:

![caja_datos](https://s3.amazonaws.com/cirrusjsassets/estructura.png)

