# Registro de uso de inteligencia artificial (IA)

**Autor:** Joan Josep Beltrán Vercher · **Práctica:** 4.2 · Publicación con GitHub y GitHub Pages
**Itinerario seguido:** B (prompts en GitHub Copilot, en Visual Studio Code). Este registro es obligatorio en el itinerario B.

## 1. Qué ayuda de IA he usado

- **GitHub Copilot Chat** en VS Code, en modo *Ask* (solo pregunta y respuesta, sin que la IA modifique ficheros). Le pasé los prompts del PDF de la práctica, en valenciano. Ejecuté yo cada comando en la terminal, después de comprobarlo.
- **Un asistente de IA aparte** que me guió paso a paso. Lo usé para preparar la carpeta y revisar las respuestas de Copilot:
  - Copiar la web de mi entrega 4.1, quitando solo `formulario_demo.html` y el enlace al vídeo.
  - Cambiar los dos formularios (`formulario.html` y `drafts/formulario_v1.html`) de `method="post" action="/procesar"` a `method="get"`, para evitar el error 405 en GitHub Pages.
  - Poner en minúsculas los nombres de 19 PDF de `documentos/` y de 3 ficheros `docs/uso_ia_*.md`, con los enlaces actualizados.
  - Comprobar con un script todas las rutas en local (36 páginas, 645 referencias, 0 errores) y en la web publicada (77 direcciones, todas correctas).

Aparte de esos cambios, no se ha modificado el contenido de mis páginas.

## 2. Prompts usados en GitHub Copilot

| N.º | Qué pedí | Qué respondió o propuso Copilot | Qué comprobé yo antes de usarlo |
|---|---|---|---|
| 1 | Prompt 1 del PDF, auditoría previa: revisar con `@workspace` si hay `index.html` en la raíz, rutas absolutas, o nombres con espacios o mayúsculas. Sin modificar nada. | Una lista de comprobación: hay `index.html` en la raíz, no hay rutas absolutas ni nombres con espacios, y solo tienen mayúsculas `README.md` y `LEEME.md`, que son documentos y ninguna página los enlaza. No modificó nada. | Contrasté la lista con una revisión automática de todas las rutas (645 referencias, 0 errores). Coincidía. `README.md` se queda en mayúsculas porque así lo pide el PDF. |
| 2 | Prompt 2 del PDF: inicializar el repositorio local en la rama `main`, añadir todos los ficheros y hacer el primer commit con el mensaje «Versió inicial temes 2 a 4». | `git init -b main`, `git add --all` y `git commit -m 'Versió inicial temes 2 a 4'`, con la explicación de cada uno. | Comparé con los pasos del PDF (`git init` + `git branch -M main` + `git add .` + `git commit`). `git init -b main` hace los dos primeros en uno, y `git add --all` desde la raíz equivale a `git add .`. No había `push` ni `--force`. Después, `git log --oneline` mostró `7508e99 (HEAD -> main) Versió inicial temes 2 a 4`. |
| 3 | Prompt 3 del PDF: vincular el repositorio local con el remoto vacío `https://github.com/jjbv00-glitch/practica-4-2-lmsgi.git`, llamado `origin`, y subir `main`. | `git remote add origin https://github.com/jjbv00-glitch/practica-4-2-lmsgi.git` y `git push -u origin main`. | Eran los mismos comandos del PDF y la URL era la de mi repositorio. Tras el push, recargué GitHub y estaban todos los ficheros, con el commit asociado a mi cuenta. |
| 4 | Prompt 4 del PDF, adaptado a lo que cambié de verdad: «He modificat README.md i index.html. Revisa els canvis pendents (git diff / git status), redacta un missatge de commit… i dona'm els comandos per a sincronitzar». | Primero avisó de que **no podía consultar el estado real del repositorio**: no veía el `git diff` ni el `git status`. Me pidió ejecutar `git status` y `git diff -- README.md index.html` y revisar los cambios antes de `git add README.md index.html`. | No me fié a ciegas: ejecuté yo `git status` y `git diff` para ver qué había cambiado antes de preparar el commit. Solo estaban modificados esos dos ficheros. Copilot propuso `git add README.md index.html`, `git diff --cached --check`, `git commit -m "Actualitza el README i la pàgina d'inici"` y `git push origin main`. Usé sus comandos, pero cambié el mensaje por uno más descriptivo: «Afegeix l'enllaç de GitHub Pages al README i actualitza el peu d'index.html». El commit `610caad` subió bien (`7508e99..610caad main -> main`), *Actions* mostró «pages build and deployment» en verde y la web publicada ya tenía el pie nuevo. |

## 3. Comandos que me sugirió Copilot

| Comando | Qué hace (con mis palabras) | Cómo lo comprobé |
|---|---|---|
| `git init -b main` | Crea la carpeta oculta `.git` (el repositorio local) y llama `main` a la rama. | Lo comparé con `git init` + `git branch -M main` del PDF. |
| `git add --all` | Pasa todos los ficheros del directorio de trabajo al área de preparación (staging). | Desde la raíz equivale a `git add .`. |
| `git commit -m 'Versió inicial temes 2 a 4'` | Guarda una «foto» de lo que hay en staging en el repositorio local, con un mensaje. | `git log --oneline` mostró el commit en `main`. |
| `git remote add origin URL` | Le dice al repositorio local dónde está el remoto en GitHub y lo llama `origin`. | La URL coincidía con la de mi repositorio. |
| `git push -u origin main` | Sube los commits de `main` a GitHub y deja enlazadas la rama local y la remota. | Recargué la página de GitHub y estaban los ficheros. |
| `git status` / `git diff` | `status` dice qué ficheros han cambiado o están en staging; `diff` enseña línea a línea qué ha cambiado. | Los usé para revisar el segundo commit antes de hacerlo. |
| `git add README.md index.html` | Pasa a staging solo esos dos ficheros, no todo. | Comprobé antes con `git status` que eran los únicos modificados. |
| `git diff --cached --check` | Revisa lo que está en staging y avisa si hay espacios sobrantes o marcas de conflicto. | No mostró nada, así que estaba limpio. |
| `git commit -m "…"` | Crea el segundo commit en el repositorio local. | Salió `[main 610caad]` con 2 ficheros cambiados. |
| `git push origin main` | Sube el commit nuevo a la rama `main` de GitHub. | Salió `7508e99..610caad main -> main`, y después comprobé *Actions* y la web. |

## 4. Qué he hecho yo

- Quité el modo restringido de VS Code y configuré mi identidad en Git (`user.name` y `user.email`).
- Ejecuté yo cada comando en la terminal, después de comprobarlo.
- Creé el repositorio público `practica-4-2-lmsgi` en GitHub, sin README, sin `.gitignore` y sin licencia, para evitar conflictos con mi carpeta local.
- Activé GitHub Pages en *Settings > Pages*, con la rama `main` y la carpeta `/ (root)`. La web está en https://jjbv00-glitch.github.io/practica-4-2-lmsgi/ con HTTPS (certificado de Let's Encrypt).
- Para el segundo commit de prueba, cambié a mano el `README.md` (el enlace real a GitHub Pages) y añadí en el pie de `index.html` la fecha de actualización y el enlace al repositorio.
- Cambié el mensaje de commit que propuso Copilot por uno que dice exactamente qué cambia.
- Los avisos `LF will be replaced by CRLF` solo indican que Windows guarda los finales de línea de otra forma; no son errores.
- Comprobé el despliegue en la pestaña *Actions* (dos despliegues en verde) y en la web pública, recargando con Ctrl+F5.

## 5. Informe de cierre de la conversación

Ejecuté en Copilot, en el mismo chat, el prompt de cierre del anuncio del 31/10 («Actúa como un analista educativo…»). Esta es su respuesta, copiada sin cambios:

> - **Interaccions:** 4 parells de pregunta-resposta comptant aquesta petició; 3 abans de l'informe.
> - **Complexitat dels prompts: 3/10.** Les peticions són directes i concretes, amb context del projecte; només l'última especifica un rol i una estructura de resposta.
> - **Nivell d'iteració:** Progressiu i lineal. La conversa avança per etapes del flux Git —inicialitzar, vincular amb GitHub i sincronitzar canvis—, sense correccions explícites.
> - **Pensament crític: 5/10.** Mostres iniciativa en avançar el projecte i demanar orientació per a cada pas, però no hi ha gaire qüestionament o revisió de les propostes.
> - **Productivitat global: 7/10.** La interacció t'ha proporcionat una seqüència pràctica de comandos Git, tot i que no podem confirmar si els has executats ni revisar els canvis reals.

**Mi comentario:** Copilot solo ve lo que se escribe en su chat. Por eso cuenta 3 turnos antes del informe y no ve las comprobaciones que hice fuera de él: `git log`, `git status` y `git diff`, el cambio del mensaje de commit y la revisión de *Actions* y de la web. Están anotadas en las secciones 2 a 4.
