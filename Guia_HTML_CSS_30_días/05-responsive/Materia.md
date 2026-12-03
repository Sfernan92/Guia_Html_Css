# Materia · Diseño adaptable

Lee el ejemplo junto a su explicación. Los fragmentos van dentro del archivo indicado en cada práctica o en el ejemplo del módulo.

## Día 21 · Viewport y enfoque mobile first

El viewport es el área disponible para mostrar la página. La etiqueta meta viewport hace que en móviles el ancho inicial corresponda al del dispositivo en píxeles CSS. Diseñar mobile first consiste en partir de un diseño que cabe en poco espacio y añadir cambios cuando hay más espacio.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## Día 22 · Consultas de medios

Una media query aplica reglas cuando se cumple una condición del entorno. min-width comprueba el ancho mínimo del viewport. Elige puntos de cambio donde el contenido deje de caber cómodamente. Si dos consultas coinciden, las declaraciones también se resuelven por cascada.

```css
@media (min-width: 40rem) {
  .catalogo { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (min-width: 64rem) {
  .catalogo { grid-template-columns: repeat(3, minmax(0, 1fr)); }
}
```

## Día 23 · Imágenes y tipografía fluidas

max-width: 100% permite que una imagen se reduzca al espacio de su contenedor. height: auto conserva su proporción. width y height como atributos HTML pueden reservar espacio antes de que cargue si reflejan sus dimensiones reales. clamp(mínimo, preferido, máximo) permite que un valor crezca dentro de límites.

```css
img { max-width: 100%; height: auto; }
h1 { font-size: clamp(2rem, 1.3rem + 3vw, 4rem); }
```

## Día 24 · Estados, foco y contraste

:hover activa un estilo cuando el puntero está encima. :focus-visible señala el foco cuando el navegador determina que se necesita un indicador, como al navegar habitualmente con teclado. Conserva un contorno visible. Usa subrayado, texto e iconos con significado para comunicar estados junto con el color.

```css
a:hover { text-decoration-thickness: .16em; }
:focus-visible { outline: 3px solid #1d4ed8; outline-offset: 3px; }
```

## Día 25 · Auditoría en varios anchos

La vista adaptable simula tamaños y ayuda a repetir casos. Comprueba el ajuste cerca de los puntos de cambio, con contenido largo y con zoom. Si una tabla necesita desplazamiento, limita ese desplazamiento a su propia región y conserva sus filas y cabeceras nativas.

```css
.tabla-desplazable { max-width: 100%; overflow-x: auto; }
```
