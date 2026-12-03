# Materia · HTML desde cero

Lee el ejemplo junto a su explicación. Los fragmentos van dentro del archivo indicado en cada práctica o en el ejemplo del módulo.

## Día 1 · Tu primera página

HTML describe qué hay en una página. El navegador lee el archivo de texto y representa las etiquetas como elementos. Abre tu editor, crea una carpeta de trabajo, guarda el archivo como index.html en UTF-8 y ábrelo con doble clic. Tras cada cambio, guarda y refresca el navegador. Comprueba que el nombre no acaba en .txt. DOCTYPE activa el modo moderno. head contiene metadatos y body contiene la página visible. El atributo lang permite a las tecnologías de asistencia elegir el idioma.

```html
<!-- Dentro de head -->
<title>Mi biblioteca</title>
<!-- Dentro de body -->
<h1>Mi biblioteca</h1>
```

## Día 2 · Títulos y texto

Un encabezado anuncia una sección. Usa h1 para el título principal, h2 para secciones y h3 para sus subsecciones. El orden describe la jerarquía. Un p agrupa un párrafo. strong indica importancia y em expresa énfasis. Anida las etiquetas cerrando primero la que abriste en último lugar.

```html
<h2>Mis lecturas</h2>
<p>Este mes leeré <strong>dos libros</strong>.</p>
```

## Día 3 · Listas y enlaces

Usa ul para un grupo sin orden y ol para una secuencia. Cada elemento de una lista va en un li. El atributo href indica el destino de un enlace. Una URL completa comienza con el protocolo. Una ruta relativa se calcula desde el archivo actual. Un fragmento como #pendientes lleva al elemento con ese id.

```html
<a href="#pendientes">Ver lecturas pendientes</a>
<h2 id="pendientes">Lecturas pendientes</h2>
<ul><li>El jardín secreto</li></ul>
```

## Día 4 · Imágenes y rutas

img es un elemento vacío. src señala el recurso y alt proporciona un equivalente textual. Describe la información que la imagen añade al contenido. Para una decoración sin información usa alt vacío. En figure puedes relacionar la imagen con su pie figcaption. Conserva una estructura de carpetas predecible y usa barras / en las rutas.

```html
<figure>
  <img src="imagenes/portada.jpg" alt="Portada con un jardín amurallado">
  <figcaption>Primera edición de mi colección</figcaption>
</figure>
```

## Día 5 · DOM y primera revisión

El navegador construye el DOM, un árbol de elementos. El HTML es el código de partida y el DOM es la estructura que estás inspeccionando. Un hijo está directamente dentro de un padre. Dos elementos con el mismo padre son hermanos. En DevTools, la pestaña Elementos permite expandir el árbol. Los cambios hechos allí desaparecen al recargar la página.

```html
<main>
  <h1>Biblioteca</h1>
  <p>Un espacio para mis libros.</p>
</main>
```
