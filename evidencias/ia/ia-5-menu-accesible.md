# IA-5: Ejemplo de menú HTML accesible

## Código generado

```html
<!-- Enlace visible al recibir foco; permite saltar la navegación repetida. -->
<a href="#contenido-principal">Saltar al contenido</a>

<!-- El nombre accesible indica qué tipo de navegación contiene esta región. -->
<nav aria-label="Navegación principal">
    <ul>
        <li><a href="index.html" aria-current="page">Inicio</a></li>
        <li><a href="servidores.html">Servidores</a></li>
        <li><span>Equipos — Próximamente</span></li>
        <li><span>Máquinas virtuales — Próximamente</span></li>
        <li><span>Servicios — Próximamente</span></li>
        <li><span>Relaciones — Próximamente</span></li>
    </ul>
</nav>

<!-- El id debe coincidir con el fragmento del enlace de salto. -->
<main id="contenido-principal">
    <h1>InfraManager</h1>
    <p>Contenido principal de la página.</p>
</main>
```

## Atributos y elementos de accesibilidad explicados

- `href="#contenido-principal"` hace que el enlace de salto apunte al `id` correspondiente del elemento `main`.
- `<nav>` identifica semánticamente una región de navegación.
- `aria-label="Navegación principal"` proporciona un nombre accesible a esa región.
- `<ul>` y `<li>` estructuran las opciones como una lista.
- `href="index.html"` y `href="servidores.html"` son rutas relativas para los destinos disponibles.
- `aria-current="page"` indica que Inicio es la página actual.
- Las opciones futuras se muestran con `<span>`, no como enlaces, para evitar destinos inexistentes.
- `<main id="contenido-principal">` identifica el contenido principal y el destino del enlace de salto.

## Estado

Este es un ejemplo generado y revisado con fines de aprendizaje. No es una nueva implementación ni se ha incorporado a las páginas HTML del proyecto. No se registran validaciones realizadas.

## Evidencia

- `evidencias/ia/ia-5-menu-accesible.png`
