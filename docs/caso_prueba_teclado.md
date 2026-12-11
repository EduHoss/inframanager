# Caso de prueba: navegación por teclado en la tabla

## Objetivo

Comprobar que la página de la práctica se puede recorrer con teclado y que las celdas de datos se pueden interpretar en el contexto de su grupo, columna y servidor.

## Preparación

- Abrir `tablas/tabla.html` en un navegador.
- Para comprobar asociaciones anunciadas, disponer de un lector de pantalla compatible con el navegador. Esta parte es un procedimiento propuesto y no se considera realizada.

## Pasos de navegación por teclado

1. Recargar la página y no utilizar el ratón.
2. Pulsar Tab y comprobar que el foco llega al enlace «Saltar al contenido».
3. Continuar con Tab y Mayús+Tab para recorrer los enlaces disponibles; comprobar que el indicador de foco es visible y que el orden es lógico.
4. Activar «Saltar al contenido» con Enter y comprobar que la vista se desplaza al contenido principal.
5. Comprobar que no hay trampas de teclado y que se puede continuar el recorrido en ambos sentidos.

Las celdas normales de una tabla no suelen formar parte del orden de tabulación. La navegación entre celdas para evaluar sus encabezados se realiza con el modo o los comandos de tabla del lector de pantalla, no suponiendo que Tab se moverá de celda en celda.

## Comprobación del contexto de una celda

1. Con el lector de pantalla activo, situarse en la tabla y utilizar sus comandos de navegación por tabla para llegar a la dirección IP `192.0.2.10` de la primera fila.
2. Comprobar que se puede identificar el contexto asociado: grupo «Características», columna «Dirección IP» y fila «SRV-DEMO-01».
3. Repetir con otra celda, por ejemplo el estado de `SRV-DEMO-02`, y comprobar que se identifica el grupo «Estado», la columna «Estado» y la fila correspondiente.

## Resultado esperado

- El foco de teclado es visible, sigue un orden comprensible y no queda atrapado.
- El enlace de salto permite ir al contenido principal.
- Al recorrer una celda con el lector de pantalla, se puede comprender a qué grupo, columna y servidor pertenece.

## Registro

**Estado:** pendiente de ejecutar. No se registran resultados de navegación por teclado ni comprobaciones con lector de pantalla. La validación HTML con Nu Html Checker no sustituye estas pruebas de accesibilidad.
