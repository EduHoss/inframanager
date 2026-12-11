# Mapa inicial de información

## Proyecto

InfraManager organizará información relacionada con los recursos de una infraestructura informática.

## Carácter de los datos

InfraManager es un proyecto educativo ficticio. Los servidores, equipos, máquinas virtuales, servicios y direcciones IP que se muestran son datos de demostración: no representan una infraestructura real y no deben utilizarse como configuración de producción.

## Recursos principales

### Servidores

Cada servidor tendrá inicialmente:

- Identificador
- Nombre
- Dirección IP
- Sistema operativo
- Estado

### Equipos

Cada equipo tendrá inicialmente:

- Identificador
- Nombre
- Ubicación
- Sistema operativo (opcional)
- Estado

### Máquinas virtuales

Cada máquina virtual tendrá inicialmente:

- Identificador
- Nombre
- Servidor anfitrión
- Sistema operativo
- Estado

### Servicios

Cada servicio tendrá inicialmente:

- Identificador
- Nombre
- Tipo de servicio
- Servidor asociado
- Puerto (opcional)
- Estado

## Fichas de recursos

Las fichas de equipo, máquina virtual y servicio serán plantillas navegables desde sus respectivos listados, aunque todavía no existan registros concretos. Mostrarán un aviso de que el contenido está pendiente de completar y no incluirán datos inventados.

## Relaciones entre los recursos

- Un servidor puede alojar una o varias máquinas virtuales.
- Un servidor puede ejecutar uno o varios servicios.
- Un equipo estará asociado a una ubicación.

## Información de referencia

Para comenzar el proyecto se utiliza un servidor ficticio como ejemplo didáctico:

- Identificador: SRV-001
- Nombre: servidor-web-01
- Dirección IP: 192.168.1.10
- Sistema operativo: Ubuntu Server
- Estado: activo

Esta información de demostración sirve para representar los mismos datos en diferentes formatos. No describe una infraestructura real ni debe utilizarse como configuración de producción.