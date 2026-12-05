# Decisiones de la galería

Preparé dos versiones de la foto del motor: la original de 800 × 800
y una copia reducida de 480 × 480. Usé <picture> para que el navegador
cargue la pequeña por debajo de 768 px de ancho y la original a partir
de ese ancho. Lo comprobé en la pestaña Red de Chrome a 500 y 1000 px.

Añadí un texto alternativo que describe la foto. Bloqueé la carga de
la imagen en Chrome y comprobé que el texto seguía siendo visible.

Usé JSON-LD para describir la galería como Article. En una copia de
prueba usé Product para describir el motor. El validador de Schema.org
reconoció los dos tipos con 0 errores y 0 advertencias.

La procedencia de la foto está en licencias_recursos.md. Su licencia
queda sin verificar.