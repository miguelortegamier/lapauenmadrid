# lapauenmadrid

Web sobre la PAU, las notas de corte y la lista de espera en la Comunidad de Madrid.

Esta web trata de ayudar a los estudiantes de 2º de bachillerato en general y a los que quieren estudiar un grado en la Comunidad de Madrid en particular. 

## Cómo se calcula la nota de corte de admisión

Primero está tu nota de admisión, que puede llegar a 14 puntos y cambia según el grado que pidas:

- **Nota de acceso (CAU), hasta 10** = 0,6 × nota media de Bachillerato + 0,4 × nota de la fase de acceso de la PAU.
- **Nota de admisión, hasta 14** = CAU + a × M1 + b × M2.

M1 y M2 son las dos materias que más te suman, aprobadas con un 5 o más. Los pesos a y b son 0,1 o 0,2, y una misma materia puede pesar distinto, o nada, en cada grado.

La **nota de corte** es la nota de admisión de la última persona que consigue plaza:

1. Cada universidad fija las plazas de cada grado.
2. Quienes lo han pedido se ordenan por su nota de admisión, de mayor a menor.
3. Se reparten las plazas. La nota de quien ocupa la última es la nota de corte.

Nadie la decide de antemano. La del curso anterior orienta, pero no es un requisito.

## La importancia de hacer bien la preinscripción

Se hace una sola solicitud para las seis universidades públicas de Madrid, con un máximo de 12 estudios.

- **Ordénalos por lo que de verdad quieres**, no por lo que crees que te va a dar la nota. Pedir primero un grado difícil no te resta opciones en los siguientes.
- **Incluye también los que ves fuera de tu alcance.** Si no los pides, tampoco podrás entrar en su lista de espera.
- **Confirma la solicitud** y guarda el resguardo.
- **Revísala antes del cierre.** Después ya no se pueden añadir grados ni cambiar el orden.

## La lista de espera puede relajar un poco la nota de corte

Cuando hay admitidos que no se matriculan, sus plazas pasan a quienes se quedaron fuera, empezando por la nota más alta. Por eso la nota de corte de julio suele bajar. En Medicina de la UCM, por ejemplo, pasó de 13,053 a 12,911 en 2026-27.

Solo puedes estar en la lista de los grados que pusiste por delante del que te han dado, y en casi todas las universidades hay que pedirlo en plazo. Lo que bajó otros años no dice lo que pasará este.

## Traslados entre grados: otra forma de estudiar lo que quieres

Si no entras en el grado que querías, puedes empezar otro y pedir más adelante el cambio de estudios o de universidad.

- Como mínimo, te tienen que reconocer **30 créditos** en el grado al que quieres ir, y algunas universidades piden más: la UAH exige casi dos cursos completos. Conviene empezar en un grado con asignaturas parecidas.
- Las plazas son limitadas y no todos los centros las ofrecen. Cada universidad fija sus requisitos, sus plazos y cómo ordena las solicitudes.
- También puedes repetir la preinscripción y, si entras, pedir que te reconozcan los créditos aprobados.

No es una vía garantizada: consulta las condiciones antes de elegir el grado de partida. La web compara lo que pide cada una de las seis universidades, con plazas, puntuaciones y normativa, en el apartado «Traslados».

## Archivos

- `index.html`: la página, con sus textos.
- `notas.json`: notas de corte por estudio y curso.
- `ponderaciones.json`: ponderaciones de las materias para 2027-28.
- `espera.json`: notas de corte tras la lista de espera.
- `fichas.json`: textos de las fichas de «¿De qué va cada grado?».
- `tasas.json`: tasas de rendimiento, éxito y evaluación, y estudiantes nuevos, de los grados de la UPM.

Los datos salen de los documentos oficiales enlazados en el apartado «Fuentes» de la web.

## Verla en tu ordenador

Con doble clic en `index.html` no cargan los datos. En la carpeta, ejecuta `python3 -m http.server` y abre http://localhost:8000.
