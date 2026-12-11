# IA-8: Conceptos técnicos de LMSGI

## Ruta relativa

- **Comparación cotidiana:** es como dar indicaciones desde el lugar donde estás, sin indicar una dirección completa.
- **Ejemplo de InfraManager:** desde `web/index.html`, el enlace `<a href="servidores.html">Servidores</a>` apunta al listado que está en la misma carpeta.
- **Error habitual:** olvidar que la ruta se calcula desde la carpeta del archivo actual.

## JSON

- **Comparación cotidiana:** se parece a una ficha ordenada con nombres de campos y sus valores.
- **Ejemplo de InfraManager:** `{"id":"SRV-001","nombre":"servidor-web-01","estado":"activo"}`.
- **Error habitual:** usar comillas simples o dejar una coma extra al final.

## XML bien formado

- **Comparación cotidiana:** se parece a un documento con etiquetas ordenadas, donde cada apertura debe tener su cierre.
- **Ejemplo de InfraManager:** `<servidor><id>SRV-001</id><estado>activo</estado></servidor>`.
- **Error habitual:** olvidar cerrar una etiqueta o anidarlas en un orden incorrecto.

## Evidencia

- `evidencias/ia/ia-8-conceptos-tecnicos.png`
