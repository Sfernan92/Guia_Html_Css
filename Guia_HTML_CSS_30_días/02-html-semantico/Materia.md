# Materia · HTML semántico y accesible

Lee el ejemplo junto a su explicación. Los fragmentos van dentro del archivo indicado en cada práctica o en el ejemplo del módulo.

## Día 6 · Secciones con significado

header presenta una página o una sección. nav identifica la navegación principal. main contiene el contenido principal y footer agrupa información de cierre. Usa section para un apartado temático que normalmente tiene encabezado y article para una pieza que se entiende por sí sola. div agrupa elementos cuando no necesitas un significado específico.

```html
<section aria-labelledby="novedades">
  <h2 id="novedades">Novedades</h2>
  <article><h3>El jardín secreto</h3></article>
</section>
```

## Día 7 · Clases, id y datos

class permite agrupar elementos y admite varios nombres separados por espacios. id identifica un elemento único en el documento y sirve de destino para enlaces. Los atributos data-* guardan datos personalizados que el navegador no muestra como texto. Puedes inspeccionarlos en el DOM y usarlos después en un selector CSS.

```html
<article class="libro" data-id="B-104" data-categoria="ficcion">
  <h3>El jardín secreto</h3>
  <p class="precio descuento">15,99 €</p>
</article>
```

## Día 8 · Tablas para datos

Una tabla representa filas y columnas relacionadas. caption explica qué datos contiene. thead y tbody agrupan cabecera y cuerpo. Cada tr es una fila. th representa una cabecera y td un dato. Para una tabla sencilla, scope="col" asocia una cabecera con su columna. La demo original muestra filas con div y roles. Aquí puedes conseguir la estructura con etiquetas nativas.

```html
<tr><th scope="col">Libro</th><th scope="col">Estado</th></tr>
<tr><td>El jardín secreto</td><td>Leído</td></tr>
```

## Día 9 · Formularios básicos

form agrupa controles. label vincula un texto visible con un campo cuando for coincide con id. name identifica el campo cuando se envía. type="email" solicita formato de correo y required exige un valor. Las validaciones del navegador ayudan al usuario. Guardar o enviar mensajes de forma real requiere un servicio que procese el formulario.

```html
<label for="correo">Correo electrónico</label>
<input id="correo" name="correo" type="email" required>
<button type="submit">Probar formulario</button>
```

## Día 10 · Revisión de accesibilidad HTML

El teclado permite recorrer los controles interactivos en orden con Tab y retroceder con Mayús+Tab. Los enlaces navegan y los botones ejecutan acciones. Los nombres visibles deben explicar el destino o la acción. Un texto como «Catálogo» funciona fuera de contexto mejor que «Haz clic aquí». El orden del DOM determina el orden natural de lectura y foco.

```html
<a href="#catalogo">Saltar al catálogo</a>
<section id="catalogo"><h2>Catálogo</h2></section>
```
