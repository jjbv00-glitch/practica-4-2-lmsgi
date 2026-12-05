# Práctica 3.1 · Tabla de datos

Joan Josep Beltrán Vercher · Lenguajes de Marcas · 2 de noviembre de 2026

## Qué hemos trabajado

He continuado el catálogo de Technical Workshop Manager que ya tenía de la entrega anterior. No he creado todas las tablas desde cero en esta práctica. He confirmado las existencias y he trabajado sobre las cuatro tablas: Automatismos, Motores y variador, Neumática y Cables.

Cada fila identifica un repuesto. Las columnas muestran su referencia, nombre, ubicación, unidad y cantidades. Los cables se cuentan en metros; los demás repuestos, en unidades.

## Comentario y decisión sobre el archivo de la práctica

El enunciado llama `tabla.html` al archivo de la práctica 3.1. He decidido mantener las tablas en `catalogo.html`, donde ya forman parte del catálogo de Workshop Manager. Así uso los datos reales del proyecto y evito tener dos archivos con las mismas tablas que habría que actualizar por separado.

Para revisar esta práctica, el archivo que hay que abrir es `catalogo.html`. La diferencia respecto al nombre indicado en el enunciado es una decisión de organización del proyecto; no se ha confirmado con el profesor que acepte ese cambio de nombre.

## Estructura de las tablas

- `caption` indica de qué trata cada tabla.
- `thead` agrupa los encabezados y `tbody` las filas de repuestos.
- `th scope="col"` identifica lo que significa cada columna.
- `th scope="row"` identifica el repuesto de cada fila.
- `td` contiene los datos normales.

Los encabezados permiten relacionar los datos con su fila y su columna. No convierten las celdas en elementos recorribles con Tab. Tab se utiliza para avanzar por los enlaces y otros controles.

## Cantidades y reposición

El stock actual es lo que hay físicamente. El reservado ya está comprometido para un trabajo. El disponible es el actual menos el reservado.

Por ejemplo, tenemos seis relés y dos reservados: solo podemos disponer de cuatro. Si reservamos otros tres, quedaría uno disponible y estaríamos por debajo del mínimo de dos. Ese segundo caso es un ejemplo hablado, no un cambio realizado en las existencias.

He añadido la columna «Reponer» a las cuatro tablas. Para ello he añadido un encabezado y una celda al final de cada fila. Mostramos «Sí» cuando el disponible es menor que el mínimo y «No» en los demás casos. Con las existencias actuales todos muestran «No». Igualar el mínimo no significa estar por debajo. En algunas piezas el mínimo es cero porque se compran cuando se necesitan.

La página es estática: las cantidades y «Reponer» están escritas en HTML. No se recalculan automáticamente, no se registran retiradas y no se envían avisos a compras.

## Incidencia de validación

Después de añadir la columna, el validador señaló cuatro filas con nueve celdas en una tabla cuyo encabezado tenía ocho columnas. Revisamos el encabezado de Neumática y se corrigió el desajuste. La siguiente validación de catalogo.html terminó sin errores ni avisos.

## Pantallas pequeñas

Al estrechar la ventana, las columnas se reducen hasta que la tabla necesita desplazamiento horizontal. Joan confirmó que podía consultar los datos y navegar. También se probó la emulación móvil de Chrome. Esto no equivale a una prueba en un teléfono real.

## Funciones para más adelante

Registrar entradas, retiradas y reservas; recalcular cantidades y mostrar avisos de reposición. El envío a compras requeriría otra funcionalidad.
