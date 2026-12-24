# Prueba teórica · Git y GitHub con gitGraph

| Campo | Detalle |
|---|---|
| **Módulo** | IFCD0210 · Control de versiones con Git y documentación con Mermaid |
| **Alumno/a** | ________________________________________ |
| **Grupo** | __________ |
| **Fecha** | ____ / ____ / 2026 |
| **Duración** | 60 minutos |
| **Puntuación total** | 10 puntos |
| **Material permitido** | Bolígrafo. Consulta de las chuletas 07 y 08 solo si el profesorado lo indica |

> Lee todas las preguntas antes de empezar. Responde con claridad y, en los ejercicios de comandos, escribe el comando completo. Puedes usar diagramas o esquemas si te ayudan a explicarte.

---

## Bloque I · Preguntas tipo test (3 puntos)

**20 preguntas × 0,15 puntos.** Marca **una sola** opción por pregunta. Las respuestas incorrectas no restan.

**1.** ¿Qué es Git?

- a) Una plataforma web para alojar repositorios.
- b) Un sistema de control de versiones distribuido.
- c) Un editor de código integrado en la terminal.

**2.** ¿Cuál de estas afirmaciones es correcta?

- a) Git es una herramienta local y GitHub es una plataforma que aloja repositorios Git.
- b) Git y GitHub son exactamente lo mismo.
- c) GitHub sirve para programar y Git solo para publicar páginas web.

**3.** ¿Cuál es el orden correcto del ciclo básico de trabajo?

- a) `git commit` → `git add` → editar
- b) Editar → `git commit` → `git add`
- c) Editar → `git add` → `git commit`

**4.** ¿Qué hace `git add archivo.txt`?

- a) Guarda el archivo en el historial local.
- b) Sube el archivo a GitHub.
- c) Prepara el archivo para el próximo commit.

**5.** ¿Qué comando inicializa un repositorio con la rama inicial llamada `main`?

- a) `git start main`
- b) `git init -b main`
- c) `git clone main`

**6.** ¿Para qué sirve `.gitignore`?

- a) Para borrar archivos del disco.
- b) Para ocultar commits a otros usuarios.
- c) Para indicar archivos que Git no debe seguir ni añadir al staging.

**7.** ¿Qué comando muestra los cambios que ya están preparados para el próximo commit?

- a) `git diff`
- b) `git diff --staged`
- c) `git log --staged`

**8.** ¿Qué efecto tiene `git switch -c feature-login`?

- a) Solo crea la rama `feature-login`, sin cambiar a ella.
- b) Crea la rama `feature-login` y cambia a ella.
- c) Cambia a una rama existente llamada `feature-login`.

**9.** En Mermaid `gitGraph`, ¿qué hace `branch develop`?

- a) Crea la rama `develop` y cambia a ella.
- b) Solo crea la rama `develop`, sin cambiar la rama actual.
- c) Fusiona `develop` en `main`.

**10.** En Git, un merge **fast-forward** ocurre cuando…

- a) Siempre se crea un commit de merge con dos padres.
- b) La rama destino no tiene commits nuevos y simplemente avanza hasta la rama fusionada.
- c) Hay un conflicto obligatorio en `index.html`.

**11.** ¿Cuál es la opción más segura para deshacer un commit que ya está publicado en `origin/main`?

- a) `git reset --hard HEAD~1` y después `git push --force`.
- b) `git revert HASH` y después `git push`.
- c) `git commit --amend` y después `git push`.

**12.** ¿Qué hace `git reset --hard HEAD~1`?

- a) Mueve la rama actual un commit hacia atrás y descarta los cambios de ese commit en el índice y en el directorio de trabajo.
- b) Deshace el último commit conservando los cambios preparados para un nuevo commit.
- c) Crea un commit nuevo que deshace los cambios del último commit.

**13.** ¿Qué hace `git push -u origin feature-contacto`?

- a) Sube todas las etiquetas del repositorio.
- b) Crea la rama `feature-contacto` en local, sin subir nada.
- c) Sube la rama `feature-contacto` y la enlaza con `origin` como upstream.

**14.** ¿Qué hace `git fetch`?

- a) Descarga las novedades del remoto sin modificar tu rama local ni tu directorio de trabajo.
- b) Descarga las novedades y las integra automáticamente en tu rama actual.
- c) Envía tus commits al repositorio remoto.

**15.** ¿Qué hace `git cherry-pick HASH`?

- a) Borra el commit indicado de la rama donde estaba.
- b) Copia el commit indicado a la rama actual creando un commit nuevo.
- c) Fusiona toda la rama que contiene ese commit.

**16.** En Mermaid `gitGraph`, la instrucción `merge feature-x`…

- a) Dibuja una flecha sin commit.
- b) Fusiona la rama actual en `feature-x`.
- c) Representa un commit de merge en la rama actual.

**17.** Tu `main` local está dos commits por detrás de `origin/main` y no tienes commits locales. ¿Qué haces antes de seguir trabajando?

- a) `git push --force`.
- b) `git pull` para integrar los commits remotos.
- c) Borrar la carpeta `.git`.

**18.** Después de crear una etiqueta anotada `v1.0.0`, ¿qué comando la sube a GitHub?

- a) `git push origin v1.0.0`
- b) `git push` a secas, porque las etiquetas se suben siempre solas.
- c) `git tag --push origin`

**19.** En GitHub, ¿qué opción de fusión de una Pull Request reúne todos los commits de la rama en un solo commit sobre `main`?

- a) Create a merge commit
- b) Squash and merge
- c) Rebase and merge

**20.** GitHub Pages…

- a) Ejecuta PHP y Node.js en el servidor.
- b) Solo funciona con repositorios privados.
- c) Sirve archivos estáticos como HTML, CSS y JavaScript.

---

## Bloque II · Preguntas cortas (2 puntos)

**4 preguntas × 0,5 puntos.** Responde de forma breve pero completa.

**1.** Explica la diferencia entre Git y GitHub.

**2.** ¿Qué diferencia hay entre `git fetch` y `git pull`?

**3.** ¿Por qué es peligroso usar `git reset --hard` en una rama compartida? ¿Qué alternativa existe para deshacer un commit ya publicado?

**4.** Explica dos cosas que `gitGraph` no puede representar y cómo las documentarías.

---

## Bloque III · Diagramas gitGraph (3 puntos)

### Ejercicio 1 · Interpreta el diagrama (1,5 puntos)

Observa este diagrama:

```mermaid
gitGraph
    commit id: "feat: inicio" tag: "v0.1.0"
    branch feature-contacto
    commit id: "feat: formulario" type: HIGHLIGHT
    commit id: "fix: validación"
    checkout main
    commit id: "docs: README"
    merge feature-contacto id: "merge: PR 2" tag: "v0.2.0"
    branch fix-precio
    commit id: "fix: precio"
    checkout main
    merge fix-precio id: "merge: PR 3" tag: "v0.2.1"
```

Responde (0,3 puntos cada apartado):

a) ¿Cuántos commits hay en total, incluidos los commits de merge?  
b) ¿En qué rama están «feat: formulario» y «fix: validación»? ¿Y «docs: README»?  
c) ¿Por qué el merge de `feature-contacto` no puede ser un fast-forward?  
d) Enumera las etiquetas que aparecen y di a qué commit apunta cada una.  
e) Escribe la secuencia de comandos Git aproximada que habría producido la rama `feature-contacto`, su fusión con `--no-ff` y la etiqueta `v0.2.0` (no hace falta incluir la rama `fix-precio`).

### Ejercicio 2 · Dibuja el diagrama (1,5 puntos)

Un repositorio ejecuta esta secuencia (los archivos existen y los commits tienen contenido):

```bash
git init -b main
# crear index.html
git add . && git commit -m "feat: inicio"

git switch -c feature-login
git add . && git commit -m "feat: login"
git add . && git commit -m "fix: login"

git switch main
git add . && git commit -m "docs: README"
git merge --no-ff feature-login -m "merge: integra login"
git tag -a v1.0.0 -m "Versión 1.0.0"

git switch -c fix-error
git add . && git commit -m "fix: error"

git switch main
git merge --no-ff fix-error -m "merge: corrige error"
git tag -a v1.0.1 -m "Versión 1.0.1"
```

a) Dibuja el diagrama `gitGraph` equivalente, con ramas, `checkout`, commits, merges y etiquetas (1 punto).  
b) ¿Cuántos commits hay en total, incluidos los merges? (0,25 puntos)  
c) ¿En qué commit está cada etiqueta? (0,25 puntos)

---

## Bloque IV · Caso práctico escrito (2 puntos)

Lee la situación y responde:

Un alumno tiene un repositorio local llamado `tienda` con dos commits en `main`. Crea en GitHub el repositorio `tienda` marcando la opción **Add a README file** y después ejecuta:

```bash
git remote add origin https://github.com/alumno/tienda.git
git push -u origin main
```

Git rechaza el push con el mensaje `Updates were rejected because the remote contains work that you do not have locally`. El alumno propone ejecutar `git push --force`.

a) ¿Por qué fue rechazado el primer `push`? (0,5 puntos)  
b) ¿Por qué `--force` es peligroso en este caso y qué debería haber hecho desde el principio? (0,5 puntos)  
c) Escribe la secuencia de comandos para integrar el README remoto sin perderlo y publicar el historial (0,5 puntos).  
d) Más tarde, al fusionar la rama `feature-ofertas` en `main`, hay un conflicto en `index.html`. Escribe los pasos y comandos desde que aparecen los marcadores de conflicto hasta completar el merge, y el comando para abortarlo antes de confirmar (0,5 puntos).

---

**Fin de la prueba.** Revisa que has respondido a todos los apartados y que has marcado una sola opción en cada pregunta tipo test.
