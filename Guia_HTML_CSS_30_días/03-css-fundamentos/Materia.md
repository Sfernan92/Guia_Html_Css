# Materia · Fundamentos de CSS

Lee el ejemplo junto a su explicación. Los fragmentos van dentro del archivo indicado en cada práctica o en el ejemplo del módulo.

## Día 11 · Tu primera hoja de estilos

Una regla CSS tiene un selector y un bloque con declaraciones. Una declaración junta una propiedad y un valor. El navegador necesita descargar o abrir la hoja enlazada desde head con link. Guarda styles.css junto a index.html y escribe el nombre exacto en href. Prueba primero un cambio fácil de reconocer.

```css
body {
  color: #172033;
  background-color: #f3f7fa;
}
```

## Día 12 · Selectores de clase y atributo

p selecciona por etiqueta, .precio por clase y #catalogo por id. .precio.descuento exige ambas clases en el mismo elemento. .libro .precio exige que el precio esté dentro de un elemento con clase libro. [data-id] selecciona por presencia del atributo. Las comas agrupan selectores que comparten declaraciones.

```css
.libro .precio { font-weight: 700; }
.precio.descuento { color: #9a3412; }
[data-categoria="ficcion"] { border-color: #0f766e; }
```

## Día 13 · Cascada, prioridad y herencia

En reglas normales de la misma hoja y sin capas, gana la regla que coincide y tiene mayor especificidad. Un id pesa más que una clase y una clase pesa más que una etiqueta. Si empatan, gana la última declaración aplicable. Propiedades como color y font-family suelen heredarse del padre. margin no se hereda de esa manera. Styles muestra declaraciones tachadas y Computed muestra el valor final.

```css
.precio { color: #155e75; }
p { color: #334155; }
.precio { color: #9a3412; }
```

## Día 14 · Modelo de caja

Una caja tiene contenido, padding interior, borde y margin exterior. Con content-box, width mide solo el contenido. Con border-box, width incluye contenido, padding y borde. El margen sigue siendo exterior. DevTools muestra las cuatro zonas con sus medidas.

```css
* { box-sizing: border-box; }
.libro { width: 240px; padding: 16px; border: 2px solid; margin: 12px; }
```

## Día 15 · Tipografía, unidades y variables

px expresa píxeles CSS. rem se basa en el tamaño de letra raíz. em depende del tamaño de letra pertinente para la propiedad y puede acumularse en tamaños de fuente anidados. Un porcentaje depende de la propiedad y su referencia. line-height sin unidad escala con el tamaño del texto. Una propiedad personalizada declarada en :root puede reutilizarse mediante var().

```css
:root { --tinta: #172033; --espacio: 1rem; }
body { color: var(--tinta); font-family: system-ui, sans-serif; line-height: 1.6; }
.libro { padding: var(--espacio); }
```
