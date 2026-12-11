# IA-10. Análisis crítico de una respuesta de IA

## Objetivo
Analizar críticamente una respuesta generada por una IA y contrastarla con una fuente fiable.

## Herramienta utilizada
GitHub Copilot Chat.

## Afirmación analizada
«El atributo `alt` de una imagen debe contener siempre una descripción, incluso cuando la imagen es decorativa».

## Respuesta de Copilot
La afirmación es parcialmente correcta:

- Las imágenes informativas necesitan un texto alternativo que explique su contenido o función.
- Las imágenes decorativas deben utilizar `alt=""` para que los lectores de pantalla puedan ignorarlas.

Ejemplo proporcionado por Copilot:

```html
<img src="adorno.svg" alt="">
```

Es importante mantener el atributo `alt`, aunque su contenido esté vacío.

## Contraste con una fuente fiable
He contrastado la respuesta con la documentación de W3C WAI:
[https://www.w3.org/WAI/tutorials/images/decorative/](https://www.w3.org/WAI/tutorials/images/decorative/)

La documentación confirma que las imágenes decorativas deben utilizar un texto alternativo vacío para que las tecnologías de asistencia puedan omitirlas.

## Conclusión personal
He aprendido que no todas las imágenes necesitan una descripción. Las imágenes informativas deben tener un texto alternativo útil, mientras que las decorativas deben utilizar `alt=""`. También he comprobado que es importante contrastar las respuestas de la IA con fuentes fiables.

## Evidencia
Referencia a la captura `ia-10-analisis-critico.png`.
