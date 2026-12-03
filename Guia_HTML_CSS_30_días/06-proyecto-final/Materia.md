# Materia · Proyecto final y revisión

Lee el ejemplo junto a su explicación. Los fragmentos van dentro del archivo indicado en cada práctica o en el ejemplo del módulo.

## Día 26 · Planificar el catálogo final

Define qué quiere hacer quien visita la página. Aquí podrá explorar libros, reconocer precios y consultar el estado de lectura. Antes de diseñar, enumera los contenidos y decide qué etiqueta expresa cada uno. Haz un borrador de encabezados y de destinos internos.

```html
<nav aria-label="Principal">
  <ul><li><a href="#catalogo">Catálogo</a></li></ul>
</nav>
```

## Día 27 · Construir el HTML final

Construye primero la estructura y añade datos de ejemplo. Mantén encabezados jerárquicos, id únicos y controles con etiquetas. Las fichas pueden repetir una plantilla con la misma estructura y clases estables. El texto y los atributos data-* cumplen funciones distintas: escribe el estado visible además del código de inventario.

```html
<article class="libro" data-id="B-104">
  <h3>El jardín secreto</h3>
  <p>Una historia sobre amistad y curiosidad.</p>
  <p class="precio descuento">15,99 € · Oferta</p>
</article>
```

## Día 28 · Construir el CSS final

El orden de una hoja de estilos ayuda a encontrar reglas. Empieza por variables, ajustes globales y tipografía. Luego reúne reglas de distribución y componentes. Cierra con consultas de medios. Elige nombres de clase ligados a la función, como .precio, para poder modificar la apariencia sin cambiar el significado del HTML.

```css
:root { --fondo: #f3f7fa; --tinta: #172033; }
body { background: var(--fondo); color: var(--tinta); }
.catalogo { display: grid; gap: 1rem; }
```

## Día 29 · Probar y arreglar errores

Una prueba repetible incluye las condiciones y el resultado esperado. Comprueba el orden de tabulación, el contraste de textos, los enlaces, las rutas y el ajuste con texto largo. Cambia una propiedad cada vez al depurar y guarda la corrección en tus archivos cuando hayas confirmado el efecto.

```css
/* Prueba de diagnóstico temporal */
.libro { outline: 1px dashed #334155; }
```

## Día 30 · Entrega y reto de transferencia

Una entrega reproducible incluye todos los recursos locales y una entrada clara. Pide a otra persona que abra index.html o muévelo temporalmente a otra carpeta junto con todo el proyecto para verificar las rutas relativas. El proyecto es estático y el formulario demuestra validación del navegador. La misma estructura de fichas sirve para otros catálogos.

```html
<article class="libro" data-id="B-107">
  <h3>Mi próximo libro</h3>
  <p class="precio">12,00 €</p>
</article>
```
