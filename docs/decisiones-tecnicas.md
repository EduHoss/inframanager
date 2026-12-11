# Decisiones técnicas iniciales

## 1. Organización del proyecto

Se ha elegido una estructura de carpetas sencilla para separar los diferentes tipos de contenido del proyecto.

- `datos/`: contiene las representaciones de la información de InfraManager.
- `docs/`: contiene la documentación del proyecto.
- `evidencias/`: contiene capturas y resultados de las comprobaciones realizadas.

Esta organización facilita localizar los archivos y mantener el proyecto ordenado.

## 2. Información de referencia

Se ha elegido un servidor ficticio como primer ejemplo didáctico de InfraManager. Los datos de servidores, equipos, máquinas virtuales, servicios y direcciones IP mostrados en el proyecto son de demostración; no representan una infraestructura real ni deben utilizarse como configuración de producción.

Sus datos son:

- Identificador: SRV-001
- Nombre: servidor-web-01
- Dirección IP: 192.168.1.10
- Sistema operativo: Ubuntu Server
- Estado: activo

Se utiliza la misma información ficticia para poder comparar sus diferentes representaciones.

## 3. Elección de TXT

Se utilizará TXT para información sencilla y auxiliar porque es un formato de texto plano fácil de leer y editar.

## 4. Elección de CSV

Se utilizará CSV para inventarios y listados porque permite organizar los datos mediante filas y columnas.

## 5. Elección de HTML

Se utilizará HTML para presentar información de los recursos mediante una página web.

## 6. Elección de XML

Se utilizará XML para representar información estructurada y jerárquica.

Esta elección permite trabajar con elementos, atributos, contenido y relaciones de jerarquía, que son conceptos importantes de la primera unidad.

## 7. Elección de JSON

Se utilizará JSON para representar datos estructurados destinados al intercambio entre aplicaciones.

Se mantiene la distinción indicada en el manual entre lenguajes de marcas y notaciones de datos: JSON no se considera un lenguaje de marcas.

## 8. Elección de Markdown

Se utilizará Markdown principalmente para la documentación del proyecto porque permite crear documentos de texto sencillos de escribir y leer.

## 9. Codificación

Los archivos que contienen texto se trabajarán utilizando UTF-8 para mantener una codificación coherente y facilitar el uso de caracteres del idioma español.

## 10. Comprobación de los archivos

Se comprobará el comportamiento de los archivos utilizando herramientas adecuadas.

En el caso del XML se ha realizado una primera comprobación mediante Visual Studio Code y no se han detectado problemas.

En el caso del HTML se ha abierto el documento mediante Live Server para comprobar que el navegador muestra correctamente la información.

## Decisiones técnicas de la segunda quincena

### 1. Creación de la carpeta `web/`

Se ha creado la carpeta `web/` para separar las páginas web de los archivos de datos y de la documentación del proyecto.

Esta separación es adecuada para esta primera versión porque hace más sencillo localizar los archivos HTML y distinguir la presentación web de los demás formatos y documentos.

### 2. Creación de las tres páginas HTML

Se han creado tres páginas HTML: la página de inicio, el listado de servidores y la ficha individual del servidor `servidor-web-01`.

Esta estructura permite presentar y consultar la información del servidor en distintos niveles, desde una bienvenida inicial hasta los datos completos de un servidor concreto.

### 3. Uso de HTML5 semántico

Se ha utilizado HTML5 semántico con etiquetas como `header`, `nav`, `main`, `section` y `footer` para organizar el contenido de las páginas.

Esta decisión facilita comprender la función de cada parte del documento y mejora la estructura lógica de la web sin complicar innecesariamente esta primera versión.

### 4. Uso de enlaces relativos

Se han utilizado enlaces relativos para navegar entre las páginas de inicio, el listado de servidores y la ficha individual.

Los enlaces relativos son adecuados en esta fase porque mantienen las páginas conectadas dentro de la misma carpeta y no dependen de una dirección web externa.

### 5. Inclusión de una imagen SVG

Se ha guardado una imagen SVG dentro de `web/img/` y se ha incluido en la ficha del servidor mediante el elemento `img`, con un texto alternativo definido en el atributo `alt`.

Guardar la imagen en una carpeta propia ayuda a organizar los recursos de la web, mientras que el texto alternativo describe la imagen cuando no puede mostrarse y mejora la comprensión de su contenido.

### 6. Ausencia de CSS y JavaScript en esta fase

No se ha añadido CSS ni JavaScript, porque el objetivo actual es trabajar la estructura y la navegación mediante HTML.

Esta decisión permite centrarse en aprender HTML5 semántico y enlaces sin incorporar estilos o comportamientos que todavía no forman parte de esta primera versión.

## Decisiones técnicas de la práctica 4.1

### Formulario educativo y navegación

Se ha integrado `web/formulario.html` como demostración de las restricciones de formularios HTML y de la validación en el navegador. Reutiliza `web/css/estilos.css`, mantiene el enlace para saltar al contenido, la navegación semántica y las etiquetas asociadas a los campos. Se ha añadido el enlace «Formulario» a los menús de navegación existentes, conservando el resto de sus enlaces.

Los campos usan `type="email"`, `type="tel"` con un patrón explícito, `type="date"` con un límite `max` calculado en cada carga y `type="password"` con `minlength="8"`; los cuatro son obligatorios. Para cumpleaños del 29 de febrero en años no bisiestos se considera el 1 de marzo como aniversario.

### Privacidad y validación

El formulario es una práctica local: InfraManager no tiene backend ni sistema de cuentas. No se incluyen nombres de controles para serializar los datos, no se guarda ni transmite información, y el envío se cancela. El aviso visible indica que se usen solo datos ficticios y que no se introduzcan contraseñas reales. La comprobación de cliente no sustituye la validación que tendría que repetirse en un backend si se incorporase uno en el futuro.

### Comprobaciones

El alumno ha comunicado que las pruebas manuales del formulario se realizaron satisfactoriamente y que el borrador fue validado con W3C sin errores. La versión definitiva se validó con W3C Nu Html Checker y obtuvo 0 errores y 0 advertencias. No se añaden fechas ni capturas que no consten en el proyecto.