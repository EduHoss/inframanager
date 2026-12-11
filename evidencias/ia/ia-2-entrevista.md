# IA-2: Entrevista de revisión del proyecto

## Resumen de preguntas y respuestas

1. **¿Qué utilidad ofrece InfraManager?** Organiza en un único sitio la información de la infraestructura informática y facilita consultar sus recursos y relaciones.
2. **¿A quién va dirigida?** A estudiantes de informática y técnicos de sistemas que necesitan consultar y organizar información de infraestructuras.
3. **¿Cuáles son las diez páginas previstas?** Inicio; listado y ficha de servidores; listado y ficha de equipos; listado y ficha de máquinas virtuales; listado y ficha de servicios; y relaciones entre recursos.
4. **¿Qué incluye el menú y cómo se llega a las fichas?** Inicio, Servidores, Equipos, Máquinas virtuales, Servicios y Relaciones. Las fichas se alcanzan desde sus respectivos listados.
5. **¿Qué está implementado y qué está propuesto?** Se indicó como implementada la navegación entre páginas, la consulta del listado y ficha del servidor y el diseño adaptable. Búsqueda con JavaScript, consulta de datos JSON/XML, tabla de relaciones y RSS siguen siendo propuestas.
6. **¿Qué medidas de accesibilidad y diseño se han definido?** Menú accesible, enlaces claros, HTML semántico, texto alternativo, navegación por teclado, buen contraste y adaptación a móviles.
7. **¿Qué datos incluirían los ejemplos JSON y XML?** Datos de servidores y máquinas virtuales con identificador, nombre, dirección IP, sistema operativo y estado. Se aclaró que la IP corresponde a servidores; las máquinas virtuales deben indicar su servidor anfitrión.
8. **¿Qué comunicaría el RSS y con qué frecuencia?** Novedades y cambios del proyecto, como nuevos recursos o actualizaciones. La frecuencia queda pendiente de definir.
9. **¿Qué ocurre si la búsqueda no especifica un tipo?** Buscaría en todos los tipos de recursos que tengan registros.
10. **¿Qué papel tienen JSON y XML?** JSON serviría para almacenar y consultar datos desde JavaScript; XML representaría datos estructurados y permitiría consultas XPath.

## Puntos fuertes detectados

- El objetivo y el público de InfraManager están expresados con claridad.
- Las diez páginas y la navegación entre listados y fichas están definidas.
- Se distinguen las funciones implementadas de las propuestas.
- Se han definido criterios de accesibilidad y una regla para la búsqueda sin tipo seleccionado.

## Mejoras identificadas

- En los datos de las máquinas virtuales, indicar el servidor anfitrión y no una dirección IP.
- Definir la frecuencia de actualización del RSS.
- Realizar pruebas manuales de accesibilidad. No se registran resultados de pruebas en esta actividad.

## Estado de las funcionalidades

La búsqueda, el uso de JSON/XML desde la web, la tabla o vista de relaciones y el RSS siguen siendo propuestas; no se presentan como funcionalidades implementadas.

## Evidencia

- Captura referenciada: `evidencias/ia/ia-2-entrevista.png` (pendiente de comprobar que el archivo esté guardado).
