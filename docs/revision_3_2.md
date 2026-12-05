# Revisión de la práctica 3.2

La galería y su ejemplo de tipo Product muestran la misma fotografía de un motor monofásico. Las tres versiones se seleccionan con `picture` y los cortes del guion: por debajo de 768 px se carga la de 480 px, desde 768 px la de 768 px y desde 1200 px la de 1920 px.

La ficha `licencias_recursos.md` recoge la atribución, licencia y tamaños de la foto. Las capturas que ya estaban en `evidencias` corresponden a la entrega anterior.

En Chromium, `currentSrc` confirmó las versiones de 480, 768 y 1920 px a 375, 768 y 1200 px de ventana. Los dos bloques JSON-LD se pudieron leer como JSON y se comprobó que su ruta de imagen existe en la carpeta del proyecto. Queda pendiente la comprobación en el validador web de Schema.org.
