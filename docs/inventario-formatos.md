# Inventario de formatos

## Información de referencia

Los datos de recursos que aparecen en InfraManager son ejemplos ficticios de un proyecto educativo. Los servidores, equipos, máquinas virtuales, servicios y direcciones IP mostrados no representan una infraestructura real y no deben utilizarse como configuración de producción.

Para comparar los diferentes formatos se utilizará inicialmente la información de un servidor ficticio:

- Identificador: SRV-001
- Nombre: servidor-web-01
- Dirección IP: 192.168.1.10
- Sistema operativo: Ubuntu Server
- Estado: activo

La misma información de demostración podrá representarse en diferentes formatos dependiendo de su finalidad.

## Formatos seleccionados

### TXT

El formato de texto plano permite almacenar información de forma sencilla y legible.

**Uso previsto en InfraManager:** información simple o auxiliar.

**Ventaja:** es fácil de leer y editar.

**Limitación:** no establece una estructura formal para relacionar los datos.

### CSV

CSV permite organizar información en filas y columnas.

**Uso previsto en InfraManager:** inventarios y listados de recursos.

**Ventaja:** es adecuado para trabajar con información tabular.

**Limitación:** representa peor las relaciones jerárquicas entre los datos.

### HTML

HTML es un lenguaje de marcas orientado a la creación de documentos para la web.

**Uso previsto en InfraManager:** mostrar información de los recursos en una página web.

**Ventaja:** permite estructurar y presentar información para su visualización en navegadores.

**Limitación:** no será el formato principal para intercambiar los datos internos del proyecto.

### XML

XML es un lenguaje de marcas de propósito general que permite definir estructuras de información propias.

**Uso previsto en InfraManager:** representar información estructurada y jerárquica e intercambiarla entre sistemas.

**Ventaja:** permite representar jerarquías y crear vocabularios específicos.

**Limitación:** puede resultar más extenso que otros formatos.

### JSON

JSON es una notación para representar datos estructurados.

**Uso previsto en InfraManager:** intercambio de información entre aplicaciones o mediante APIs.

**Ventaja:** tiene una estructura compacta y es habitual en el intercambio de datos entre aplicaciones.

**Limitación:** no es un lenguaje de marcas.

### Markdown

Markdown es un lenguaje de marcado ligero pensado principalmente para documentos de texto.

**Uso previsto en InfraManager:** documentación del proyecto.

**Ventaja:** es sencillo de escribir y leer en texto plano.

**Limitación:** no está pensado como formato principal para el intercambio estructurado de datos entre sistemas.

## Resumen

| Formato | Clasificación | Uso previsto |
|---|---|---|
| TXT | Texto plano | Información simple o auxiliar |
| CSV | Formato tabular | Inventarios y listados |
| HTML | Lenguaje de marcas | Presentación web |
| XML | Lenguaje de marcas | Información estructurada e intercambio |
| JSON | Notación de datos | Intercambio entre aplicaciones |
| Markdown | Marcado ligero | Documentación |

## Decisión inicial

InfraManager utilizará cada formato según la finalidad de la información:

- TXT para texto sencillo.
- CSV para inventarios y datos tabulares.
- HTML para presentación web.
- XML para información jerárquica e intercambio estructurado.
- JSON para intercambio de datos entre aplicaciones.
- Markdown para la documentación del proyecto.

Estas decisiones podrán revisarse a medida que el proyecto avance y aumenten sus necesidades.