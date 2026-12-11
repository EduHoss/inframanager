# Pruebas y comprobaciones

## 1. Comprobación del documento XML en Visual Studio Code

Se ha abierto el archivo `datos/servidor-001.xml` en Visual Studio Code.

El editor no mostró problemas en el documento y el panel de problemas indicó:

**0 problemas**

Esta comprobación se ha registrado mediante una captura de pantalla.

Evidencia:

- `evidencias/evidencia-xml-0-pr.png`

## 2. Comprobación del documento XML

El archivo `datos/servidor-001.xml` se ha comprobado utilizando un validador XML.

El resultado obtenido fue que el documento se aceptó como XML válido por la herramienta utilizada.

Esta comprobación permite confirmar que el documento ha superado esa prueba. Sin embargo, todavía no se ha definido una DTD o un esquema XSD para establecer las reglas específicas del vocabulario de InfraManager.

Evidencia:

- `evidencias/evidencia-xml-valido.png`

## 3. Comprobación del documento HTML

El archivo `datos/servidor-001.html` se ha abierto mediante Live Server.

La información del servidor se mostró correctamente en el navegador.

Evidencia:

- `evidencias/evidencia-html-navegador.png`

## 4. Comprobación de la codificación

Se ha comprobado en Visual Studio Code que el archivo `datos/servidor-001.xml` está utilizando la codificación UTF-8.

Además, el propio documento XML declara explícitamente esta codificación mediante:

`encoding="UTF-8"`

La utilización de UTF-8 permite mantener una codificación coherente para los documentos de texto del proyecto.

## Resultado

Las pruebas realizadas permiten comprobar que:

- El documento XML creado no presenta problemas en Visual Studio Code.
- El documento XML ha sido aceptado como válido por el validador utilizado.
- El documento HTML se muestra correctamente en el navegador.
- El archivo XML utiliza la codificación UTF-8.

Las pruebas se han realizado sobre los archivos actuales del proyecto y las capturas se conservan en la carpeta `evidencias`.

## Pruebas de navegación HTML

Las siguientes comprobaciones se han realizado manualmente en el navegador:

1. Se abre correctamente `web/index.html`.
2. Desde la página de inicio se accede a `web/servidores.html`.
3. Desde el listado se accede a `web/servidor-web-01.html`.
4. Desde la ficha se puede volver al inicio y al listado.
5. La imagen local del servidor se muestra correctamente.

El resultado de las pruebas ha sido satisfactorio.

## Validación HTML con W3C

Se comprobaron las siguientes páginas con W3C Nu Html Checker, mediante la carga de cada archivo HTML:

- `web/index.html`
- `web/servidores.html`
- `web/servidor-web-01.html`

En las tres capturas, el comprobador muestra que la revisión se completó sin errores ni advertencias. Las imágenes indican que se utilizó Nu Html Checker con vnu 26.12.8. No se aprecia una fecha de validación en las capturas, por lo que queda pendiente de confirmar.

Evidencias:

- `evidencias/validacion-html-inicio.png`
- `evidencias/validacion-html-servidores.png`
- `evidencias/validacion-html-servidor-detalle.png`

### Validación final tras incorporar CSS

Se validaron los archivos actuales después de incorporar la hoja de estilos CSS, utilizando W3C Nu Html Checker mediante la opción **File Upload**.

| Página | Archivo validado | Resultado |
|---|---|---|
| Inicio | `web/index.html` | 0 errores y 0 advertencias |
| Servidores | `web/servidores.html` | 0 errores y 0 advertencias |
| Ficha del servidor | `web/servidor-web-01.html` | 0 errores y 0 advertencias |

Evidencias:

- `evidencias/validacion-html-inicio-final.png`
- `evidencias/validacion-html-servidores-final.png`
- `evidencias/validacion-html-servidor-detalle-final.png`

## Revisión manual de accesibilidad

Se han realizado comprobaciones manuales de teclado en las tres páginas indicadas. Las verificaciones que requieren lector de pantalla, o que no se han confirmado expresamente, siguen pendientes.

### `web/index.html`

| Comprobación | Estado | Observaciones |
|---|---|---|
| Recorrer los enlaces con Tab y Mayús+Tab | Superada | Comprobación manual confirmada, también a 390 px. |
| Comprobar que el foco se distingue visualmente | Superada | Comprobación manual confirmada, también a 390 px. |
| Activar «Saltar al contenido» con el teclado | Superada | Comprobación manual confirmada. |
| Recorrer los enlaces y llegar al contenido principal con el foco | Superada | Comprobación manual confirmada. |
| Comprobar que `aria-current` identifica la página actual en el menú | Superada | Comprobación manual confirmada. |
| Comprobar el anuncio de `aria-current` mediante lector de pantalla | No comprobada | No se ha realizado la comprobación con lector de pantalla. |
| Revisar la claridad de los textos de los enlaces | Superada | Comprobación manual confirmada. |
| Revisar los encabezados de la tabla de servidores | No aplicable | Esta página no contiene la tabla de servidores. |
| Comprobar el texto alternativo de la imagen | No aplicable | Esta página no contiene la imagen del servidor. |
| Comprobar la lectura y navegación a 390 px | Superada | Menú navegable con teclado; contenido legible y sin cortes. No hay desplazamiento horizontal de toda la página. |

### `web/servidores.html`

| Comprobación | Estado | Observaciones |
|---|---|---|
| Recorrer los enlaces con Tab y Mayús+Tab | Superada | Comprobación manual confirmada, también a 390 px. |
| Comprobar que el foco se distingue visualmente | Superada | Comprobación manual confirmada, también a 390 px. |
| Activar «Saltar al contenido» con el teclado | Superada | Comprobación manual confirmada. |
| Recorrer los enlaces y llegar al contenido principal con el foco | Superada | Comprobación manual confirmada. |
| Comprobar que `aria-current` identifica la página actual en el menú | Superada | Comprobación manual confirmada. |
| Comprobar el anuncio de `aria-current` mediante lector de pantalla | No comprobada | No se ha realizado la comprobación con lector de pantalla. |
| Revisar la claridad de los textos de los enlaces | Superada | Comprobación manual confirmada. |
| Comprobar que los encabezados identifican correctamente las columnas | Superada | Comprobación manual confirmada. |
| Comprobar el anuncio de encabezados de tabla mediante lector de pantalla | No comprobada | No se ha realizado la comprobación con lector de pantalla. |
| Comprobar el texto alternativo de la imagen | No aplicable | Esta página no contiene la imagen del servidor. |
| Comprobar la lectura y navegación a 390 px | Superada | Menú navegable con teclado; contenido legible y sin cortes. No hay desplazamiento horizontal de toda la página. |
| Comprobar el desplazamiento horizontal de la tabla a 390 px | Superada | La tabla se desplaza dentro de su contenedor sin desplazar horizontalmente la página completa. |

### `web/servidor-web-01.html`

| Comprobación | Estado | Observaciones |
|---|---|---|
| Recorrer los enlaces con Tab y Mayús+Tab | Superada | Comprobación manual confirmada, también a 390 px. |
| Comprobar que el foco se distingue visualmente | Superada | Comprobación manual confirmada, también a 390 px. |
| Activar «Saltar al contenido» con el teclado | Superada | Comprobación manual confirmada. |
| Recorrer los enlaces y llegar al contenido principal con el foco | Superada | Comprobación manual confirmada. |
| Comprobar que `aria-current` identifica la página actual en la ruta de navegación | Superada | Comprobación manual confirmada. |
| Comprobar el anuncio de `aria-current` mediante lector de pantalla | No comprobada | No se ha realizado la comprobación con lector de pantalla. |
| Revisar la claridad de los textos de los enlaces | Superada | Comprobación manual confirmada. |
| Revisar los encabezados de la tabla de servidores | No aplicable | Esta página no contiene la tabla de servidores. |
| Comprobar que el texto alternativo describe adecuadamente la imagen | Superada | Comprobación manual confirmada. |
| Comprobar el anuncio del texto alternativo mediante lector de pantalla | No comprobada | No se ha realizado la comprobación con lector de pantalla. |
| Comprobar la lectura y navegación a 390 px | Superada | Menú navegable con teclado; contenido legible y sin cortes. No hay desplazamiento horizontal de toda la página. |

## Revisión visual y responsive

Se revisaron capturas de las tres páginas a 1366 px, 768 px y 390 px. El navegador no se puede identificar a partir de las capturas y estas no muestran la fecha de realización. Las observaciones se limitan a lo visible en cada captura; cuando el pie o parte del contenido queda fuera del área capturada, su presentación completa queda pendiente de comprobar desplazándose por la página.

| Página | Anchura | Resultado y observaciones | Evidencia |
|---|---:|---|---|
| Inicio | 1366 px | Revisada. Cabecera y contenido son legibles; el menú ocupa dos filas. El pie aparece en la captura y no se aprecia desbordamiento horizontal de la página. | `evidencias/revision-index-1366px.png` |
| Inicio | 768 px | Revisada. Cabecera, menú, contenido y pie se ven legibles; el menú cabe en una fila. No se aprecia desbordamiento horizontal. | `evidencias/revision-index-768px.png` |
| Inicio | 390 px | Revisada. El menú se apila y el contenido y pie se ven legibles. No se aprecia desbordamiento horizontal. | `evidencias/revision-index-390px.png` |
| Servidores | 1366 px | Revisada. Menú, tabla completa y pie son visibles y legibles; no se aprecia desbordamiento horizontal. | `evidencias/revision-servidores-1366px.png` |
| Servidores | 768 px | Revisada. Menú en dos filas; la tabla completa y el pie se ven en la captura. No se aprecia desbordamiento horizontal de la página. | `evidencias/revision-servidores-768px.png` |
| Servidores | 390 px | Revisada. La prueba adicional confirmó que la tabla se desplaza horizontalmente sin desplazar la página completa. En la captura algunas columnas quedan estrechas y el texto se parte en varias líneas; revisar si esto dificulta la lectura. El pie queda parcialmente fuera del área capturada. | `evidencias/revision-servidores-390px.png` |
| Ficha del servidor | 1366 px | Superada. Se comprobó que el contenido y el pie están visibles y no presentan cortes. | `evidencias/revision-servidor-detalle-1366px.png` |
| Ficha del servidor | 768 px | Superada. Se comprobó que el contenido y el pie están visibles y no presentan cortes. | `evidencias/revision-servidor-detalle-768px.png` |
| Ficha del servidor | 390 px | Superada. Se comprobó que el contenido y el pie están visibles y no presentan cortes. | `evidencias/revision-servidor-detalle-390px.png` |

**Pendiente:** valorar si el texto partido en varias líneas dentro de la tabla a 390 px dificulta la lectura, aunque el desplazamiento horizontal se ha superado. No se han añadido capturas nuevas para las comprobaciones adicionales.