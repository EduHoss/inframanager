# IA-6: Detección de errores de HTML

## Resultado

Se detectaron los **5 de 5 errores iniciales** del ejemplo. Además, se observó que el ejemplo tenía un **sexto problema adicional**: el enlace «aquí» no describe su destino.

## Errores iniciales y correcciones

1. **Falta `lang="es"` en `<html>`.** Añadir el atributo, por ejemplo, `<html lang="es">`, para declarar el idioma principal.
2. **Hay dos encabezados `<h1>`.** Mantener un único título principal y cambiar el encabezado «Servidores» a `<h2>`.
3. **Se usa `<h3>` sin un `<h2>` anterior.** Corregir la jerarquía: tras el `<h2>` de «Servidores», el encabezado «Servidor registrado» podría ser `<h3>`.
4. **La imagen no tiene `alt`.** Añadir un texto alternativo breve y adecuado, por ejemplo `alt="Ilustración de un servidor en un armario rack"`.
5. **La tabla no identifica sus cabeceras.** Usar elementos `<th scope="col">` para los nombres de las columnas, dentro de una fila de encabezado.

## Problema adicional

El enlace con el texto «aquí» no describe claramente el destino. Sustituirlo por un texto específico, por ejemplo, «Ver la ficha del servidor SRV-001».

## Evidencia

- Captura referenciada: `evidencias/ia/ia-6-deteccion-errores.png`
