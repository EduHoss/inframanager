# Registro de uso de IA

## Herramienta utilizada

Se ha utilizado ChatGPT como herramienta de apoyo durante la elaboración inicial del proyecto InfraManager.

## Uso realizado

La IA se ha utilizado principalmente para:

- Organizar la estructura inicial del proyecto.
- Ayudar a redactar la documentación.
- Proponer una estructura inicial para los datos.
- Explicar conceptos relacionados con los formatos y lenguajes de marcas.
- Guiar la creación de los archivos paso a paso.

## Comprobación de la información

Las propuestas realizadas con ayuda de IA se han contrastado con el manual de la asignatura.

También se han realizado comprobaciones prácticas mediante Visual Studio Code y Live Server.

Por ejemplo:

- El documento XML se ha comprobado en Visual Studio Code y no se han detectado problemas.
- El documento HTML se ha abierto mediante Live Server y se ha comprobado que la información se muestra correctamente en el navegador.

## Decisiones propias

Las decisiones sobre el tema del proyecto, los recursos iniciales y la organización de InfraManager se han adaptado a las necesidades del proyecto.

La IA se considera una herramienta de apoyo y no sustituye la comprensión ni la comprobación de los contenidos.

## Aprendizaje

El uso de IA ha servido como apoyo para comprender cómo organizar la información y cómo representarla en diferentes formatos.

Los archivos creados se han revisado y probado antes de considerarlos parte del proyecto.

## Uso de inteligencia artificial en la segunda quincena

Durante la segunda quincena se ha utilizado GitHub Copilot Chat integrado en Visual Studio Code como ayuda para desarrollar la parte web del proyecto InfraManager.

Se le proporcionó el contexto del proyecto y los requisitos de las tres páginas HTML: una página de inicio, una página con el listado de servidores y una ficha individual de un servidor. Con esta información, Copilot Chat ayudó a generar las páginas `index.html`, `servidores.html` y `servidor-web-01.html`.

También se pidió que ayudara a crear una ilustración SVG local para utilizarla en la ficha del servidor. La imagen se guardó dentro de `web/img/` y se revisó su inclusión en la página correspondiente.

Antes de dar por válidos los resultados, se revisaron las etiquetas semánticas utilizadas, los enlaces relativos entre las páginas y la ruta de la imagen. Se comprobó manualmente el funcionamiento de las páginas en el navegador, incluyendo la carga de la información y la navegación disponible.

El código generado con Copilot Chat se revisó y probó manualmente antes de incorporarlo al proyecto. La IA se utilizó como apoyo, mientras que la decisión final y la comprobación práctica correspondieron al alumno.

## Uso de inteligencia artificial en la práctica 4.1

GitHub Copilot Chat, integrado en Visual Studio Code, se utilizó como apoyo para preparar el borrador del formulario, justificar sus restricciones HTML, proponer casos de prueba y adaptar la página a la ubicación definitiva `web/formulario.html`. También ayudó a integrar el enlace «Formulario» en los menús existentes y a actualizar la documentación de la práctica.

El alumno revisó las propuestas y comunicó que realizó satisfactoriamente las comprobaciones manuales del formulario. También indicó que el borrador fue validado con W3C sin errores; la página definitiva se validó con W3C Nu Html Checker y obtuvo 0 errores y 0 advertencias. La IA no realizó esas comprobaciones ni se atribuye validación de servidor: el proyecto no dispone de backend y el formulario no guarda ni envía datos.