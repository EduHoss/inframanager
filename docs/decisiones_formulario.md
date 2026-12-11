# Decisiones del formulario de validación

## Alcance de la práctica

`drafts/formulario_v1.html` es una demostración educativa de validación en el navegador. InfraManager no tiene backend ni sistema de cuentas. El formulario no guarda ni envía los datos: el botón comprueba las restricciones locales y muestra un resultado, sin leerlos ni guardarlos fuera de los controles.

La página avisa de forma visible que no se deben introducir datos personales reales ni contraseñas utilizadas en otros servicios. Si JavaScript no está disponible, los campos permanecen deshabilitados para evitar una presentación accidental de datos.

## Decisiones para cada campo

| Campo | Decisión y justificación |
|---|---|
| Email | `type="email"` permite al navegador comprobar que el valor tiene una estructura de correo reconocible. `required` impide dejarlo vacío. No acredita que la dirección exista ni que pertenezca a quien la introduce. |
| Teléfono | `type="tel"` indica que se espera un teléfono y facilita la entrada desde teclados móviles; por sí solo no valida un formato nacional. `required` exige el valor y `pattern="^\+34 [0-9]{3} [0-9]{3} [0-9]{3}$"` exige el formato `+34 666 777 888`. El `title` y la instrucción visible explican el patrón. |
| Fecha de nacimiento | `type="date"` ofrece una entrada de fecha nativa y `required` la hace obligatoria. JavaScript calcula el límite de edad cada vez que se abre la página mediante `calcularLimiteEdad()`, a partir de la fecha local actual; no se fija una fecha de calendario. El resultado se asigna a `max`, por lo que excluye fechas posteriores al límite y todas las fechas futuras. |
| Contraseña | `type="password"` oculta visualmente la entrada. `required` exige un valor y `minlength="8"` fija la longitud mínima. Es solo un valor ficticio para una demostración: no se crea una cuenta, no se guarda ni se transmite. |

### Cumpleaños del 29 de febrero

Para mantener un criterio claro, si una persona nació el 29 de febrero y el año en que cumple 18 no es bisiesto, se considera que su aniversario es el **1 de marzo**. Por tanto, el límite de fecha no la acepta el 28 de febrero y sí la acepta desde el 1 de marzo. `calcularLimiteEdad()` construye el límite con el año correspondiente; el ajuste de calendario de JavaScript convierte el 29 de febrero inexistente en el 1 de marzo. En un año bisiesto se conserva el 29 de febrero.

## Estructura y accesibilidad

- Cada control tiene un `label` asociado mediante `for` e `id`.
- Las instrucciones se relacionan con el control correspondiente mediante `aria-describedby`.
- `fieldset` y `legend` agrupan los campos y explican que son obligatorios.
- Se conserva el enlace «Saltar al contenido», la navegación principal y la estructura `header`, `nav`, `main`, `section` y `footer` del proyecto.
- El CSS compartido se enlaza con la ruta relativa `../web/css/estilos.css`, válida desde `drafts/`.
- `reportValidity()` solicita al navegador que presente los mensajes de restricción cuando algún valor no es válido. El texto exacto depende del navegador y su idioma; las instrucciones visibles indican el formato esperado.
- El botón «Limpiar» usa `type="reset"` para restaurar los valores iniciales de los campos. El evento `reset` también borra el mensaje de resultado. Puede activarse con teclado igual que el resto de botones nativos.

## Validación en cliente y en servidor

Los atributos HTML y el cálculo de fecha son comprobaciones del lado del cliente. Pueden ayudar a detectar errores de entrada, pero no constituyen una comprobación de servidor ni protegen datos frente a un sistema remoto. En esta práctica no existe un servidor que reciba el formulario.

| Requisito | Atributo o mecanismo HTML | Validación cliente | Validación en un backend real |
|---|---|---|---|
| Email obligatorio y con formato válido | `type="email"` y `required` | El navegador exige un valor y comprueba su sintaxis básica. | Rechazar valores vacíos o mal formados y, si el servicio lo necesita, verificar que se controla la dirección. La validación HTML no demuestra que el buzón exista. |
| Teléfono español obligatorio | `type="tel"`, `required` y `pattern` | El navegador exige el formato `+34 666 777 888`. | Validar de nuevo el valor recibido con una regla equivalente, normalizarlo de forma definida y comprobar los requisitos del servicio. |
| Nacimiento obligatorio, no futuro y edad mínima de 18 | `type="date"`, `required` y `max` calculado dinámicamente | JavaScript calcula el último día admisible desde la fecha local actual; el navegador impide superar ese `max`. | Volver a calcular la edad con la fecha vigente en el servidor y rechazar fechas futuras o que no alcancen los 18 años. No confiar en el valor `max` enviado por el navegador. |
| Contraseña obligatoria de 8 caracteres como mínimo | `type="password"`, `required` y `minlength="8"` | El navegador exige el valor y su longitud mínima. | Repetir las reglas de presencia y longitud. En una aplicación real, proteger el transporte, no registrar la contraseña y almacenarla solo mediante un mecanismo de hash de contraseñas adecuado; esta demostración no la almacena. |

La validación de servidor queda fuera del alcance y no se ha realizado. Solo tendría sentido implementarla si en el futuro se añadiera un backend; entonces también habría que definir el tratamiento y la protección de los datos antes de recopilar información real.
