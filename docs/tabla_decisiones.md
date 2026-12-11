# Decisiones semánticas de la tabla de datos complejos

## Alcance y datos

La tabla de `tablas/tabla.html` es un ejemplo didáctico para la práctica 3.1. Sus dos servidores y todos sus valores son ficticios; las direcciones IP utilizadas pertenecen a rangos reservados para documentación. No deben interpretarse como registros de InfraManager.

## Estructura de encabezados

- **`caption`:** da un nombre a la tabla para que su propósito pueda identificarse antes de recorrer sus celdas. También se añade un texto junto a la tabla que aclara que todos los datos son ficticios.
- **`thead`:** agrupa las dos filas de encabezados, primero los grupos y después las columnas.
- **`tbody`:** agrupa los registros de ejemplo. Cada fila representa un servidor ficticio.
- **`colgroup`:** define tres grupos de columnas, con dos, dos y una columna. Esto hace corresponder la estructura de columnas con los grupos «Identificación», «Características» y «Estado».
- **`colspan`:** hace que «Identificación» abarque identificador y nombre, y que «Características» abarque dirección IP y sistema operativo. «Estado» ocupa una columna.
- **`scope="colgroup"`:** en los encabezados superiores, indica que el encabezado corresponde a un grupo de columnas.
- **`scope="col"`:** en la segunda fila del encabezado, indica la columna concreta: identificador, nombre, dirección IP, sistema operativo o estado.
- **`th scope="row"`:** el identificador de cada servidor actúa como encabezado de su fila. Así permite reconocer a qué servidor pertenecen las demás celdas.

## Asociación entre las celdas

Cada encabezado tiene un `id` único. En las celdas de datos, el atributo `headers` enumera los identificadores de los encabezados que aportan contexto:

- La celda del nombre relaciona el grupo «Identificación», la columna «Nombre» y el encabezado de fila del servidor.
- La celda de la IP relaciona el grupo «Características», la columna «Dirección IP» y el encabezado de fila del servidor.
- La celda del sistema operativo relaciona el grupo «Características», la columna «Sistema operativo» y el encabezado de fila.
- La celda de estado relaciona el grupo «Estado», la columna «Estado» y el encabezado de fila.

La celda que contiene el identificador es a la vez el encabezado de fila mediante `scope="row"`; su `headers` la relaciona también con el grupo y la columna «Identificador». De este modo, al interpretar una celda como la IP `192.0.2.10`, las asociaciones permiten conocer el grupo, la columna y el servidor correspondiente.

## Reutilización de estilos

La página enlaza `../web/css/estilos.css` mediante una ruta relativa desde `tablas/`. Reutiliza los estilos existentes para tablas, celdas y encabezados, además del desplazamiento horizontal y el espaciado reducido en pantallas estrechas. La versión de trabajo inicial está en `drafts/tabla_v1.html`; `tablas/tabla.html` incorpora identificadores y asociaciones explícitas mediante `headers`.

## Validación W3C

La página `tablas/tabla.html` se validó con Nu Html Checker. El resultado fue correcto: 0 errores y 0 advertencias.

Evidencia: `evidencias/w3c_validacion_tabla.png`.
