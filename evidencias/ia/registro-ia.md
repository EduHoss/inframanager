# Registro de actividades de inteligencia artificial

## IA-1: HTML semántico con Gemini

- **Fecha:** pendiente de indicar; no se ha proporcionado.
- **Herramienta:** Gemini.
- **Objetivo:** comprender qué significa HTML semántico y cómo se usan sus elementos en el proyecto InfraManager.
- **Resumen del prompt:** se pidió una explicación sencilla, de un máximo de diez líneas, sobre HTML semántico; las funciones de `header`, `nav`, `main` y `footer`; la diferencia respecto a usar `div` para todo; un ejemplo de InfraManager y tres preguntas de comprensión.
- **Conceptos aprendidos:**
  - `nav` agrupa enlaces de navegación, como las secciones del menú principal.
  - `main` identifica el contenido principal de la página.
  - `header` contiene la cabecera y puede incluir el título y contenido introductorio.
- **Corrección recibida:** las tres respuestas de comprensión fueron consideradas correctas. Se precisó que las opciones futuras del menú pueden mostrarse como texto sin enlace mientras no tengan página, que `div` es un contenedor genérico y que el título de la ficha puede ir en `header`, mientras que los datos del servidor van en `main`.
- **Evidencia:** `evidencias/ia/ia-1-html-semantico.png`

## IA-2: Entrevista de revisión del proyecto

- **Fecha:** pendiente de indicar; no se ha proporcionado.
- **Objetivo:** revisar la definición de InfraManager mediante una entrevista breve y detectar puntos fuertes, aspectos poco claros y mejoras.
- **Resumen del prompt:** se solicitó una entrevista de diez preguntas, una por una, sobre objetivo, usuarios, páginas, navegación, funcionalidades, accesibilidad y diseño, y datos JSON, XML y RSS.
- **Resumen del resultado:** se revisaron las diez páginas previstas, el menú de seis opciones, las funciones que siguen propuestas y el uso previsto de JSON y XML. Se aclaró que los datos de máquinas virtuales deben indicar su servidor anfitrión y que la frecuencia del RSS está pendiente.
- **Puntos fuertes:** objetivo y público claros; páginas y navegación definidas; distinción entre lo implementado y lo propuesto; criterios de accesibilidad y regla de búsqueda general definidos.
- **Mejoras:** indicar el servidor anfitrión para máquinas virtuales; definir la frecuencia de actualización del RSS; realizar pruebas manuales de accesibilidad.
- **Estado de funcionalidades:** búsqueda, JSON/XML desde la web, relaciones y RSS siguen siendo propuestas, no funciones implementadas.
- **Pruebas:** no se registran pruebas realizadas en esta actividad.
- **Evidencia:** `evidencias/ia/ia-2-entrevista.png`

## IA-3: Revisión del menú y mapa de navegación

- **Fecha:** pendiente de indicar; no se ha proporcionado.
- **Herramienta:** Gemini.
- **Objetivo:** revisar la claridad, organización, acceso a las fichas, adaptación a ordenador y móvil y accesibilidad del menú y mapa de navegación.
- **Resumen del resultado:** el menú de seis opciones se valoró como claro y bien ordenado; el recorrido desde el inicio al listado y a la ficha es breve. En el momento de esta actividad se indicó que el teclado, el foco visible y la navegación móvil requerían comprobación manual.
- **Sugerencias aceptadas:** distinguir las páginas futuras con «Próximamente» sin crear enlaces rotos; usar una ruta de navegación coherente en todas las fichas; probar el menú con teclado y en móvil.
- **Estado de las pruebas en esta actividad:** las pruebas de teclado y móvil estaban pendientes de realizar; no se registran resultados de entonces.
- **Nota posterior:** posteriormente se realizaron comprobaciones manuales de teclado y responsive, documentadas en `docs/pruebas.md`. No se realizaron comprobaciones con lectores de pantalla.
- **Evidencia:** `evidencias/ia/ia-3-revision-menu.png`

## IA-4: Explicación de `index.html`

- **Fecha:** pendiente de indicar; no se ha proporcionado.
- **Herramienta:** Gemini.
- **Objetivo:** comprender la estructura y los elementos principales de `web/index.html`.
- **Resumen del prompt:** se pidió una explicación línea por línea, con atención a la declaración HTML5, idioma, metadatos, etiquetas semánticas, enlaces, `aria-current` y el enlace para saltar al contenido; también se solicitó un glosario de cinco términos.
- **Conceptos revisados:** etiquetas, atributos, rutas relativas, metadatos y semántica; función de `header`, `nav`, `main`, `footer`, `aria-current` y del enlace de salto.
- **Resultado:** se explicó cómo se relacionan los enlaces relativos con la ubicación de `index.html` y cómo el fragmento `#contenido-principal` enlaza con el `id` del elemento `main`.
- **Evidencia:** `evidencias/ia/ia-4-explicacion-html.png`

## IA-5: Ejemplo de menú HTML accesible

- **Fecha:** pendiente de indicar; no se ha proporcionado.
- **Herramienta:** Gemini.
- **Objetivo:** aprender a estructurar un menú accesible para InfraManager con un enlace de salto y destinos existentes.
- **Resumen del prompt:** se pidió un ejemplo HTML comentado con «Saltar al contenido», un `nav` con `aria-label`, las seis opciones del menú, `aria-current="page"` en Inicio, enlaces reales a Inicio y Servidores y las demás opciones como texto «Próximamente»; también se solicitó explicar sus atributos de accesibilidad.
- **Resultado:** se generó un ejemplo didáctico y se explicó el enlace de salto, la región de navegación con nombre accesible, la lista de opciones, `aria-current` y el uso de texto en vez de enlaces para destinos aún inexistentes.
- **Estado:** ejemplo revisado para aprendizaje; no es una nueva implementación. No se registran validaciones.
- **Evidencia:** `evidencias/ia/ia-5-menu-accesible.png`

## IA-6: Detección de errores de HTML

- **Fecha:** pendiente de indicar; no se ha proporcionado.
- **Objetivo:** practicar la identificación y corrección de problemas de estructura, semántica y accesibilidad en un ejemplo HTML de InfraManager.
- **Resumen del prompt:** se solicitó un ejemplo HTML con cinco errores para identificar sin conocer previamente su ubicación.
- **Resultado:** se detectaron los cinco errores iniciales: falta de `lang="es"`, dos encabezados `h1`, jerarquía incorrecta por usar `h3` sin un `h2` previo, imagen sin `alt` y cabeceras de tabla sin `th`/`scope`. Se propusieron correcciones para cada uno.
- **Problema adicional:** el enlace «aquí» no describe su destino; conviene reemplazarlo por un texto específico.
- **Puntuación:** 5 de 5 errores iniciales detectados. El ejemplo tenía un sexto problema adicional.
- **Estado:** ejercicio de aprendizaje; no se modificaron páginas HTML ni se registran validaciones.
- **Evidencia:** `evidencias/ia/ia-6-deteccion-errores.png`

## IA-7: Tabla y ficha de servidor accesibles

- **Fecha:** pendiente de indicar; no se ha proporcionado.
- **Objetivo:** aprender a organizar una tabla de servidores y una ficha individual con estructuras HTML accesibles.
- **Resumen del prompt:** se pidió un ejemplo de tabla con `caption`, `thead`, `tbody` y encabezados `th` con `scope`, más una ficha con `h1`, datos organizados, ruta de navegación y enlace de vuelta; se solicitó explicar su interpretación por lectores de pantalla.
- **Contenido:** se generaron ejemplos didácticos de tabla y ficha. Los datos se identifican claramente como ficticios.
- **Conceptos revisados:** `caption` nombra la tabla; `thead` agrupa encabezados; `tbody` agrupa registros; `scope="col"` asocia una cabecera a una columna; `scope="row"` identifica el encabezado de fila; `dl` contiene pares descriptivos, `dt` nombra el dato y `dd` presenta su valor.
- **Accesibilidad:** los encabezados ayudan a asociar celdas con filas y columnas; la estructura de la ficha permite recorrer campos y valores; la ruta de navegación y `aria-current="page"` identifican la ubicación.
- **Estado:** ejemplos didácticos no incorporados a las páginas HTML. No se registran validaciones.
- **Evidencia:** `evidencias/ia/ia-7-tabla-ficha-accesible.png`

## IA-8: Conceptos técnicos de LMSGI

- **Fecha:** pendiente de indicar; no se ha proporcionado.
- **Objetivo:** comprender de forma sencilla los conceptos de ruta relativa, JSON y XML bien formado.
- **Resumen del prompt:** se pidió explicar cada concepto con una comparación cotidiana, un ejemplo breve relacionado con InfraManager y un error habitual de principiantes, en un máximo de cinco líneas por concepto.
- **Contenido:** se documentó que las rutas relativas se resuelven desde la ubicación del archivo actual; JSON representa datos con campos y valores; y XML bien formado mantiene etiquetas cerradas y anidadas correctamente.
- **Ejemplos y errores habituales:** se incluyeron una ruta desde `index.html` al listado de servidores, un objeto JSON de un servidor y un fragmento XML; se señalaron como errores las rutas calculadas desde otra carpeta, las comillas simples/comas sobrantes en JSON y las etiquetas XML sin cerrar o mal anidadas.
- **Evidencia:** `evidencias/ia/ia-8-conceptos-tecnicos.png`

## IA-9: Cuestionario de conocimientos HTML

- **Fecha:** pendiente de indicar; no se ha proporcionado.
- **Herramienta:** Gemini.
- **Objetivo:** comprobar conocimientos sobre HTML semántico, accesibilidad, navegación, tablas HTML y metadatos.
- **Resultado:** 10 preguntas respondidas correctamente de 10; nota 10/10.
- **Correcciones:** ninguna; todas las respuestas fueron correctas.
- **Aprendizaje:** se reforzaron conceptos como `alt`, `aria-current`, `scope`, rutas relativas y metadatos.
- **Evidencia:** `evidencias/ia/ia-9-cuestionario.png`

## IA-10: Análisis crítico de una respuesta de IA

- **Fecha:** pendiente de indicar; no se ha proporcionado.
- **Herramienta:** GitHub Copilot Chat.
- **Objetivo:** analizar críticamente una afirmación sobre el atributo `alt` y contrastar la respuesta con una fuente fiable.
- **Afirmación analizada:** que toda imagen debe tener una descripción en `alt`, incluso si es decorativa.
- **Aprendizaje:** las imágenes informativas necesitan texto alternativo útil; las decorativas utilizan `alt=""` para que las tecnologías de asistencia puedan omitirlas.
- **Fuente de verificación:** documentación de W3C WAI sobre imágenes decorativas: https://www.w3.org/WAI/tutorials/images/decorative/
- **Conclusión:** se aprendió a distinguir imágenes informativas de decorativas y a contrastar respuestas de IA con documentación fiable.
- **Evidencia:** `evidencias/ia/ia-10-analisis-critico.png`

## Práctica 3.1: Tabla de datos complejos

- **Herramienta:** GitHub Copilot Chat.
- **Uso:** ayudó a analizar la tabla de servidores existente, crear `tablas/tabla.html`, `drafts/tabla_v1.html`, `docs/tabla_decisiones.md` y `docs/caso_prueba_teclado.md`, y revisar la estructura semántica y las asociaciones entre encabezados y celdas.
- **Revisión:** revisé las propuestas generadas y comprobé la estructura y las rutas de los archivos.
- **Validación:** validé manualmente `tablas/tabla.html` con Nu Html Checker; el resultado fue correcto, con 0 errores y 0 advertencias. La validación la realicé yo, no Copilot.
- **Evidencia:** `evidencias/w3c_validacion_tabla.png`.
- **Pruebas pendientes:** el caso de navegación por teclado y las comprobaciones con lector de pantalla todavía no se han realizado.
