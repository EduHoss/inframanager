# IA-7: Tabla y ficha de servidor accesibles

## Ejemplos generados

Los registros siguientes son ficticios y se incluyen únicamente para aprender.

### Tabla de servidores

```html
<table>
    <caption>Servidores de ejemplo de InfraManager</caption>
    <thead>
        <tr>
            <th scope="col">Identificador</th>
            <th scope="col">Nombre</th>
            <th scope="col">Dirección IP</th>
            <th scope="col">Sistema operativo</th>
            <th scope="col">Estado</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">SRV-DEMO-001</th>
            <td>servidor-web-demo</td>
            <td>192.0.2.10</td>
            <td>Linux de ejemplo</td>
            <td>Activo</td>
        </tr>
        <tr>
            <th scope="row">SRV-DEMO-002</th>
            <td>servidor-datos-demo</td>
            <td>192.0.2.20</td>
            <td>Linux de ejemplo</td>
            <td>Inactivo</td>
        </tr>
    </tbody>
</table>
```

### Ficha de servidor

```html
<main id="contenido-principal">
    <nav aria-label="Ruta de navegación">
        <ol>
            <li><a href="index.html">Inicio</a></li>
            <li><a href="servidores.html">Servidores</a></li>
            <li aria-current="page">Servidor web de ejemplo</li>
        </ol>
    </nav>

    <h1>Servidor web de ejemplo</h1>

    <section aria-labelledby="datos-servidor">
        <h2 id="datos-servidor">Datos del servidor</h2>

        <dl>
            <dt>Identificador</dt>
            <dd>SRV-DEMO-001</dd>

            <dt>Dirección IP</dt>
            <dd>192.0.2.10</dd>

            <dt>Sistema operativo</dt>
            <dd>Linux de ejemplo</dd>

            <dt>Estado</dt>
            <dd>Activo</dd>
        </dl>
    </section>

    <p><a href="servidores.html">Volver al listado de servidores</a></p>
</main>
```

Los datos de la tabla y la ficha son ficticios; no representan recursos reales del proyecto.

## Elementos explicados

- **`caption`:** proporciona un título o descripción breve para la tabla.
- **`thead`:** agrupa la fila o filas que contienen las cabeceras de la tabla.
- **`tbody`:** agrupa las filas con los registros.
- **`scope="col"`:** indica que un encabezado `<th>` corresponde a una columna.
- **`scope="row"`:** indica que un encabezado `<th>` identifica la fila, en este ejemplo el servidor.
- **`dl`, `dt` y `dd`:** forman una lista descriptiva; `<dl>` contiene los pares, `<dt>` nombra cada dato y `<dd>` muestra su valor.

## Ayuda para lectores de pantalla

El título de la tabla ayuda a identificar de qué trata. Los encabezados de columna y de fila permiten relacionar cada valor con su categoría y con el servidor correspondiente. En la ficha, los encabezados organizan la información y la lista descriptiva asocia cada nombre de campo con su valor. La región `nav` está identificada como ruta de navegación, y `aria-current="page"` señala el elemento actual.

## Estado

Ejemplos didácticos; no se han incorporado a las páginas HTML del proyecto. No se registran validaciones realizadas.

## Evidencia

- `evidencias/ia/ia-7-tabla-ficha-accesible.png`
