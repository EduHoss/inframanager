# Pruebas manuales de imágenes adaptables de la galería

## Objetivo

Comprobar en Chrome DevTools que `galeria/galeria.html` carga las imágenes apropiadas, conserva sus proporciones, no desborda la página y presenta textos alternativos y pies comprensibles.

Esta guía es un procedimiento de prueba. Los resultados se deben completar después de realizar las comprobaciones; no se presupone que estén superadas.

## Abrir la galería y DevTools

1. Abre `galeria/galeria.html` en Chrome.
2. Abre las herramientas para desarrolladores con **F12** o **Ctrl+Mayús+I**.
3. En DevTools, activa el modo dispositivo con **Ctrl+Mayús+M** o con el botón **Toggle device toolbar**.
4. En la barra superior del modo dispositivo, selecciona una dimensión predefinida o introduce manualmente el ancho deseado. Deja una altura suficiente para recorrer la galería.
5. Si cambias de ancho con la página ya abierta, recarga la página para repetir la observación desde el mismo estado.

## Comprobar anchos

Realiza las comprobaciones a **375 px**, **768 px** y **1200 px** de ancho. En cada medida:

1. Observa si las tres imágenes se muestran y si la cuadrícula se adapta al espacio.
2. En la pestaña **Console**, ejecuta:

   ```js
   document.querySelectorAll('img')
   ```

3. Para consultar la variante elegida por el navegador para cada imagen, ejecuta:

   ```js
   [...document.querySelectorAll('img')].map(img => ({
     alt: img.alt,
     currentSrc: img.currentSrc,
     naturalWidth: img.naturalWidth,
     naturalHeight: img.naturalHeight
   }))
   ```

4. Anota el nombre del archivo mostrado en `currentSrc` para cada recurso.

El navegador puede elegir una variante diferente según el espacio disponible, los valores de `sizes` y la densidad de píxeles de la pantalla (`devicePixelRatio`). Por eso, no es obligatorio que un mismo ancho produzca siempre exactamente la misma variante en todos los dispositivos o configuraciones.

## Revisar las solicitudes en Network

1. Abre la pestaña **Network** de DevTools.
2. Activa **Disable cache** mientras DevTools esté abierto.
3. Recarga la página y, si ayuda a localizar los recursos, filtra por **Img**.
4. Comprueba qué archivos WebP se solicitan y compáralos con los valores `currentSrc` de la consola.
5. Revisa que las solicitudes de imágenes y del CSS terminen correctamente y que no haya respuestas **404**. Si aparece un error, anota la ruta solicitada y el código de respuesta; no marques la prueba como superada.

## Comprobar proporciones y desbordamiento

En cada ancho:

- Confirma que las ilustraciones no se ven estiradas ni aplastadas y conservan la proporción 320:220.
- Comprueba que ninguna imagen ni contenido de la galería sobresale del ancho visible de la página.
- Revisa si aparece una barra de desplazamiento horizontal para toda la página; distingue ese caso de cualquier desplazamiento intencionado dentro de un componente.
- Comprueba que la cuadrícula y las tarjetas se redistribuyen sin cortes ni superposiciones.

## Comprobar textos alternativos y pies

Para cada ilustración:

- Inspecciona el elemento `img` y confirma que tiene un atributo `alt` descriptivo y pertinente.
- Comprueba que el texto alternativo identifica el recurso representado sin presentar la ilustración como una fotografía real.
- Lee el `figcaption` visible y confirma que el título y la descripción aportan contexto coherente con la imagen.
- Anota cualquier texto ausente, incorrecto o difícil de entender.

## Registro de resultados

Completa una fila por imagen y ancho después de probarlo. Registra el archivo que aparece en `currentSrc`, no solo la variante que esperabas que se seleccionara.

| Ancho (px) | Imagen | Archivo cargado (`currentSrc`) | Resultado | Observaciones |
|---:|---|---|---|---|
| 375 | Servidor en rack | | | |
| 375 | Equipo informático | | | |
| 375 | Máquina virtual | | | |
| 768 | Servidor en rack | | | |
| 768 | Equipo informático | | | |
| 768 | Máquina virtual | | | |
| 1200 | Servidor en rack | | | |
| 1200 | Equipo informático | | | |
| 1200 | Máquina virtual | | | |

| Comprobación adicional | Resultado | Observaciones |
|---|---|---|
| No hay respuestas 404 para imágenes ni CSS | | |
| Imágenes sin deformación y con proporción correcta | | |
| No hay desbordamiento horizontal de la página | | |
| Los textos `alt` son adecuados | | |
| Los títulos y descripciones de `figcaption` son correctos | | |
