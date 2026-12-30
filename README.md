# lapauenmadrid

Web sobre la PAU, las notas de corte y la lista de espera en la Comunidad de Madrid.

## Cambiar el texto

1. Abre [index.html](index.html) y pulsa el lápiz («Edit this file»).
2. Busca con Ctrl+F (Cmd+F en Mac) la frase que quieres cambiar, tal como aparece en la web.
3. Cambia solo las palabras. Deja como están las etiquetas, que van entre `<` y `>`.
4. Pulsa «Commit changes…» y confirma.

| Para | Escribe |
|---|---|
| Un párrafo | `<p>Texto</p>` |
| Un punto de una lista | `<li>Texto</li>` |
| Negrita | `<b>texto</b>` |
| Un enlace | `<a href="https://…">texto</a>` |

El texto está entre `TEXTO EDITABLE` y `FIN DEL TEXTO`; la cabecera va justo antes. Las frases que cambian al usar los selectores están en el programa, al final del archivo.

Si algo sale mal, en «History» están todas las versiones anteriores.

## Archivos

- `index.html`: la página, con sus textos.
- `notas.json`: notas de corte por estudio y curso.
- `ponderaciones.json`: ponderaciones de las materias para 2027-28.
- `espera.json`: notas de corte tras la lista de espera.

Los datos salen de los documentos oficiales enlazados en el apartado «Fuentes» de la web.

## Verla en tu ordenador

Con doble clic en `index.html` no cargan los datos. En la carpeta, ejecuta `python3 -m http.server` y abre http://localhost:8000.
