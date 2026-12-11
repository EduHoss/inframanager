# Casos de prueba del formulario

## Alcance

Los casos siguientes se aplican al formulario definitivo de `web/formulario.html` y describen sus datos de prueba y resultados esperados. El alumno ha comunicado que las pruebas manuales del formulario se realizaron satisfactoriamente; no indicó la fecha ni aportó un desglose por caso o capturas.

Todos los valores de ejemplo son ficticios. No se deben introducir datos personales reales ni contraseñas reutilizadas.

| ID | Datos de prueba | Resultado esperado | Requisito que comprueba |
|---|---|---|---|
| CP-01 | Email `alumno@example.com`; teléfono `+34 666 777 888`; nacimiento anterior al límite calculado; contraseña ficticia `ClaveDemo8`. | La validación cliente acepta los campos y muestra el mensaje de demostración. No se envían ni guardan datos. | Formulario completo correcto; combinación de restricciones y comportamiento local. |
| CP-02 | Dejar vacío el email y completar los demás campos con valores válidos de ejemplo. | El navegador marca el email como obligatorio y no muestra el mensaje de éxito. | `required` en email. |
| CP-03 | Email `correo-sin-arroba`; completar los demás campos correctamente. | El navegador indica que el email tiene un formato no válido. | `type="email"`. |
| CP-04 | Teléfono `abc123`; completar los demás campos correctamente. | El navegador rechaza el teléfono porque no cumple el patrón indicado. | `type="tel"`, `required` y `pattern`. |
| CP-05 | Fecha de nacimiento igual a mañana respecto a la fecha real de ejecución; completar los demás campos correctamente. | El navegador rechaza la fecha por ser posterior al límite calculado. | `type="date"` y `max` dinámico; exclusión de fechas futuras. |
| CP-06 | Fecha de nacimiento igual al límite calculado más un día (la persona aún no habría cumplido 18); completar los demás campos correctamente. | El navegador rechaza la fecha porque supera el `max`. | Edad mínima de 18 años. |
| CP-07 | Contraseña ficticia `abc1237` (7 caracteres); completar los demás campos correctamente. | El navegador informa de que la contraseña no alcanza la longitud mínima. | `minlength="8"` y `required`. |
| CP-08 | Valores mínimos válidos: email `a@b.co`; teléfono `+34 666 777 888`; fecha exactamente igual al límite calculado; contraseña ficticia `12345678` (8 caracteres). | El navegador acepta los campos y se muestra el mensaje de validación local; no se envían ni guardan datos. | Límites válidos: formato de email, patrón completo, edad exactamente 18 y longitud mínima exacta. |
| CP-09 | Completar el formulario con valores ficticios y activar «Comprobar datos de ejemplo» para mostrar el resultado; después pulsar «Limpiar». Repetir el reinicio usando Tab y Enter o Espacio. | Todos los campos vuelven a estar vacíos, desaparece el mensaje de resultado y el formulario queda en su estado inicial. El reinicio funciona tanto con ratón como con teclado. | Botón `type="reset"`, limpieza del estado accesible y navegación por teclado. |
| CP-10 | Comprobar la función `calcularLimiteEdad()` con fechas de prueba controladas: `new Date(2026, 1, 28)` y `new Date(2026, 2, 1)`. | La primera debe producir el límite `2008-02-28`; la segunda, `2008-03-01`. Así, una fecha de nacimiento `2008-02-29` no se admite el 28 de febrero de 2026 y sí se admite el 1 de marzo de 2026. | Cumpleaños del 29 de febrero: aniversario el 1 de marzo en año no bisiesto; límites inmediatamente anterior y válido. |

## Notas para ejecutar las pruebas

- Calcula el límite de nacimiento que muestra la página en el momento de la prueba; no reutilices una fecha fija.
- En CP-05, usa el día siguiente a la fecha actual del equipo.
- En CP-06, usa el día siguiente al límite de edad calculado.
- En CP-10, las fechas indicadas son valores de prueba para la función, no fechas actuales; ejecútala desde la consola del navegador después de abrir la página.
- Los mensajes nativos pueden variar según el navegador y su idioma. Registra el navegador y el mensaje observado al ejecutar los casos.
- No pruebes la validación del servidor: no hay backend y el formulario no debe transmitir información.

| Estado de ejecución | Resultado |
|---|---|
| Pruebas manuales comunicadas por el alumno | Satisfactorias; no se dispone de fecha ni de resultados individualizados por caso. |
| Comprobaciones funcionales de esta integración en navegador local | CP-01 a CP-10 comprobados satisfactoriamente; no se generaron capturas. |
| Validación Nu Html Checker del borrador | El alumno comunicó que fue correcta, sin errores. |
| Validación Nu Html Checker de `web/formulario.html` | Correcta: 0 errores y 0 advertencias. |

Las comprobaciones de navegador realizadas para esta integración cubrieron los campos vacíos y mal formados, el patrón telefónico, fechas futuras y menores de edad, el límite de edad incluido, la longitud mínima de contraseña, el formulario completo, el reinicio con teclado y las fechas de prueba del 29 de febrero. Estas comprobaciones no son una validación de servidor: el proyecto no tiene backend.
