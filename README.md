# Tres tarjetas responsive

## Objetivo

Construye desde cero el HTML y el CSS del componente de tres tarjetas. Empieza por la vista móvil, con las tarjetas una debajo de otra. Después usa una media query para colocarlas en una fila cuando haya espacio suficiente. Compara tu resultado con `design/mobile-design.jpg` y `design/desktop-design.jpg`.

`index.html` ya incluye el documento básico y la carga de las fuentes. El contenido para copiar y envolver con etiquetas HTML está en `contenido.md`. En `style.css` solo está preparado `box-sizing`.

## Colores

| Uso | Valor |
| --- | --- |
| Tarjeta Sedans | `hsl(31, 77%, 30%)` |
| Tarjeta SUVs | `hsl(184, 100%, 22%)` |
| Tarjeta Luxury | `hsl(179, 100%, 13%)` |
| Párrafos | `hsla(0, 0%, 100%, 0.8)` |
| Fondo, títulos y botones | `hsl(0, 0%, 95%)` |

## Tipografía

- Texto: **Lexend Deca**, 15 px, peso 400.
- Títulos: **Big Shoulders Display**, peso 700.

## Pasos

1. Crea una estructura semántica con un contenido principal y tres tarjetas. Añade imágenes, títulos, párrafos y enlaces.
2. Aplica colores, tipografía y espaciado para la vista móvil.
3. Prueba la página a distintos anchos. Añade una media query para mostrar las tres tarjetas en horizontal en pantallas amplias.
4. Comprueba que se puede navegar por los enlaces con el teclado y que el foco se ve.

Para el ejercicio de clase, puedes reservar `200px` de altura para los párrafos en la vista de escritorio y observar si los botones se alinean. Después prueba qué ocurre al estrechar la pantalla o ampliar el texto.

La solución oscurece el naranja y aumenta ligeramente la opacidad del texto respecto a la paleta original para mejorar el contraste. Usa `min-height` en los párrafos: mantiene la alineación con este contenido y permite que crezcan si el texto necesita más espacio.

## Material

- Diseños: carpeta `design/`.
- Iconos: carpeta `images/`.
- Ayuda para consultar una IA: `prompt-para-ia.md`.
- La rama `solution` contiene una posible solución para revisar al terminar.
