# Gestor de repuestos del taller (Technical Workshop Manager)

Web estática (sin servidor) de la asignatura **Lenguajes de Marcas y Sistemas de Gestión de Información** (LMSGI), módulo 0373. Reúne las páginas de los Temas 2, 3 y 4: HTML5 (HyperText Markup Language, lenguaje de marcas de hipertexto), tablas, multimedia y formularios.

**Autor:** Joan Beltrán
**Curso:** 1.º de Desarrollo de Aplicaciones Web (DAW), IES Sant Vicent Ferrer, Algemesí

## Enlace a la web publicada (GitHub Pages)

> ⚠️ **PENDIENTE DE SUSTITUIR:** cambiar `USUARIO` por mi usuario de GitHub y `NOMBRE-REPO` por el nombre real del repositorio. Después, borrar este aviso.

[https://USUARIO.github.io/NOMBRE-REPO/](https://USUARIO.github.io/NOMBRE-REPO/)

La web se sirve por HTTPS (HyperText Transfer Protocol Secure, protocolo seguro de transferencia de hipertexto) desde la rama `main` y la carpeta raíz (`/ (root)`).

## Qué contiene cada página

### Tema 2 · Estructura de la web (HTML5)

| Página | Descripción |
|---|---|
| `index.html` | Página de inicio: presenta el proyecto, el plano del taller y los enlaces principales. |
| `ubicaciones.html` | Plano del taller y lista de las 24 ubicaciones (estanterías, cajas y ganchos) con enlace a cada repuesto. |
| `movimientos.html` | Texto informativo sobre cómo se registrarán entradas, salidas y reservas. Todavía no es funcional. |
| `ayuda.html` | Ayuda de uso: cómo buscar un repuesto, qué significa cada stock, uso con teclado, autoría y fuentes. |
| `repuestos/` | 24 fichas, una por repuesto: identificación, características, existencias y documentación. |

### Tema 3 · Tablas y multimedia

| Página | Descripción |
|---|---|
| `catalogo.html` | Catálogo con tablas de los 24 repuestos (stock actual, reservado, disponible y mínimo), agrupados por familias. |
| `tabla.html` | Tabla de repuestos con un enlace a la ficha de cada uno. |
| `documentacion.html` | Tabla de los 22 documentos técnicos (PDF) y los repuestos a los que corresponden. |
| `galeria.html` | Galería con la fotografía del motor monofásico en tres tamaños (480, 768 y 1920 píxeles de ancho) y su licencia. |
| `galeria-producto.html` | Misma galería con otros datos estructurados. |
| `imagenes/` y `documentos/` | Fotografías, plano del taller y PDF técnicos de los fabricantes. |

### Tema 4 · Formularios

| Página | Descripción |
|---|---|
| `formulario.html` | «Alta de usuario» del taller: nombre, correo, teléfono, fecha de nacimiento, contraseña, número de empleado, web, departamento, turno, áreas de trabajo, observaciones y PDF. Las reglas se comprueban en el navegador. |

## Nota técnica sobre el formulario

GitHub Pages solo sirve páginas estáticas: no ejecuta código de servidor (como PHP, Hypertext Preprocessor). Un formulario con `method="post"` y una dirección de servidor como `action="/procesar"` daría el error 405 (Method Not Allowed, método no permitido) al enviarlo.

Por eso, en esta publicación el formulario usa `method="get"` y ya no tiene `action`. Además, el propio script de la página (JavaScript) detiene el envío y solo muestra el aviso «Los datos son válidos. Esta prueba no guarda el alta.». **El formulario no guarda ningún dato.**

## Cómo verla en mi ordenador

Desde la carpeta del proyecto: `python3 -m http.server 8000` y abrir `http://localhost:8000/` en el navegador. También se puede abrir `index.html` directamente.

## Uso de inteligencia artificial (IA)

He usado un asistente de IA para preparar la publicación (revisar rutas, ordenar la carpeta y redactar este README). Lo explico en [`docs/registre_ia.md`](docs/registre_ia.md).

## Estructura del repositorio

```
index.html            (página de inicio, en la raíz)
catalogo.html  tabla.html  ubicaciones.html  movimientos.html
documentacion.html  ayuda.html  formulario.html
galeria.html  galeria-producto.html
repuestos/            (24 fichas)
imagenes/             (fotografías y plano)
documentos/           (PDF técnicos)
docs/registre_ia.md   (registro de uso de IA)
README.md
```
