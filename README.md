# InfraManager

## Descripción

InfraManager es un proyecto educativo individual de ASIX para registrar y consultar información sobre recursos de infraestructura informática, como servidores, equipos, máquinas virtuales y servicios.

**Eslogan:** Toda tu infraestructura, organizada en un solo lugar.

## Objetivo

El objetivo es organizar la información de estos recursos y representarla utilizando diferentes formatos de datos y lenguajes de marcas.

Durante el curso, el proyecto se irá ampliando y se aplicarán los contenidos de la asignatura de Lenguaje de Marcas y Sistemas de Gestión de Información.

## Información inicial

El proyecto utiliza como referencia la información de un servidor:

- Identificador: SRV-001
- Nombre: servidor-web-01
- Dirección IP: 192.168.1.10
- Sistema operativo: Ubuntu Server
- Estado: activo

Esta misma información se utiliza para trabajar con diferentes formatos.

> **Datos de demostración:** InfraManager es un proyecto educativo ficticio. Los servidores, equipos, máquinas virtuales, servicios y direcciones IP que aparecen en sus páginas y documentos son datos de demostración; no representan una infraestructura real y no deben utilizarse como configuración de producción. La dirección `192.168.1.10` se mantiene como parte del ejemplo académico.

## Formatos

Los formatos trabajados son:

- TXT
- CSV
- HTML
- XML
- JSON
- Markdown

Se analiza qué información se mantiene al cambiar de formato y qué características aporta cada representación.

## Contenidos de la primera quincena

En esta parte del proyecto se trabajaron:

- Lenguajes de marcas y datos estructurados.
- Información y representación.
- Elementos, atributos y contenido.
- Jerarquía.
- Clasificación de formatos.
- Documentos XML bien formados.
- Espacios de nombres.
- Herramientas de edición, análisis y validación.

## Estructura del proyecto

```text
InfraManager/
├── index.html
├── README.md
├── .gitignore
├── datos/
│   ├── servidor-001.csv
│   ├── servidor-001.html
│   ├── servidor-001.json
│   ├── servidor-001.md
│   ├── servidor-001.txt
│   └── servidor-001.xml
├── docs/
│   ├── autoevaluacion.md
│   ├── caso_prueba_teclado.md
│   ├── casos_de_prueba.md
│   ├── decisiones_formulario.md
│   ├── decisiones-tecnicas.md
│   ├── galeria_decisiones.md
│   ├── glosario.md
│   ├── inventario-formatos.md
│   ├── licencias_recursos.md
│   ├── mapa-informacion.md
│   ├── memoria-proyecto.md
│   ├── pruebas.md
│   ├── pruebas_galeria.md
│   ├── tabla_decisiones.md
│   ├── tema-y-justificacion.md
│   └── uso-ia.md
├── evidencias/
│   ├── accesibilidad_sin_imagenes.png
│   ├── devtools_responsive_images.png
│   ├── evidencia-html-navegador.png
│   ├── evidencia-inicio.png
│   ├── evidencia-servidor-detalle.png
│   ├── evidencia-servidores.png
│   ├── evidencia-xml-0-pr.png
│   ├── evidencia-xml-valido.png
│   ├── formulario_errores.png
│   ├── revision-index-1366px.png
│   ├── revision-index-390px.png
│   ├── revision-index-768px.png
│   ├── revision-servidor-detalle-1366px.png
│   ├── revision-servidor-detalle-390px.png
│   ├── revision-servidor-detalle-768px.png
│   ├── revision-servidores-1366px.png
│   ├── revision-servidores-390px.png
│   ├── revision-servidores-768px.png
│   ├── schema_validacion.png
│   ├── validacion-html-inicio-final.png
│   ├── validacion-html-inicio.png
│   ├── validacion-html-servidor-detalle-final.png
│   ├── validacion-html-servidor-detalle.png
│   ├── validacion-html-servidores-final.png
│   ├── validacion-html-servidores.png
│   ├── w3c_validacion_formulario.png
│   ├── w3c_validacion_tabla.png
│   └── ia/
│       ├── ia-1-html-semantico.md
│       ├── ia-1-html-semantico.png
│       ├── ia-2-entrevista.md
│       ├── ia-2-entrevista.png
│       ├── ia-3-revision-menu.md
│       ├── ia-3-revision-menu.png
│       ├── ia-4-explicacion-html.md
│       ├── ia-4-explicacion-html.png
│       ├── ia-5-menu-accesible.md
│       ├── ia-5-menu-accesible.png
│       ├── ia-6-deteccion-errores.md
│       ├── ia-6-deteccion-errores.png
│       ├── ia-7-tabla-ficha-accesible.md
│       ├── ia-7-tabla-ficha-accesible.png
│       ├── ia-8-conceptos-tecnicos.md
│       ├── ia-8-conceptos-tecnicos.png
│       ├── ia-9-cuestionario.md
│       ├── ia-9-cuestionario.png
│       ├── ia-10-analisis-critico.md
│       ├── ia-10-analisis-critico.png
│       └── registro-ia.md
├── galeria/
│   └── galeria.html
├── tablas/
│   └── tabla.html
└── web/
    ├── index.html
    ├── servidores.html
    ├── servidor-web-01.html
    ├── formulario.html
    ├── css/
    │   └── estilos.css
    └── img/
        ├── servidor.svg
        └── galeria/
            ├── equipos/
            │   ├── equipo-informatico.svg
            │   ├── equipo-informatico-480.webp
            │   ├── equipo-informatico-768.webp
            │   └── equipo-informatico-1920.webp
            ├── maquinas-virtuales/
            │   ├── maquina-virtual.svg
            │   ├── maquina-virtual-480.webp
            │   ├── maquina-virtual-768.webp
            │   └── maquina-virtual-1920.webp
            └── servidores/
                ├── servidor-rack.svg
                ├── servidor-rack-480.webp
                ├── servidor-rack-768.webp
                └── servidor-rack-1920.webp
```

`index.html` es la portada en la raíz y enlaza a la web principal. Forman parte de la entrega pública `datos/` (representaciones de datos ficticios), `docs/` (documentación), `evidencias/` (capturas revisadas, incluidas las actividades de IA), `galeria/`, `tablas/` y `web/` (páginas, CSS e imágenes), además de `README.md` y `.gitignore`.

La carpeta `drafts/` se conserva en el ordenador para el trabajo académico, pero está excluida del repositorio y no forma parte de la publicación. También se excluyen `evidencias/formulario_valido.png` y `evidencias/formulario_limpiar.png`, porque las capturas originales muestran datos personales. Los archivos originales permanecen en la carpeta local `evidencias/`; no se han borrado ni modificado.

### Abrir el proyecto localmente

Abre el archivo `index.html` de la raíz en un navegador y selecciona el enlace a la web de InfraManager. Las rutas internas son relativas y están preparadas para conservarse dentro de un sitio publicado bajo una URL de proyecto.

### GitHub Pages

**URL pública:** pendiente de publicación y configuración. Se añadirá aquí cuando exista; no se ha asignado una URL todavía.

## Contenidos de la segunda quincena

En esta parte del proyecto se implementaron tres páginas:

- `web/index.html`: página de inicio.
- `web/servidores.html`: listado de servidores.
- `web/servidor-web-01.html`: ficha del servidor SRV-001.

Las tres páginas base utilizan HTML5 semántico y metadatos. Comparten un menú de navegación: Inicio y Servidores enlazan a las páginas existentes; Equipos, Máquinas virtuales, Servicios y Relaciones se identifican como «Próximamente». También comparten `web/css/estilos.css`, que adapta la presentación a distintos anchos de pantalla, y la ficha incluye una ilustración SVG local. Las prácticas posteriores añaden `web/formulario.html`, `galeria/galeria.html` y `tablas/tabla.html`.

El diseño responsive se revisó a 390 px, 768 px y 1366 px. Las tres páginas actuales se validaron con W3C Nu Html Checker después de incorporar CSS: cada una obtuvo cero errores y cero advertencias. Las pruebas manuales incluyeron navegación con teclado, visibilidad del foco, enlace «Saltar al contenido», claridad de enlaces, identificación de la página actual, encabezados de la tabla y texto alternativo cuando corresponde. A 390 px se comprobó también la lectura y navegación; la tabla puede desplazarse dentro de su contenedor. Las pruebas de anuncio mediante lector de pantalla no se han realizado.

## Evidencias

Las capturas del desarrollo, validación y revisión responsive se guardan en `evidencias/`. Las capturas y documentos de las actividades IA-1 a IA-10, junto con el registro general, están en `evidencias/ia/`.

## Estado del proyecto

### Realizado

- Documentación inicial y representaciones de datos en TXT, CSV, HTML, XML, JSON y Markdown.
- Tres páginas HTML principales implementadas: inicio, listado de servidores y ficha del servidor web-01.
- Menú común en las páginas principales y las prácticas públicas, con las secciones aún no creadas identificadas como «Próximamente».
- Metadatos HTML y estructura semántica.
- Hoja de estilos compartida `web/css/estilos.css` y diseño responsive, revisado a 390 px, 768 px y 1366 px.
- Ilustración SVG local del servidor.
- Validación final de las tres páginas mediante W3C Nu Html Checker: cero errores y cero advertencias en cada una.
- Pruebas manuales de teclado, foco, enlace «Saltar al contenido», enlaces, `aria-current`, tabla, texto alternativo y visualización a 390 px, según aplicabilidad.
- Diez actividades de IA (IA-1 a IA-10), con documentos individuales, capturas y registro general.
- Práctica 3.1: tabla accesible de datos complejos con encabezados agrupados y validación W3C correcta (0 errores y 0 advertencias); su captura está en `evidencias/w3c_validacion_tabla.png`.
- Práctica 4.1: formulario educativo de validación en `web/formulario.html`, integrado en la navegación. No guarda ni envía datos y el proyecto no tiene backend; las comprobaciones manuales se realizaron satisfactoriamente y la página definitiva se validó con W3C Nu Html Checker (0 errores y 0 advertencias).
- Memoria descriptiva de la Quincena 3, con los bloques A-H redactados.

### Pendiente o planificado

- Implementar las siete páginas restantes definidas en la memoria.
- Desarrollar los perfiles de usuario y documentar webs similares.
- Decidir si se implementan la búsqueda con JavaScript, la carga de JSON en la web y RSS; estas funcionalidades no están implementadas.
- Valorar si la legibilidad de la tabla a 390 px se ve afectada por el texto que se parte en varias líneas.
- Realizar, si es posible, comprobaciones con lector de pantalla. No se han probado los anuncios de `aria-current`, encabezados de tabla ni texto alternativo con esa herramienta.
