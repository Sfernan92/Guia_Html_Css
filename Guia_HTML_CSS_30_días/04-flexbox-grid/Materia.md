# Materia · Distribución con Flexbox y Grid

Lee el ejemplo junto a su explicación. Los fragmentos van dentro del archivo indicado en cada práctica o en el ejemplo del módulo.

## Día 16 · Flujo normal y tamaños

El flujo normal acomoda los elementos en el orden del documento. Los elementos de bloque suelen ocupar el ancho disponible y los elementos en línea conviven en la misma línea. max-width acota el ancho y los márgenes automáticos pueden centrar un bloque si queda espacio libre. gap requiere un contexto de distribución compatible como Flexbox o Grid.

```css
.contenedor {
  width: min(100% - 2rem, 64rem);
  margin-inline: auto;
}
```

## Día 17 · Flexbox para la navegación

Flexbox organiza los hijos directos en un eje principal. flex-direction define su dirección. justify-content reparte el espacio en el eje principal y align-items alinea en el transversal. flex-wrap permite que los elementos salten a otra línea. gap crea huecos entre elementos.

```css
.menu {
  display: flex;
  flex-wrap: wrap;
  gap: .75rem 1.25rem;
  align-items: center;
}
```

## Día 18 · Grid para las fichas

Grid define filas y columnas. grid-template-columns fija las pistas de columnas. fr reparte el espacio disponible. repeat(3, 1fr) crea tres pistas iguales en casos sencillos. minmax(0, 1fr) permite a la pista encogerse más que el mínimo automático. Los hijos directos del contenedor son los elementos de la cuadrícula.

```css
.catalogo {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}
```

## Día 19 · Combinar Flexbox y Grid

Puedes usar Grid para colocar fichas y Flexbox dentro de cada ficha. Con flex-direction: column, el eje principal pasa a ser vertical. Un margen automático antes del último elemento puede absorber espacio sobrante y empujarlo hacia abajo. Solo se nota cuando la ficha tiene más espacio que el que ocupa su contenido.

```css
.libro { display: flex; flex-direction: column; }
.precio { margin-block-start: auto; }
```

## Día 20 · Depurar una distribución

En DevTools puedes activar las superposiciones de Flexbox y Grid. Si las columnas no aparecen, selecciona el padre y comprueba display y sus hijos. Si hay desbordamiento, inspecciona el ancho calculado y busca textos indivisibles, elementos con ancho fijo o imágenes grandes. overflow-wrap permite partir cadenas largas en un elemento de texto.

```css
.libro { min-width: 0; overflow-wrap: anywhere; }
img { max-width: 100%; height: auto; }
```
