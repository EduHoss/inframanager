# Memoria descriptiva del proyecto: InfraManager

## Contexto académico

- Módulo: LMSGI (0373)
- Ciclo: ASIR semipresencial
- Curso: 2026-2027
- Entrega: Quincena 3, «Definición profesional del proyecto y aprendizaje con IA»
- Modalidad: proyecto individual y acumulativo

## Tabla resumen inicial

| Aspecto | Información definida | Información pendiente |
|---|---|---|
| Nombre | InfraManager | — |
| Eslogan | Toda tu infraestructura, organizada en un solo lugar. | Validación de su redacción definitiva si fuera necesaria |
| Descripción | Web educativa para organizar y consultar servidores, equipos, máquinas virtuales y servicios. | — |
| Público objetivo | Estudiantes de informática y técnicos de sistemas | Perfiles detallados de usuario, edad y conocimientos concretos |
| Responsable | Estudiante autor del proyecto educativo individual de ASIX | No se ha indicado un nombre personal para mostrar |
| Webs similares | No documentadas todavía | Identificar al menos dos webs, sus enlaces y las mejoras propuestas |
| Entidad central | Recurso de infraestructura, representado inicialmente por un servidor | Confirmación de la ficha y sus campos finales |
| Ejemplo existente | SRV-001 / servidor-web-01 / 192.168.1.10 / Ubuntu Server / activo; datos de demostración ficticios | — |
| Páginas definidas | Diez páginas descritas en el bloque C; tres páginas HTML implementadas y siete planificadas | Implementación de las siete páginas restantes |
| Diseño visual | Hoja CSS compartida y diseño responsive implementados; revisiones visuales documentadas a 390 px, 768 px y 1366 px | Revisar la legibilidad de la tabla a 390 px y completar las páginas planificadas |
| Tecnologías conocidas | HTML5, enlaces relativos, SVG local y CSS responsive | JavaScript, carga de JSON en la web, formularios y otras funcionalidades propuestas |
| Estado de CSS y JavaScript | CSS compartido implementado; JavaScript no implementado | Decidir y desarrollar las interacciones propuestas si se aprueban |
| Uso de IA | Actividades IA-1 a IA-10 documentadas, con evidencias en `evidencias/ia/`; uso previo de ChatGPT | No hay actividades IA-1 a IA-10 pendientes de registro |

# A. Identidad y propósito

## Nombre y eslogan

El nombre del sitio es **InfraManager**. Se ha elegido por su relación directa con la gestión de infraestructuras informáticas y con el objetivo del proyecto.

Eslogan: **Toda tu infraestructura, organizada en un solo lugar.**

## Descripción

InfraManager es una web educativa para organizar y consultar información sobre recursos de infraestructura informática, como servidores, equipos, máquinas virtuales y servicios. Permite identificar sus características, consultar su estado y comprender las relaciones entre ellos.

El proyecto se desarrolla con fines académicos y es ficticio. Los servidores, equipos, máquinas virtuales, servicios y direcciones IP que aparecen en sus páginas y documentos son datos de demostración: no representan una infraestructura real ni se han de utilizar como configuración de producción. El ejemplo `SRV-001 / servidor-web-01 / 192.168.1.10 / Ubuntu Server / activo` también es ficticio.

## Necesidad que resuelve

InfraManager responde a la necesidad de reunir información dispersa sobre recursos informáticos y consultarla de forma organizada. Ayuda a localizar características básicas, comprobar el estado de un recurso y conocer sus relaciones con otros elementos de la infraestructura.

**Pendiente:** confirmar si existen más necesidades o casos de uso concretos que deban añadirse a esta descripción.

## Objetivos

### Objetivo principal

Organizar y facilitar la consulta de información sobre recursos de infraestructura informática.

### Objetivos secundarios

- Facilitar la consulta de características y estados de los recursos.
- Mostrar las relaciones entre servidores, máquinas virtuales y servicios.

**Pendiente:** validar si el objetivo principal y los objetivos secundarios definen con suficiente precisión el alcance final de la web.

## Primera impresión y acción del visitante

En los primeros 30 segundos, el visitante debe entender que la web trata sobre organización de infraestructura informática y debe poder localizar el listado de servidores.

Las acciones conocidas que la web permite actualmente son consultar la página de inicio, acceder al listado de servidores y abrir la ficha de `servidor-web-01`.

**Pendiente:** definir si se espera una acción final distinta, como buscar, filtrar, descargar o registrar recursos.

## Referencias y webs similares

**Pendiente:** identificar al menos dos webs similares, citar sus enlaces y explicar qué mejora InfraManager en cada caso.

## Responsable del sitio

El responsable del proyecto educativo individual de ASIX es el estudiante autor. InfraManager es ficticio y no se presenta como una entidad real.

**Pendiente:** decidir si se mostrará el nombre personal del estudiante; no se ha indicado ningún nombre.

## Tono de comunicación

El tono será profesional, claro y técnico, pero accesible. Esto permite que estudiantes de informática y técnicos de sistemas encuentren información precisa sin utilizar explicaciones innecesariamente complejas.

# B. Público objetivo

## Perfil de usuario 1

**Perfil propuesto para describir más adelante:** estudiante de informática o estudiante de ASIR que necesita comprender cómo se organiza la información de una infraestructura.

**Pendiente de aprobar:** edad aproximada, conocimientos previos concretos, dispositivo principal y propósito exacto de la visita.

## Perfil de usuario 2

**Perfil propuesto para describir más adelante:** técnico de sistemas que necesita consultar características y estados de servidores, equipos, máquinas virtuales y servicios.

**Pendiente de aprobar:** experiencia, necesidades concretas, dispositivo principal y frecuencia de consulta.

## Preguntas habituales

A partir del objetivo del proyecto, los usuarios podrían querer saber:

1. ¿Qué recursos forman parte de la infraestructura?
2. ¿Qué datos identifica a un servidor o equipo?
3. ¿Qué servidor aloja una máquina virtual concreta?
4. ¿Qué servicios se ejecutan en un servidor?
5. ¿Qué significa el estado activo o inactivo de un recurso?

**Pendiente:** confirmar al menos cinco dudas definitivas según los perfiles de usuario aprobados.

## Necesidades de accesibilidad

La web debe tener una estructura comprensible y permitir utilizarla mediante teclado. Conviene tener en cuenta:

- Código HTML semántico y encabezados con jerarquía adecuada.
- Textos alternativos descriptivos en las imágenes.
- Navegación mediante teclado y enlace «Saltar al contenido».
- Contraste suficiente entre texto y fondo.
- Estado visible de enlaces y controles.
- Diseño adaptable a pantallas pequeñas.
- Contenido compatible con lectores de pantalla.
- Diseño que siga funcionando con conexiones lentas o sin recursos visuales.

**Pendiente:** realizar una lista priorizada de necesidades según las pruebas de accesibilidad.

## Idioma y atributo `lang`

La web estará principalmente en español. Las páginas existentes declaran `lang="es"` y utilizan codificación UTF-8.

**Pendiente:** confirmar si se incluirán traducciones o una versión en otro idioma.

## Uso desde móvil y ordenador

El sitio dispone de CSS responsive y se ha revisado visualmente en las tres páginas existentes a 390 px, 768 px y 1366 px. A 390 px se comprobó además la navegación del menú con teclado, la legibilidad del contenido y que la página no requiriese desplazamiento horizontal; la tabla de servidores se desplaza dentro de su contenedor.

**Pendiente:** valorar si el texto que se parte en varias líneas en la tabla a 390 px dificulta la lectura. Los perfiles de audiencia siguen siendo generales y sus dispositivos y tareas prioritarias no están suficientemente definidos.

# C. Contenidos y páginas

## Propuesta aprobada de páginas

El sitio se organizará en diez páginas. Las tres primeras existen actualmente en `web/`; las siete restantes están previstas y todavía no se han creado. Las fichas de equipo, máquina virtual y servicio serán plantillas pendientes de datos concretos: no se asignan registros ni valores técnicos.

| Orden | Archivo | Título visible | Objetivo | Tipo | Estado |
|---|---|---|---|---|---|
| 1 | `web/index.html` | InfraManager | Presentar el proyecto y facilitar el acceso a las secciones de recursos. | Inicio | Existe |
| 2 | `web/servidores.html` | Servidores | Consultar el listado de servidores y acceder a sus fichas. | Listado | Existe |
| 3 | `web/servidor-web-01.html` | Servidor web-01 | Consultar la información del servidor SRV-001. | Ficha de detalle | Existe |
| 4 | `web/equipos.html` | Equipos | Consultar el listado de equipos registrados. | Listado | Prevista |
| 5 | `web/equipo-detalle.html` | Ficha de equipo | Mostrar la estructura de detalle de un equipo; será una plantilla pendiente de datos concretos. | Ficha de detalle (plantilla) | Prevista |
| 6 | `web/maquinas-virtuales.html` | Máquinas virtuales | Consultar el listado de máquinas virtuales registradas. | Listado | Prevista |
| 7 | `web/maquina-virtual-detalle.html` | Ficha de máquina virtual | Mostrar la estructura de detalle de una máquina virtual; será una plantilla pendiente de datos concretos. | Ficha de detalle (plantilla) | Prevista |
| 8 | `web/servicios.html` | Servicios | Consultar el listado de servicios registrados. | Listado | Prevista |
| 9 | `web/servicio-detalle.html` | Ficha de servicio | Mostrar la estructura de detalle de un servicio; será una plantilla pendiente de datos concretos. | Ficha de detalle (plantilla) | Prevista |
| 10 | `web/relaciones.html` | Relaciones entre recursos | Explicar las relaciones definidas entre los tipos de recursos del proyecto. | Vista informativa | Prevista |

## Listados y fichas

Los listados previstos son `servidores.html`, `equipos.html`, `maquinas-virtuales.html` y `servicios.html`. El listado de servidores ya existe; los otros tres están previstos.

Las fichas son `servidor-web-01.html`, `equipo-detalle.html`, `maquina-virtual-detalle.html` y `servicio-detalle.html`. La ficha del servidor existe y las otras tres serán plantillas pendientes de datos concretos. Cada página de listado enlazará a su ficha correspondiente, aunque todavía no existan datos reales. Las fichas que sean plantillas mostrarán claramente que están pendientes de incorporar datos; no se presuponen nuevos registros.

`index.html` es la página de inicio y `relaciones.html` es una vista informativa, no un listado ni una ficha.

## Información principal por tipo de recurso

### Servidores

Los campos previstos y ya documentados son identificador, nombre, dirección IP, sistema operativo y estado. El ejemplo existente es:

- Código: SRV-001
- Nombre: servidor-web-01
- Dirección IP: 192.168.1.10
- Sistema operativo: Ubuntu Server
- Estado: activo

### Equipos

Los campos previstos son identificador, nombre, ubicación y estado. El sistema operativo es un campo opcional. No se han definido registros ni valores concretos.

### Máquinas virtuales

Los campos previstos son identificador, nombre, servidor anfitrión, sistema operativo y estado. No se han definido registros ni valores concretos.

### Servicios

Los campos previstos son identificador, nombre, tipo de servicio, servidor asociado y estado. El puerto es opcional. No se han definido registros ni valores concretos.

## Relaciones entre recursos

La página `relaciones.html` explicará las relaciones definidas en el mapa de información:

- Un servidor puede alojar una o varias máquinas virtuales.
- Un servidor puede ejecutar uno o varios servicios.
- Un equipo estará asociado a una ubicación.

Estas relaciones describen el modelo previsto; no implican que ya existan registros adicionales.

## Contenido de las páginas existentes

### `web/index.html`

Presenta brevemente InfraManager y ofrece acceso al listado de servidores. Incluye navegación y pie de página; no contiene una imagen propia.

### `web/servidores.html`

Muestra una tabla con los datos del servidor existente SRV-001 y enlaza su nombre con la ficha. No contiene imágenes.

### `web/servidor-web-01.html`

Muestra el identificador, nombre, dirección IP, sistema operativo y estado del servidor. Incluye enlaces de navegación y la imagen local `web/img/servidor.svg` con texto alternativo descriptivo.

## Contenido repetido

Las páginas existentes comparten una cabecera con título, navegación principal y contenido organizado dentro de `main`. También ofrecen un pie de página o enlaces de vuelta. Se mantendrá este patrón en las páginas previstas para que la navegación sea coherente.

## Contenido propio y externo

Los textos actuales describen el proyecto educativo y los datos del servidor de referencia. No se han definido fuentes externas para el contenido de las páginas previstas.

**Pendiente:** si se incorporan textos o recursos externos, identificar su procedencia y comprobar las licencias correspondientes.

## Imágenes

La imagen existente es `web/img/servidor.svg`, utilizada en la ficha del servidor. No se han aprobado otras imágenes para las páginas previstas.

**Pendiente:** documentar la procedencia y licencia de cualquier imagen adicional antes de incorporarla.

## Contenido estático y dinámico

En las páginas HTML existentes, los datos se encuentran escritos directamente en los documentos. El proyecto también contiene ejemplos de un servidor en TXT, CSV, HTML, XML, JSON y Markdown dentro de `datos/`.

**Pendiente:** decidir si los datos JSON se utilizarán en páginas web o permanecerán como ejemplos de representación de datos.

## Información visible de forma recurrente

Las páginas actuales muestran el título, el nombre InfraManager y enlaces principales. No se ha definido todavía si todas las páginas incluirán autoría, fecha de actualización, aviso legal o contacto.

**Pendiente:** decidir qué información adicional, si la hubiera, se repetirá en todas las páginas.

## Jerarquía de encabezados existente

### `web/index.html`

- `h1`: InfraManager
- `h2`: Bienvenido a InfraManager

### `web/servidores.html`

- `h1`: Servidores
- `h2`: Servidores registrados

### `web/servidor-web-01.html`

- `h1`: Servidor web-01
- `h2`: Datos del servidor
- `h2`: Imagen del servidor

La jerarquía de encabezados de las siete páginas previstas se definirá al crearlas, manteniendo una estructura clara y coherente con sus contenidos.

# D. Navegación

## Menú principal

El menú principal tendrá seis opciones, en este orden:

| Orden | Etiqueta | Destino |
|---|---|---|
| 1 | Inicio | `index.html` |
| 2 | Servidores | `servidores.html` |
| 3 | Equipos | `equipos.html` |
| 4 | Máquinas virtuales | `maquinas-virtuales.html` |
| 5 | Servicios | `servicios.html` |
| 6 | Relaciones | `relaciones.html` |

El orden empieza por la presentación del sitio y continúa con los cuatro tipos de recursos que InfraManager organiza. «Relaciones» aparece al final porque ofrece una visión conjunta de cómo se conectan esos recursos.

## Enlaces y submenús

El menú común está implementado en las tres páginas existentes. En ellas, «Inicio» y «Servidores» enlazan a páginas disponibles mediante rutas relativas; «Equipos», «Máquinas virtuales», «Servicios» y «Relaciones» aparecen indicadas como próximas, sin enlaces a páginas todavía inexistentes. Las siete páginas restantes del mapa del sitio siguen planificadas. No habrá submenús: cada listado conducirá a las fichas que correspondan cuando esas páginas se implementen.

Las fichas de detalle no aparecerán en el menú principal. Cada listado tendrá un enlace a su ficha correspondiente, incluidas las fichas de equipo, máquina virtual y servicio, aunque todavía no existan registros reales. Estas tres fichas serán plantillas navegables y mostrarán un aviso de que su contenido está pendiente de completar, sin datos inventados.

## Identificación de la página activa

En las páginas existentes, el enlace correspondiente del menú se identifica visualmente y mediante `aria-current="page"` cuando procede. En la ficha del servidor, una ruta de navegación identifica la ubicación y marca la ficha como página actual. La identificación se ha comprobado manualmente; su anuncio mediante lector de pantalla sigue pendiente.

## Enlace al inicio

El nombre o logotipo textual **InfraManager** funcionará como enlace a `index.html` en todas las páginas para permitir volver al inicio desde cualquier sección. No se requiere crear una imagen de logotipo.

## Pie de página

El pie de página incluirá:

- El nombre InfraManager.
- Una nota que indique que se trata de un proyecto educativo ficticio y no de un servicio de una empresa real.
- Un enlace al inicio y, si resulta útil, enlaces a las secciones principales.

No se incluirán contacto, aviso legal ni RSS mientras no se defina su contenido.

## Navegación adaptable a móvil

El menú común está implementado en las tres páginas existentes. La hoja CSS compartida apila sus opciones en pantallas estrechas y permite distribuirlas en filas con más espacio. Las revisiones responsive de las tres páginas están documentadas a 390 px, 768 px y 1366 px. Las siete páginas restantes siguen planificadas, no implementadas.

## Navegación mediante teclado

Las tres páginas existentes incluyen el enlace «Saltar al contenido» dirigido al elemento `main`. Se ha comprobado manualmente en las tres páginas el recorrido con Tab y Mayús+Tab, la visibilidad del foco y el funcionamiento del enlace de salto. También se confirmó que el foco permite recorrer los enlaces y llegar al contenido principal. Estas comprobaciones no incluyen el anuncio de los estados mediante lector de pantalla, que sigue pendiente.

Las siete páginas restantes aún no existen, por lo que su navegación y accesibilidad deberán comprobarse cuando se implementen.

## Mapa del sitio

```text
Inicio (index.html)
├── Servidores (servidores.html)
│   └── Servidor web-01 (servidor-web-01.html)
├── Equipos (equipos.html)
│   └── Ficha de equipo (equipo-detalle.html, plantilla pendiente de completar)
├── Máquinas virtuales (maquinas-virtuales.html)
│   └── Ficha de máquina virtual (maquina-virtual-detalle.html, plantilla pendiente de completar)
├── Servicios (servicios.html)
│   └── Ficha de servicio (servicio-detalle.html, plantilla pendiente de completar)
└── Relaciones (relaciones.html)
```

## Número de clics

En el mapa previsto, desde Inicio se llegaría a cada listado o a la página Relaciones con un clic, y desde cada listado a su ficha con un clic adicional. Esta descripción se refiere al sitio completo planificado; actualmente solo están implementados Inicio, Servidores y la ficha del servidor:

- Inicio → Servidores → Servidor web-01.
- Inicio → Equipos → Ficha de equipo (planificado).
- Inicio → Máquinas virtuales → Ficha de máquina virtual (planificado).
- Inicio → Servicios → Ficha de servicio (planificado).

Los enlaces a las fichas de equipo, máquina virtual y servicio estarán disponibles aunque las fichas solo contengan el aviso de plantilla pendiente de completar.

## Prueba de comprensión del menú

Se propone pedir a una persona del público objetivo, sin explicarle previamente la navegación, que:

1. Encuentre dónde consultar los servidores.
2. Abra la ficha del servidor disponible.
3. Localice dónde se explican las relaciones entre recursos.

Se observará si comprende las etiquetas y se anotará si completa cada tarea, cuántos clics necesita y dónde duda. **La prueba está pendiente de realizarse**; no se han registrado resultados.

# E. Funcionalidades

Este bloque distingue entre **funcionalidades implementadas**, que ya existen en la web actual, y **funcionalidades propuestas**, que todavía deben desarrollarse. Los ejemplos de recursos nuevos de esta sección son ficticios y no representan registros reales.

## Clasificación MoSCoW

| Prioridad | Funcionalidad | Acción del usuario | Página | Datos utilizados | Tecnología | Estado |
|---|---|---|---|---|---|---|
| Imprescindible | Presentación del proyecto | Consultar qué es InfraManager y acceder al área de recursos | `index.html` | Nombre y descripción del proyecto | HTML; CSS cuando se defina el diseño | Implementada |
| Imprescindible | Consulta del listado de servidores | Consultar el servidor de referencia y abrir su ficha | `servidores.html` | Datos conocidos de SRV-001 | HTML; CSS cuando se defina el diseño | Implementada |
| Imprescindible | Consulta de la ficha del servidor | Consultar los datos disponibles del servidor | `servidor-web-01.html` | Identificador, nombre, IP, sistema operativo y estado de SRV-001 | HTML; SVG local para la ilustración | Implementada |
| Imprescindible | Navegación entre páginas existentes | Usar enlaces para desplazarse entre inicio, listado y ficha | Páginas actuales de `web/` | Rutas relativas y nombres de página | HTML | Implementada |
| Imprescindible | Consulta de otros tipos de recursos | Abrir los listados y las fichas plantilla de equipos, máquinas virtuales y servicios | `equipos.html`, `equipo-detalle.html`, `maquinas-virtuales.html`, `maquina-virtual-detalle.html`, `servicios.html`, `servicio-detalle.html` | Campos previstos en el bloque C; las fichas plantilla mostrarán un aviso sin inventar registros | HTML; CSS para presentación | Propuesta |
| Imprescindible | Consulta de relaciones | Leer las relaciones generales entre tipos de recursos | `relaciones.html` | Relaciones descritas en `docs/mapa-informacion.md` | HTML; CSS para presentación | Propuesta |
| Importante | Búsqueda por identificador | Buscar un identificador; si no se elige tipo, buscar en todos los tipos con registros disponibles | Listados de recursos | Identificadores de los registros disponibles | HTML para el formulario, JavaScript para filtrar, CSS para presentación | Propuesta |
| Importante | Tabla de relaciones | Consultar las relaciones entre tipos de recursos en formato tabular | `relaciones.html` | Servidor–máquina virtual, servidor–servicio y equipo–ubicación, como relaciones de modelo | HTML; CSS para presentación | Propuesta |
| Importante | Ejemplos estructurados | Leer ejemplos didácticos de recursos en JSON y XML | Ubicación por decidir; posible sección de documentación | Ejemplos ficticios marcados claramente como tales | HTML, JSON y XML | Propuesta |
| Deseable | Feed RSS de novedades | Consultar las novedades del proyecto en un lector RSS | Recurso RSS enlazado desde la web, si se aprueba | Avances relevantes del proyecto, identificados como ficticios en esta propuesta | XML (RSS); HTML para enlazar el feed | Propuesta |
| Fuera de alcance | Administración de infraestructura real | No se ofrecerán acciones para controlar ni modificar sistemas reales | Ninguna | No se conectará a infraestructuras reales | Requeriría tecnologías y permisos ajenos a este proyecto | Excluida |
| Fuera de alcance | Cuentas, base de datos y edición persistente | No se crearán cuentas ni se guardarán altas, modificaciones o eliminaciones | Ninguna en esta fase | No se almacenarán registros persistentes | Requeriría backend y base de datos | Excluida |
| Fuera de alcance | Monitorización en tiempo real | No se mostrarán métricas, alertas ni estados en directo | Ninguna | No se consultarán datos en vivo | Requeriría servicios externos y backend | Excluida |

## Formulario de búsqueda propuesto

**Estado:** propuesta; todavía no está implementado. Su objetivo es localizar recursos por identificador dentro de los datos disponibles en la web. No enviaría datos a un servidor ni consultaría infraestructura real.

| Campo | Etiqueta visible | Tipo | Requisito |
|---|---|---|---|
| Identificador | Identificador del recurso | Texto (`search` o `text`) | Obligatorio; se eliminarán espacios al principio y al final |
| Tipo de recurso | Tipo de recurso | Lista desplegable | Opcional; servidores, equipos, máquinas virtuales o servicios |

### Validaciones

- Si el identificador está vacío o solo contiene espacios, no se ejecuta la búsqueda y se muestra un error.
- Si se selecciona un tipo, se busca solo entre los registros disponibles de ese tipo.
- Si no se selecciona un tipo, se busca entre todos los tipos que tengan registros disponibles.
- Las fichas plantilla sin datos concretos no se cuentan como registros disponibles.
- Si no hay coincidencias, se informa claramente; no se genera ni se supone ningún registro.

### Mensajes propuestos

- Resultado: «Se ha encontrado el recurso. Puedes abrir su ficha desde el resultado».
- Validación: «Introduce un identificador para realizar la búsqueda».
- Sin coincidencias: «No se encontró ese identificador entre los registros disponibles».

Los mensajes son propuestas de texto y no están implementados.

## Interacción JavaScript propuesta

**Estado:** propuesta; no se ha añadido JavaScript a las páginas.

Se propone filtrar las filas de un listado por identificador:

1. El usuario escribe un identificador y, si lo desea, selecciona un tipo de recurso.
2. Al enviar el formulario, JavaScript evita la recarga de la página.
3. El script quita espacios sobrantes y compara el identificador con los registros ya cargados en la página.
4. Si el tipo está seleccionado, limita la búsqueda a ese tipo. Si no, busca en todos los tipos que tengan registros disponibles.
5. Muestra las coincidencias o un mensaje indicando que no se encontró el recurso.
6. El mensaje se muestra en una región accesible, por ejemplo, con `aria-live`.

La interacción solo filtraría información estática cargada en la página; no crearía, modificaría ni guardaría recursos.

## Ejemplo JSON con dos registros ficticios

Los dos registros siguientes son **ejemplos didácticos ficticios**, no datos reales del inventario. Se usan valores reservados para documentación en las direcciones IP.

```json
{
  "servidores": [
    {
      "identificador": "SRV-DEMO-01",
      "nombre": "servidor-demo",
      "direccionIP": "192.0.2.10",
      "sistemaOperativo": "Sistema de ejemplo",
      "estado": "activo"
    }
  ],
  "maquinasVirtuales": [
    {
      "identificador": "VM-DEMO-01",
      "nombre": "maquina-virtual-demo",
      "servidorAnfitrion": "SRV-DEMO-01",
      "sistemaOperativo": "Sistema de ejemplo",
      "estado": "activo"
    }
  ]
}
```

## Tabla HTML propuesta para relaciones

**Estado:** propuesta; la tabla de relaciones no se ha implementado. Representa relaciones generales del modelo, no instancias concretas.

```html
<table>
  <caption>Relaciones entre tipos de recursos</caption>
  <thead>
    <tr>
      <th scope="col">Recurso de referencia</th>
      <th scope="col">Relación</th>
      <th scope="col">Recurso o dato relacionado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Servidor</td>
      <td>Puede alojar</td>
      <td>Máquina virtual</td>
    </tr>
    <tr>
      <td>Servidor</td>
      <td>Puede ejecutar</td>
      <td>Servicio</td>
    </tr>
    <tr>
      <td>Equipo</td>
      <td>Está asociado a</td>
      <td>Ubicación</td>
    </tr>
  </tbody>
</table>
```

El título identifica el contenido de la tabla. «Recurso de referencia» indica desde qué recurso se describe la relación; «Relación» nombra el vínculo; y «Recurso o dato relacionado» identifica el otro extremo del vínculo.

## Ejemplo XML y consultas XPath

El documento XML siguiente es un **ejemplo didáctico ficticio**, coherente con los dos registros JSON anteriores. No es un inventario real.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<infraManager>
  <servidores>
    <servidor>
      <identificador>SRV-DEMO-01</identificador>
      <nombre>servidor-demo</nombre>
      <direccionIP>192.0.2.10</direccionIP>
      <sistemaOperativo>Sistema de ejemplo</sistemaOperativo>
      <estado>activo</estado>
    </servidor>
  </servidores>
  <maquinasVirtuales>
    <maquinaVirtual>
      <identificador>VM-DEMO-01</identificador>
      <nombre>maquina-virtual-demo</nombre>
      <servidorAnfitrion>SRV-DEMO-01</servidorAnfitrion>
      <sistemaOperativo>Sistema de ejemplo</sistemaOperativo>
      <estado>activo</estado>
    </maquinaVirtual>
  </maquinasVirtuales>
</infraManager>
```

Consultas XPath sobre ese ejemplo:

1. Obtener el nombre de la máquina virtual alojada por `SRV-DEMO-01`:

   ```xpath
   /infraManager/maquinasVirtuales/maquinaVirtual[servidorAnfitrion='SRV-DEMO-01']/nombre/text()
   ```

2. Obtener el estado del servidor con identificador `SRV-DEMO-01`:

   ```xpath
   /infraManager/servidores/servidor[identificador='SRV-DEMO-01']/estado/text()
   ```

## Propuesta de RSS

**Estado:** propuesta; no hay un feed RSS implementado. Si se aprueba, contendrá novedades del proyecto educativo y se actualizará cuando haya avances relevantes, sin una periodicidad obligatoria.

Tres entradas iniciales de ejemplo, todas **ficticias**:

1. «Inicio del proyecto InfraManager»: presentación del objetivo educativo.
2. «Organización de las páginas de recursos»: avance ficticio de la estructura de listados y fichas.
3. «Relaciones entre tipos de recursos»: avance ficticio de la documentación de relaciones.

Las fechas y enlaces definitivos se completarían únicamente al crear el feed; estos títulos no afirman que los avances se hayan publicado.

## Funcionalidades excluidas

Para mantener un alcance adecuado a un proyecto educativo principiante, quedan fuera:

- Conexión a servidores o equipos reales, ejecución de comandos o cambios de configuración.
- Disponibilidad, alertas o métricas en tiempo real.
- Cuentas, inicio de sesión o gestión de permisos.
- Guardado de altas, modificaciones o eliminaciones en una base de datos.
- Presentar los ejemplos ficticios como inventario real.
- RSS automático o conectado a servicios externos.

## Historias de usuario y criterios de aceptación

Las siguientes historias describen funcionalidades propuestas para la versión definida en este bloque. Los criterios son comprobables; todavía no implican que las funcionalidades futuras estén implementadas.

### Historia 1: consultar el listado de servidores

**Como** estudiante de informática, **quiero** consultar el listado de servidores **para** localizar los recursos registrados.

- **CA-1.1:** al abrir `servidores.html`, se muestra una tabla con título y encabezados comprensibles.
- **CA-1.2:** el listado presenta los datos documentados de SRV-001.
- **CA-1.3:** la tabla se puede leer aunque JavaScript esté desactivado.

### Historia 2: abrir una ficha de servidor

**Como** técnico de sistemas, **quiero** abrir la ficha de un servidor desde el listado **para** consultar sus datos básicos.

- **CA-2.1:** el enlace de SRV-001 en el listado abre `servidor-web-01.html`.
- **CA-2.2:** la ficha muestra identificador, nombre, dirección IP, sistema operativo y estado según los datos existentes.
- **CA-2.3:** desde la ficha se puede volver al listado de servidores.

### Historia 3: navegar a una sección

**Como** visitante, **quiero** usar el menú principal **para** llegar a la sección del tipo de recurso que busco.

- **CA-3.1:** el menú muestra las seis opciones aprobadas en el orden establecido en el bloque D.
- **CA-3.2:** cada enlace conduce a la página correspondiente cuando esta exista.
- **CA-3.3:** cada ficha plantilla se puede abrir desde su listado y muestra un aviso de que está pendiente de completar.

# F. Diseño visual

## Estado actual

Las tres páginas existentes enlazan la hoja compartida `web/css/estilos.css`. Esta define la paleta y tipografía del proyecto, la disposición responsive del menú, la presentación de tablas y los estados visibles de foco. La adaptación visual se revisó en las tres páginas a 390 px, 768 px y 1366 px; las capturas y observaciones están documentadas en `docs/pruebas.md`. Las siete páginas restantes no están implementadas.

## Paleta de colores

| Color | Código HEX | Uso previsto |
|---|---|---|
| Fondo principal | `#F8FAFC` | Fondo de las páginas |
| Texto principal | `#0F172A` | Texto normal y texto sobre el color de acento |
| Color principal | `#155E75` | Títulos, enlaces y fondo de botones principales |
| Acento | `#D97706` | Acento visual, indicador de foco y fondo de estados activos, con texto oscuro |
| Bordes importantes | `#475569` | Bordes de controles y elementos que deban distinguirse claramente |

El color `#CBD5E1` podrá utilizarse únicamente en separaciones decorativas suaves. No se utilizará para texto ni para límites de controles que deban distinguirse.

## Tipografías

Para el texto general se propone la familia sans-serif del sistema:

```text
system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif
```

Para fragmentos de código o identificadores técnicos se propone una familia monoespaciada del sistema:

```text
ui-monospace, SFMono-Regular, Consolas, monospace
```

Tamaños recomendados:

- Título principal: `2rem` (32 px), reducido a `1.75rem` en móvil.
- Subtítulo principal: `1.5rem` (24 px).
- Subtítulo de sección: `1.25rem` (20 px).
- Texto normal: `1rem` (16 px), con interlineado aproximado de 1,5.
- Texto auxiliar: `0.875rem` (14 px); no se utilizará para información esencial.

## Contraste

Los siguientes valores se calcularon con la fórmula de luminancia relativa WCAG. Para texto normal se toma como referencia un mínimo de **4,5:1**.

| Texto o elemento frontal | Fondo | Relación calculada | Resultado para texto normal |
|---|---|---:|---|
| `#0F172A` | `#F8FAFC` | 17,06:1 | Cumple |
| `#155E75` | `#F8FAFC` | 6,95:1 | Cumple |
| `#FFFFFF` | `#155E75` | 7,27:1 | Cumple |
| `#0F172A` | `#D97706` | 5,60:1 | Cumple |
| `#D97706` | `#F8FAFC` | 3,04:1 | No cumple; no usar como texto sobre fondo claro |
| `#475569` | `#F8FAFC` | 7,24:1 | Contraste calculado para bordes importantes |
| `#0F172A` | `#F8FAFC` | 17,06:1 | Cumple para el texto de un botón deshabilitado propuesto |
| `#CBD5E1` | `#F8FAFC` | 1,42:1 | No cumple; solo separaciones decorativas suaves |

`#475569` se reserva para bordes importantes y no como texto normal sobre el fondo principal. Los contrastes deberán recalcularse si se cambian las combinaciones de color.

## Referencias visuales

Estas interfaces servirán únicamente como inspiración para patrones de organización y claridad; no se copiará su identidad visual ni su diseño:

- [GOV.UK Design System](https://design-system.service.gov.uk/): consistencia de encabezados, enlaces y componentes.
- [GitHub Docs](https://docs.github.com/en): organización de categorías y navegación de documentación.
- [Cloudflare Developer Docs](https://developers.cloudflare.com/): jerarquía y agrupación de contenido técnico.

## Wireframes

### Página de inicio — escritorio

```text
┌──────────────────────────────────────────────────────────┐
│ InfraManager (enlace al inicio)                          │
│ Menú: Inicio | Servidores | Equipos | Máquinas virtuales │
│       Servicios | Relaciones                            │
├──────────────────────────────────────────────────────────┤
│ Título: InfraManager                                     │
│ Presentación breve y propósito educativo                │
│ Enlaces destacados a las secciones de recursos           │
├──────────────────────────────────────────────────────────┤
│ Pie: nombre, nota de proyecto educativo, enlaces        │
└──────────────────────────────────────────────────────────┘
```

### Página de inicio — móvil

```text
┌────────────────────────┐
│ InfraManager           │
│ Menú en enlaces        │
│ apilados verticalmente│
├────────────────────────┤
│ Título                 │
│ Presentación breve     │
│ Enlaces a secciones    │
├────────────────────────┤
│ Pie y enlaces          │
└────────────────────────┘
```

### Página de listado — escritorio

```text
┌──────────────────────────────────────────────────────────┐
│ Cabecera con InfraManager y menú                         │
├──────────────────────────────────────────────────────────┤
│ Migas de pan, si se aprueban                             │
│ Título del listado                                       │
│ Tabla o listado con encabezados y datos                  │
│ Enlace desde cada elemento a su ficha                    │
│ Aviso de contenido pendiente en fichas plantilla         │
├──────────────────────────────────────────────────────────┤
│ Pie de página                                             │
└──────────────────────────────────────────────────────────┘
```

### Página de listado — móvil

```text
┌────────────────────────┐
│ Cabecera y menú apilado│
├────────────────────────┤
│ Migas de pan (si se usan)│
│ Título                 │
│ Tabla o listado        │
│ Enlace a cada ficha    │
│ Aviso si es plantilla  │
├────────────────────────┤
│ Pie                    │
└────────────────────────┘
```

La tabla de servidores permite desplazamiento horizontal dentro de su contenedor. Se comprobó a 390 px que la tabla se desplaza sin provocar desplazamiento horizontal de toda la página. Sigue pendiente valorar si el texto que se parte en varias líneas dificulta la lectura.

### Ficha de recurso

```text
┌──────────────────────────────────────────────────────────┐
│ Cabecera, nombre InfraManager y menú                     │
├──────────────────────────────────────────────────────────┤
│ Migas de pan: Inicio > Listado > Ficha (si se usan)      │
│ Título de la ficha                                       │
│ Datos del recurso en lista descriptiva                  │
│ Imagen relacionada, si procede                          │
│ Aviso visible si la ficha es plantilla pendiente        │
│ Enlace para volver al listado                            │
├──────────────────────────────────────────────────────────┤
│ Pie de página                                             │
└──────────────────────────────────────────────────────────┘
```

## Estados de enlaces y botones

La hoja CSS compartida define estados visuales propios para los enlaces y los botones. En las páginas actuales se han comprobado manualmente la visibilidad del foco, el uso del enlace «Saltar al contenido» y el recorrido con teclado. No se declaran pruebas de controles de formulario, que no forman parte de las páginas actuales.

### Enlaces

- **Normal:** texto `#155E75` y subrayado visible.
- **Hover:** texto `#0F172A`, manteniendo el subrayado.
- **Focus:** anillo claramente visible de `3px` en `#D97706`, separado del enlace.
- **Active (mientras se pulsa):** fondo `#D97706` y texto `#0F172A`.
- **Página actual:** identificación visual y atributo `aria-current="page"`.

No se dependerá únicamente del color para indicar el estado.

### Botones

- **Normal:** fondo `#155E75` y texto `#FFFFFF`.
- **Hover:** fondo `#D97706` y texto `#0F172A`.
- **Focus:** anillo de foco claramente visible y separado del botón.
- **Deshabilitado:** fondo `#F8FAFC`, texto `#0F172A` (17,06:1) y borde `#475569` (7,24:1), además del atributo HTML `disabled`. Se señalará el estado sin reducir la opacidad hasta perder contraste y no se usará para ocultar información necesaria.

## Coherencia visual

Las tres páginas actuales comparten `web/css/estilos.css`, que centraliza los colores y la tipografía mediante variables CSS:

```css
:root {
  --color-fondo: #F8FAFC;
  --color-texto: #0F172A;
  --color-principal: #155E75;
  --color-acento: #D97706;
  --color-borde: #475569;
  --fuente-principal: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --fuente-tecnica: ui-monospace, SFMono-Regular, Consolas, monospace;
}
```

La cabecera, el menú, el contenido y el pie de página comparten patrones visuales en las tres páginas. Se mantienen una jerarquía clara de títulos, espaciado uniforme y presentación consistente de tablas, fichas, enlaces e imagen. La coherencia en las siete páginas restantes se aplicará cuando se creen.

- Una presentación clara y profesional.
- Navegación coherente entre páginas.
- Jerarquía visible mediante títulos.
- Uso consistente de espacios y nombres.

# G. Aspectos técnicos y planificación

## Estructura actual y prevista

La estructura distingue los archivos existentes de las páginas y recursos que siguen planificados. Las funcionalidades propuestas no deben considerarse implementadas.

```text
InfraManager/
├── README.md
├── datos/                         # Ejemplos del servidor en varios formatos
├── docs/                          # Memoria y documentación del proyecto
├── evidencias/                     # Capturas de validación y revisión responsive
│   └── ia/                          # Existe: registro, actividades IA-1 a IA-10 y capturas
└── web/
    ├── index.html                    # Existe
    ├── servidores.html               # Existe
    ├── servidor-web-01.html          # Existe
    ├── equipos.html                  # Prevista
    ├── equipo-detalle.html            # Prevista: plantilla
    ├── maquinas-virtuales.html        # Prevista
    ├── maquina-virtual-detalle.html  # Prevista: plantilla
    ├── servicios.html                 # Prevista
    ├── servicio-detalle.html          # Prevista: plantilla
    ├── relaciones.html                # Prevista
    ├── css/
    │   └── estilos.css                # Existe; compartida por las tres páginas
    ├── js/                            # Prevista: scripts de interacciones aprobadas
    ├── img/
    │   └── servidor.svg               # Existe
    └── data/                          # Prevista: datos para uso de la web, si se aprueba
```

`datos/` se conserva como carpeta de ejemplos de formatos del proyecto; `web/data/` se reservaría para datos utilizados por la propia web si se decide separarlos. No se duplicarán datos sin una finalidad definida. Las siete páginas adicionales y las carpetas `web/js/` y `web/data/` siguen planificadas, no implementadas.

## Convenciones de nombres

Se propone mantener convenciones sencillas:

- Carpetas y archivos en minúsculas, sin espacios y con guiones para separar palabras: `maquinas-virtuales.html`.
- Páginas HTML con nombres descriptivos y extensión `.html`; conservar los nombres ya aprobados en el bloque C.
- Hojas de estilo con nombres descriptivos y extensión `.css`; scripts con nombres descriptivos y extensión `.js`.
- Imágenes con nombre corto que describa su contenido, en minúsculas y con la extensión correspondiente, como `servidor.svg`.
- Archivos de datos con nombres que indiquen el recurso o propósito y su formato, por ejemplo `servidor-001.json`.
- Documentación en Markdown (`.md`) con nombres claros y minúsculas.
- Evidencias con nombres que identifiquen la página o prueba; las evidencias de IA se guardarían bajo `evidencias/ia/`.
- Variables CSS con nombres en minúsculas y guiones, comenzando por `--`, por ejemplo `--color-fondo` y `--fuente-principal`.

**Pendiente:** aplicar estas convenciones de forma consistente al crear archivos futuros y concretar si se requieren nombres específicos adicionales.

## Planificación por quincenas

La planificación diferencia el trabajo documentado del trabajo aún pendiente. No se asignan fechas futuras porque el calendario de entregas no está disponible en la información revisada.

| Quincena/fase | Trabajo | Estado |
|---|---|---|
| Quincenas anteriores: formatos y organización | Estructura inicial, documentación del tema, datos de referencia y ejemplos en TXT, CSV, HTML, XML, JSON y Markdown. | Realizado y documentado en el proyecto. |
| Quincena anterior: primera web | Creación de la página de inicio, listado y ficha del servidor; navegación básica, SVG local y comprobaciones manuales documentadas. | Realizado; existen tres páginas HTML. |
| Quincena 3: memoria descriptiva | Redacción de identidad, público, contenidos, navegación, funcionalidades, diseño, aspectos técnicos, planificación y reflexión. | Bloques A–H redactados. |
| Quincena 3: actividades de IA | Registro de prompts, aprendizaje, verificaciones, cambios propios y evidencias de las actividades. | IA-1 a IA-10 documentadas en `evidencias/ia/`, con sus capturas referenciadas. |
| Quincena 3: implementación y validación técnica | Tres páginas HTML, hoja CSS común, navegación y comprobaciones técnicas y manuales documentadas. | Tres páginas y CSS implementados. W3C Nu Html Checker: 0 errores y 0 advertencias en las tres páginas actuales. Revisiones responsive documentadas a 390 px, 768 px y 1366 px; teclado y otras comprobaciones manuales de accesibilidad registradas. Las pruebas con lector de pantalla siguen pendientes. |
| Quincenas posteriores | Incorporar las páginas y mejoras aprobadas, validar el resultado, completar documentación y preparar la entrega final. | Pendiente; contenidos, calendario y entregables por confirmar según el enunciado futuro y la validación del profesor. |

**Pendiente de confirmar:** fechas exactas, duración de las fases restantes y entregables de quincenas posteriores. No se presupone que todas las funcionalidades deseables deban implementarse.

## Riesgos y medidas preventivas

| Riesgo | Medida preventiva |
|---|---|
| El alcance crece con páginas o funcionalidades no aprobadas. | Mantener como referencia las decisiones de los bloques C–F y consultar antes de añadir funciones. |
| La documentación describe algo que no existe todavía. | Marcar claramente cada elemento como implementado, previsto o pendiente y actualizar la documentación junto con los cambios reales. |
| Las rutas relativas quedan rotas al organizar archivos. | Revisar los enlaces y las rutas de imágenes después de cada movimiento y probarlos en el navegador. |
| Se introducen errores al crear HTML, CSS o JavaScript. | Trabajar en cambios pequeños y validar cada página o interacción antes de continuar. |
| La web no se entiende o no se puede utilizar en móvil o con teclado. | Revisar en anchuras móvil y escritorio, probar el recorrido con teclado y atender los criterios de accesibilidad del bloque F. |
| Un color o combinación reduce la legibilidad. | Utilizar las combinaciones con contraste calculado del bloque F y volver a medir cualquier combinación nueva. |
| Se incorporan textos o imágenes sin permiso o atribución suficiente. | Comprobar licencia y condiciones de uso antes de incorporarlos y anotar la fuente y atribución necesarias. |
| Se pierden archivos o cambios de trabajo. | Mantener copias en una ubicación independiente y control de versiones; comprobar que las copias se pueden recuperar. |
| La IA propone contenido incorrecto o no comprendido. | Revisar, contrastar y probar sus propuestas; documentar prompts, aprendizaje, verificación y cambios propios. |

La probabilidad e impacto de cada riesgo no se han cuantificado; se podrán priorizar cuando se concrete la planificación.

## Copias de seguridad y control de versiones

Se propone utilizar Git para guardar el historial de cambios del proyecto. Los cambios se agruparían en commits pequeños con mensajes claros que indiquen qué se añadió o corrigió. Antes de una entrega se revisaría el estado de los archivos y se conservaría una copia del proyecto en una ubicación distinta de la carpeta de trabajo.

Las copias de seguridad no sustituirían al historial Git: permitirían recuperar el proyecto si se pierde o queda inaccesible el equipo o la carpeta principal. No se guardarían contraseñas, tokens ni otros datos sensibles en el repositorio.

**Pendiente de confirmar:** si se utilizará un repositorio remoto, dónde se guardarán las copias, con qué frecuencia se harán y cómo se comprobará su restauración. No se afirma que Git o un sistema de copias ya estén configurados.

## Comprobaciones de calidad

### Comprobaciones ya documentadas

- W3C Nu Html Checker en `web/index.html`, `web/servidores.html` y `web/servidor-web-01.html`, después de incorporar CSS: 0 errores y 0 advertencias en cada archivo. Las capturas finales están referenciadas en `docs/pruebas.md`.
- Revisión visual responsive de las tres páginas a 390 px, 768 px y 1366 px, documentada con capturas en `docs/pruebas.md`.
- Comprobaciones manuales de teclado en las tres páginas: Tab y Mayús+Tab, indicador de foco y enlace «Saltar al contenido». También se registraron la claridad de los enlaces, `aria-current`, los encabezados de la tabla y el texto alternativo donde son aplicables.
- Visualización de la imagen SVG local y navegación entre la página de inicio, el listado y la ficha del servidor.

Estas comprobaciones corresponden únicamente a las tres páginas existentes. No demuestran que las páginas futuras estén probadas ni que se hayan realizado pruebas con lector de pantalla.

### Comprobaciones pendientes para las páginas y cambios futuros

- **Siete páginas planificadas:** validar su HTML y sus enlaces y revisar su visualización responsive y navegación con teclado cuando se implementen.
- **Lector de pantalla:** comprobar el anuncio de `aria-current`, de los encabezados de tabla y del texto alternativo; estas pruebas aún no se han realizado.
- **Tabla a 390 px:** valorar si el texto que se parte en varias líneas dificulta la lectura, aunque el desplazamiento horizontal dentro del contenedor se haya comprobado.
- **Contraste:** recalcular las combinaciones si se modifican los colores; mantener como referencia al menos 4,5:1 para texto normal.
- **Formularios e interacciones:** si se implementan, probar campos obligatorios, valores vacíos, resultados y mensajes de error, además de asegurar que la información principal no depende exclusivamente de JavaScript.

Las comprobaciones de esta lista no se consideran realizadas mientras las páginas o funcionalidades estén pendientes.

## Aspectos legales y éticos

InfraManager es un proyecto educativo ficticio y no representa a una empresa ni se conecta a infraestructuras reales. Para mantener un uso responsable:

- Comprobar la licencia de cada imagen y recurso externo antes de utilizarlo; respetar las condiciones de atribución y conservar una nota de procedencia.
- Identificar las fuentes de información externa y distinguirlas de los textos propios.
- No presentar los ejemplos ficticios de JSON, XML o RSS como registros reales.
- Si se incorpora un formulario, explicar su finalidad y no recopilar datos personales innecesarios. La propuesta actual de búsqueda es local y no necesita enviar datos a un servidor.
- Utilizar herramientas de IA como apoyo, revisar y verificar sus resultados, no presentar contenido no comprobado como propio y registrar prompts, aprendizaje, verificaciones y modificaciones personales según la actividad.
- No introducir datos personales, credenciales u otra información sensible en prompts o archivos públicos.

**Pendiente:** revisar licencias concretas de los recursos incorporados y confirmar con el profesor si se exige algún aviso legal específico para la entrega.

## Relación con los criterios de evaluación de la Quincena 3

La actividad de Quincena 3 presenta los siguientes criterios y ponderaciones orientativas:

| Criterio de evaluación | Peso indicado en la actividad | Apartados y evidencias relacionados |
|---|---:|---|
| Memoria descriptiva | 35 % | Bloques A–H de esta memoria, incluida la identidad, el público, contenidos, navegación, funcionalidades, diseño, planificación y reflexión. |
| Menú y funcionalidades | 20 % | Bloques C, D y E: mapa de páginas, menú, funcionalidades priorizadas e historias con criterios comprobables. |
| Uso de la IA | 20 % | Registro de IA y evidencias: prompts, qué se aprendió, cómo se verificó y qué modificó el estudiante. |
| Implementación técnica | 20 % | HTML estructurado, tabla, ficha, metadatos y comprobaciones de accesibilidad que correspondan a la entrega. |
| Organización | 5 % | README actualizado, estructura de carpetas y carpeta de evidencias. |

La relación indica dónde documentar el trabajo; no afirma que todas las actividades o evidencias estén completadas. Se debe confirmar con el enunciado y el profesor cualquier detalle adicional de evaluación.

# H. Reflexión

## Dudas o aspectos poco claros

Las decisiones principales de las páginas, el menú y la propuesta visual están documentadas en los bloques C, D y F. Los siguientes aspectos siguen abiertos o requieren más detalle:

- Los perfiles de usuario están descritos de forma general; faltan características concretas como nivel de conocimientos, dispositivo habitual y tareas prioritarias.
- El bloque E propone una búsqueda en los datos estáticos disponibles, pero todavía no se ha decidido dónde residirán esos datos en la web ni cómo se cargarán para buscar en todos los tipos.
- La estructura y los campos de los recursos están definidos, pero solo existe un registro concreto de servidor. Los demás tipos no tienen registros reales definidos y sus fichas serán plantillas con avisos.
- El uso de RSS es deseable y opcional; no se ha decidido si se implementará en esta fase.
- El CSS permite desplazar horizontalmente la tabla de servidores dentro de su contenedor; queda pendiente valorar si el texto que se parte en varias líneas a 390 px dificulta su lectura.
- Las comprobaciones que requieren lector de pantalla siguen pendientes.
- El calendario futuro, el repositorio remoto y la ubicación y frecuencia de las copias de seguridad aún deben confirmarse.

Una de las partes que más me ha costado ha sido comprender cómo organizar los datos en formato JSON y cómo utilizarlos posteriormente para realizar búsquedas en la web. Tengo claro el objetivo de la funcionalidad, pero necesito profundizar en cómo JavaScript puede leer esos datos y mostrarlos correctamente.

Necesito aclarar y practicar:

- Cómo cargar un archivo JSON desde JavaScript.
- Cómo acceder a los datos y recorrer sus registros.
- Cómo filtrar los recursos según el identificador o el tipo.
- Cómo mostrar los resultados en la página HTML.

Estos conocimientos están pendientes de aprendizaje y práctica; la búsqueda todavía no está implementada.

## Decisiones para validar con el profesor

Conviene consultar con el profesor:

- Si el alcance de las funcionalidades imprescindibles e importantes del bloque E es adecuado para esta entrega, especialmente la búsqueda con JavaScript.
- Si es correcto mantener los recursos como datos estáticos para esta fase y dejar la búsqueda limitada a los registros disponibles, sin backend ni base de datos.
- Si las fichas navegables de equipo, máquina virtual y servicio, identificadas como plantillas pendientes de datos, cumplen el objetivo de la memoria.
- Si la propuesta de RSS, actualizada solo cuando haya avances relevantes, debe quedarse como deseable o excluirse de la implementación de esta fase.
- Qué comprobaciones de accesibilidad y validación deben acompañar la implementación técnica de la entrega.
- Si las ponderaciones y evidencias relacionadas en el bloque G se corresponden con la rúbrica aplicable.

Estas consultas no cambian las decisiones ya documentadas; sirven para confirmar que el alcance y las evidencias se ajustan a las indicaciones docentes.

## Escalabilidad

Si InfraManager tuviera cien veces más recursos, mantener cada dato repetido manualmente en muchas páginas HTML aumentaría el riesgo de inconsistencias y haría más difícil actualizar la información. Conviene conservar una estructura uniforme para los campos y separar los datos de la presentación si el proyecto creciera; el bloque G contempla `web/data/` como una posibilidad pendiente de aprobación. La búsqueda también tendría que pasar de revisar listas pequeñas a utilizar una estructura de datos e indexación adecuadas. No se propone implementar ahora una base de datos ni un backend, ya que están fuera del alcance actual.

Si aumentara cien veces el número de usuarios, una web estática de solo consulta podría seguir siendo sencilla de distribuir, siempre que los archivos y recursos fueran ligeros y se probaran los tiempos de carga. Si se necesitaran cambios compartidos, cuentas, permisos o información en tiempo real, haría falta estudiar servicios de servidor y almacenamiento persistente, revisar la seguridad y ampliar las pruebas. Esas capacidades no forman parte de la versión definida actualmente.

En ambos casos, sería importante conservar nombres y campos consistentes, evitar duplicar información, probar la búsqueda y los enlaces con más datos, y mantener la documentación y las evidencias actualizadas.

## Funcionamiento de la página de inicio

1. Ya implementado: `index.html` carga como documento HTML5 y muestra el nombre InfraManager y una breve presentación del proyecto.
2. Ya implementado: su enlace permite abrir `servidores.html`, donde se presenta el listado existente de SRV-001.
3. Ya implementado: desde el listado se puede abrir `servidor-web-01.html` para consultar la ficha y su ilustración SVG.
4. Ya implementado: las tres páginas existentes comparten el menú y la hoja CSS. En el menú, Inicio y Servidores enlazan a páginas existentes; Equipos, Máquinas virtuales, Servicios y Relaciones se muestran como próximas, sin enlazar a páginas aún planificadas.
5. Pendiente: crear las siete páginas restantes y desarrollar o validar otras interacciones solo si se aprueban. La búsqueda JavaScript, la carga de JSON en la web y RSS no están implementados.

## Presentación de InfraManager en 60 segundos

InfraManager es un proyecto educativo de ASIX para organizar y consultar información sobre recursos de infraestructura informática, como servidores, equipos, máquinas virtuales y servicios. La necesidad que aborda es poder encontrar de forma clara las características, el estado y las relaciones de esos recursos. Está pensado para estudiantes de informática y técnicos de sistemas. La web ya cuenta con una página de inicio, un listado y la ficha de un servidor de ejemplo; además, se han definido otras páginas para completar el sitio, incluidas fichas plantilla sin datos inventados. El objetivo es facilitar la consulta de la información y explicar cómo se relacionan los recursos, manteniendo el proyecto sencillo y sin conectarse a infraestructuras reales.

## Registro de aprendizaje con IA

### Herramientas conocidas

- ChatGPT: utilizado antes de la segunda quincena para apoyo inicial, organización y documentación.
- GitHub Copilot Chat en Visual Studio Code: utilizado para ayudar con las tres páginas HTML y la ilustración SVG.

### Actividades documentadas

Las actividades IA-1 a IA-10 están documentadas en `evidencias/ia/`, con sus documentos individuales, el registro general y las capturas referenciadas. Incluyen actividades con Gemini y GitHub Copilot Chat. No se asignan fechas que no estén documentadas.

## Decisiones pendientes antes de cerrar la memoria

1. Completar los perfiles de usuario y las dudas habituales con información revisada por el estudiante.
2. Identificar webs similares y documentar qué elementos se toman únicamente como referencia.
3. Confirmar con el profesor el alcance de funcionalidades, datos estáticos, fichas plantilla y RSS.
4. Decidir la ubicación y el mecanismo de carga de los datos si se implementa búsqueda entre tipos.
5. Valorar si el texto que se parte en varias líneas dentro de la tabla a 390 px dificulta la lectura y realizar las comprobaciones con lector de pantalla.
6. Confirmar fechas futuras, copias de seguridad y el uso de un repositorio remoto.
7. Practicar la lectura y búsqueda de datos JSON desde JavaScript y completar la reflexión con nuevos aprendizajes cuando se realicen.
