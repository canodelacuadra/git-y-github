# 04 · Repositorios remotos y GitHub

> **Objetivo del bloque:** conectar tu repositorio local con GitHub, sincronizar cambios con `push`, `pull` y `fetch`, trabajar con ramas remotas y abrir tu primer *pull request*.

## Índice del bloque

1. [Repositorio local y remoto](#1-repositorio-local-y-remoto)
2. [Crear el repositorio en GitHub](#2-crear-el-repositorio-en-github)
3. [Conectar y publicar: remote y push](#3-conectar-y-publicar-remote-y-push)
4. [clone, fetch, pull y push](#4-clone-fetch-pull-y-push)
5. [Ramas remotas y seguimiento](#5-ramas-remotas-y-seguimiento)
6. [Pull requests y GitHub Flow](#6-pull-requests-y-github-flow)
7. [Publicar con GitHub Pages](#7-publicar-con-github-pages)
8. [Cópialo tú: publica tu landing](#8-cópialo-tú-publica-tu-landing)
9. [GitLab y otras plataformas](#9-gitlab-y-otras-plataformas)
10. [Errores típicos](#10-errores-típicos)
11. [Ejercicios](#11-ejercicios)
12. [Chuleta del bloque](#12-chuleta-del-bloque)

---

## 1. Repositorio local y remoto

Hasta ahora todo tu historial vivía en la carpeta `.git` de tu ordenador: tu **repositorio local**. Un **repositorio remoto** es otra copia del mismo repositorio alojada en un servidor como GitHub.

```mermaid
flowchart LR
    LOCAL["Repositorio local<br/>(tu equipo)"] -->|"git push"| REMOTE["origin<br/>(GitHub)"]
    REMOTE -->|"git fetch"| LOCAL
    REMOTE -->|"git clone"| NUEVO["Nuevo equipo"]
    NUEVO -->|"git push"| REMOTE
```

| Concepto | Qué es |
|---|---|
| **Remoto** | Un repositorio alojado en otro sitio, con el que sincronizas el tuyo |
| **origin** | Nombre convencional del remoto principal (no es una palabra mágica de Git) |
| **`origin/main`** | Referencia local a cómo estaba `main` en `origin` la última vez que hablaste con él |
| **`push`** | Enviar commits locales al remoto |
| **`fetch`** | Descargar novedades del remoto sin tocar tu rama de trabajo |
| **`pull`** | `fetch` + integrar los cambios en tu rama actual (`merge` o `rebase`) |
| **`clone`** | Copiar un repositorio remoto completo a tu equipo |

Un mismo repositorio local puede tener varios remotos (`origin`, `upstream`, etc.), aunque al empezar solo usarás `origin`.

> Idea clave: Git no sincroniza solo. Tú decides cuándo envías (`push`) y cuándo traes (`pull`/`fetch`). `origin/main` no es lo mismo que tu `main` local: puede ir por delante o por detrás.

---

## 2. Crear el repositorio en GitHub

1. Entra en [github.com](https://github.com) e inicia sesión (si no tienes cuenta, créala; es gratuita).
2. Pulsa **`+` → New repository**.
3. Rellena:

| Campo | Valor recomendado |
|---|---|
| **Repository name** | `landing` (sin tildes ni espacios) |
| **Description** | Opcional: «Mi primera landing para el taller de Git» |
| **Public / Private** | `Public` para practicar y poder usar GitHub Pages gratis |
| **Add a README file** | **Desmarcado** si ya tienes repositorio local con commits |
| **Add .gitignore** | `None` (ya crearás el tuyo) |
| **Choose a license** | `None` (opcional) |

4. Pulsa **Create repository**.

GitHub te muestra una página con comandos para enlazar un repositorio existente (`…or push an existing repository from the command line`). Esos son los que usaremos.

> Si marcas «Add a README», el repositorio remoto tendrá un commit que tu repositorio local no tiene, y tu primer `push` será rechazado hasta que integres ese commit. Para empezar, lo más fácil es crear el remoto **vacío**. Si ya lo creaste con README, no pasa nada: el bloque 10 explica cómo salir del paso.

---

## 3. Conectar y publicar: remote y push

Desde la carpeta de tu repositorio local:

```bash
git remote add origin https://github.com/TU-USUARIO/landing.git
git remote -v
```

```text
origin  https://github.com/TU-USUARIO/landing.git (fetch)
origin  https://github.com/TU-USUARIO/landing.git (push)
```

`git remote add` no copia nada todavía: solo guarda la dirección del remoto con el nombre `origin`. Ahora envía tu rama `main`:

```bash
git push -u origin main
```

```text
Enumerating objects: 12, done.
Counting objects: 100% (12/12), done.
...
To https://github.com/TU-USUARIO/landing.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

- La primera vez, **Git Credential Manager** abrirá el navegador para que inicies sesión en GitHub y autorices el acceso. No escribas tu contraseña en la terminal.
- `-u` (abreviatura de `--set-upstream`) enlaza tu `main` local con `origin/main`. A partir de ahí, `git push` y `git pull` sin argumentos ya saben con qué remoto y rama trabajar.
- Si tu rama local se llama `master`, cámbiala antes a `main` con `git branch -M main`.

Otros comandos de remotos:

| Comando | Qué hace |
|---|---|
| `git remote -v` | Lista remotos con sus URLs |
| `git remote rename origin viejo` | Renombra un remoto |
| `git remote set-url origin URL` | Cambia la URL de un remoto existente |
| `git remote remove origin` | Desvincula el remoto (no borra nada en GitHub) |

---

## 4. clone, fetch, pull y push

### `git clone`: traer un repositorio que ya existe

Si el repositorio ya está en GitHub y aún no lo tienes en tu equipo:

```bash
git clone https://github.com/TU-USUARIO/landing.git
cd landing
```

`git clone`:

- Descarga todo el historial y los archivos.
- Crea la carpeta con el nombre del repositorio (puedes indicar otro: `git clone URL mi-carpeta`).
- Configura el remoto `origin` y la rama `main` con seguimiento.
- No hace falta `git init` ni `git remote add` después de clonar.

### `git fetch`: mirar qué hay de nuevo sin tocar tu trabajo

```bash
git fetch
git log --oneline main..origin/main
```

`fetch` descarga los commits nuevos del remoto y actualiza `origin/main`, pero **no cambia tu `main` local ni tus archivos**. Es útil para ver qué ha hecho el resto del equipo antes de integrar.

### `git pull`: traer e integrar

```bash
git pull
# Equivale a: git fetch + git merge origin/main (por defecto)
```

`git pull` descarga los cambios y los integra en tu rama actual. Puede acabar en:

- **Fast-forward**: avanzas tus commits locales hasta los remotos.
- **Merge commit**: si ambos lados tienen commits.
- **Conflicto**: si se ha tocado la misma línea. Se resuelve igual que en el bloque 03.

También existe `git pull --rebase`, que reaplica tus commits locales **encima** de los remotos en lugar de crear un merge commit. Es una preferencia del equipo; para empezar usaremos el comportamiento normal o el que configure tu empresa. No mezcles `rebase` y `merge` sin entender el historial que quieres.

### `git push`: enviar tus commits

```bash
git push
git push origin main
git push -u origin feature-contacto
```

Si el remoto tiene commits que tú no tienes, el `push` se rechaza:

```text
! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/TU-USUARIO/landing.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally.
```

La solución **no** es `--force` (puedes borrar el trabajo de otros). Primero integra:

```bash
git pull
# resolver conflictos si los hay
git push
```

### Diagrama de sincronización

```mermaid
sequenceDiagram
    participant L as Tu equipo
    participant G as GitHub
    participant O as Otro equipo
    L->>G: git push origin main
    G-->>O: nuevos commits disponibles
    O->>G: git pull origin main
    G-->>O: descarga e integra
    O->>O: trabaja y confirma
    O->>G: git push origin main
    L->>G: git fetch origin
    G-->>L: nuevos commits en origin/main
    L->>L: git merge origin/main
    L->>G: git push origin main
```

| Comando | ¿Toca tu working directory? | ¿Modifica tu rama local? | ¿Envía al remoto? |
|---|---|---|---|
| `git clone` | Crea una carpeta nueva | Crea las ramas remotas locales | No |
| `git fetch` | No | No (solo actualiza `origin/...`) | No |
| `git pull` | Sí, al integrar | Sí | No |
| `git push` | No | No | Sí |

> Regla de oro antes de empezar una sesión: `git switch main`, `git pull` y luego crea tu rama. Y antes de subir: `git status` y `git log --oneline origin/main..HEAD` para revisar qué vas a enviar.

---

## 5. Ramas remotas y seguimiento

Cuando subes una rama de funcionalidad, también le creas una rama remota:

```bash
git switch -c feature-contacto
# commits...
git push -u origin feature-contacto
```

| Comando | Qué muestra o hace |
|---|---|
| `git branch -r` | Ramas remotas (`origin/main`, `origin/feature-contacto`…) |
| `git branch -a` | Ramas locales y remotas |
| `git branch -vv` | Ramas locales con su upstream y último commit |
| `git fetch --prune` | Actualiza y borra referencias de ramas remotas que ya no existen |
| `git push origin --delete feature-contacto` | Borra la rama en GitHub |
| `git branch -d feature-contacto` | Borra la rama local (si ya está fusionada) |
| `git switch feature-contacto` | Si no existe en local y hay una sola remota con ese nombre, la crea con seguimiento |

Estado típico de `git branch -vv`:

```text
* main             5c4b3a2 [origin/main] feat: crea página inicial
  feature-contacto 9f8e7d6 [origin/feature-contacto: ahead 1] feat: contacto
```

- `ahead 1`: tienes un commit local que aún no está en el remoto.
- `behind 2`: el remoto tiene dos commits que tú no tienes.
- `ahead 1, behind 2`: las ramas han divergido; toca `pull` e integrar.

Después de fusionar una *pull request* en GitHub, limpia las ramas:

```bash
git switch main
git pull --prune
git branch -d feature-contacto
```

---

## 6. Pull requests y GitHub Flow

Una **pull request (PR)** es una petición para integrar los cambios de una rama en otra (normalmente en `main`). En GitHub se usa para:

- Ver los cambios (*Files changed*).
- Comentar y pedir mejoras (*Conversation*, *Review*).
- Ejecutar pruebas automáticas (*Checks*).
- Fusionar con un botón cuando el equipo da el visto bueno.

### GitHub Flow paso a paso

1. Parte de `main` actualizado: `git switch main` y `git pull`.
2. Crea una rama descriptiva: `git switch -c feature-contacto`.
3. Trabaja y haz commits pequeños.
4. Sube la rama: `git push -u origin feature-contacto`.
5. En GitHub pulsa **Compare & pull request**: escribe título y descripción, asigna revisores si hay.
6. Atiende los comentarios: haces más commits en la misma rama y `git push`.
7. Fusiona la PR (**Merge pull request**, **Squash and merge** o **Rebase and merge**).
8. Borra la rama remota y actualiza tu repositorio local:

```bash
git switch main
git pull --prune
git branch -d feature-contacto
```

### Cómo queda el historial

Si eliges **Create a merge commit**, el historial resultante se dibuja así:

```mermaid
gitGraph
    commit id: "feat: estructura"
    commit id: "docs: README"
    branch feature-contacto
    commit id: "feat: formulario"
    commit id: "fix: estilos"
    checkout main
    commit id: "chore: configura Pages"
    merge feature-contacto id: "merge: PR 4 contacto" tag: "v0.3"
```

### Opciones de fusión en GitHub

| Opción | Qué hace con los commits de la rama | Cómo se ve en `gitGraph` |
|---|---|---|
| **Create a merge commit** | Conserva los commits y crea un commit de merge con dos padres | `branch` + commits + `merge`, como en el diagrama |
| **Squash and merge** | Junta todos los commits de la rama en **uno solo** sobre `main` | Un único `commit` en `main` con el resumen |
| **Rebase and merge** | Reaplica los commits uno a uno sobre `main`, sin commit de merge | Una línea recta de commits; `gitGraph` no dibuja el *rebase*, solo el resultado final |

> `gitGraph` no puede mostrar la revisión ni los comentarios de la PR: documenta el **resultado** en el historial. Para el proceso, usa una lista de pasos o un `sequenceDiagram`.

### Proteger `main`

En un equipo real, `main` suele estar protegida: no se puede hacer `push` directo y solo se integra mediante PR aprobadas y con pruebas en verde. En tus prácticas puedes simularlo trabajando siempre en ramas y abriendo PR, aunque `main` no esté protegida.

---

## 7. Publicar con GitHub Pages

GitHub Pages sirve archivos estáticos (HTML, CSS, JavaScript, imágenes) de un repositorio como sitio web gratuito. No ejecuta PHP, Node ni Python en el servidor: es hosting estático.

Pasos con un repositorio público:

1. Comprueba que `index.html` está en la raíz del repositorio (o en la carpeta que elijas como fuente).
2. En GitHub, entra en **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**.
4. Selecciona la rama `main` y la carpeta `/ (root)`. Pulsa **Save**.
5. Espera 1–3 minutos (a veces más la primera vez). La URL aparecerá en esa misma página:

```text
https://TU-USUARIO.github.io/landing/
```

| Dato | Valor |
|---|---|
| URL del proyecto | `https://TU-USUARIO.github.io/NOMBRE-REPO/` |
| URL si el repo se llama `TU-USUARIO.github.io` | `https://TU-USUARIO.github.io/` |
| Rama y carpeta | `main` / `(root)` en este curso |
| Cómo se actualiza | `git push` a `main`: Pages vuelve a publicar solo |
| ¿Backend? | No: solo archivos estáticos |

Si la URL da **404**, revisa: que el repo sea público, que `index.html` esté en la raíz, que Pages esté en `main / (root)`, que hayas esperado lo suficiente y que la URL tenga el nombre exacto del repositorio.

---

## 8. Cópialo tú: publica tu landing

Requisitos: repositorio local `landing` con al menos un commit y un repositorio vacío `landing` creado en tu GitHub.

```bash
cd ~/Desktop/landing
git status
git remote add origin https://github.com/TU-USUARIO/landing.git
git remote -v
git push -u origin main
```

Abre la página del repositorio en GitHub y comprueba que aparecen tus archivos y commits. Después crea una rama y sube una mejora:

```bash
git switch -c feature-contacto
# crear contacto.html y enlazarlo desde index.html
git add contacto.html index.html
git commit -m "feat: añade página de contacto"
git push -u origin feature-contacto
```

En GitHub:

1. Abre la pestaña **Pull requests** y pulsa **New pull request** (o el aviso **Compare & pull request**).
2. Base: `main`. Compare: `feature-contacto`.
3. Título: `feat: añade página de contacto`. Descripción: qué cambia y cómo probarlo.
4. Pulsa **Create pull request**, revisa **Files changed** y después **Merge pull request → Confirm merge** con **Create a merge commit**.
5. Acepta borrar la rama remota cuando GitHub lo ofrezca.

De vuelta en tu terminal:

```bash
git switch main
git pull --prune
git branch -d feature-contacto
git log --oneline --graph --decorate --all
```

El historial debe mostrar la bifurcación y el commit de merge. Activa **Settings → Pages** y publica tu `main`. Cuando la URL funcione, pega el enlace en el README del repositorio.

Diagrama de lo que deberías haber construido:

```mermaid
gitGraph
    commit id: "feat: crea landing"
    commit id: "docs: README"
    branch feature-contacto
    commit id: "feat: añade contacto"
    checkout main
    commit id: "chore: enlaza Pages"
    merge feature-contacto id: "merge: PR de contacto"
```

> En tu historial real los ids y el orden exacto pueden variar según los commits que hicieras. Lo importante es que se vean dos ramas, el commit de merge y que `origin/main` y `main` coincidan (`git status` dirá `Your branch is up to date with 'origin/main'`).

---

## 9. GitLab y otras plataformas

Los conceptos son los mismos; cambian algunos nombres:

| Concepto | GitHub | GitLab |
|---|---|---|
| Repositorio | Repository | Project |
| Petición de integración | Pull request (PR) | Merge request (MR) |
| CI/CD integrado | GitHub Actions | GitLab CI/CD |
| Web estática | GitHub Pages | GitLab Pages |
| Remoto por defecto | `origin` | `origin` |
| Comando para subir | `git push -u origin main` | `git push -u origin main` |

Bitbucket y Codeberg funcionan de forma parecida. Lo que aprendas de Git y del flujo con ramas y PR/MR se traslada directamente; solo consulta la documentación de la plataforma para la interfaz y la autenticación.

---

## 10. Errores típicos

| # | Error | Mensaje o síntoma | Solución |
|---|---|---|---|
| 1 | `remote origin already exists` | Ya habías añadido un remoto con ese nombre | `git remote -v`; si la URL es incorrecta, `git remote set-url origin URL_CORRECTA`; si sobra, `git remote remove origin` |
| 2 | `src refspec main does not match any` | No hay commits o la rama no se llama `main` | Comprueba `git branch` y `git log`; haz tu primer commit o renombra la rama con `git branch -M main` |
| 3 | `Authentication failed` / `Support for password authentication was removed` | GitHub ya no acepta contraseña normal | Usa Git Credential Manager (navegador) o un token PAT; revisa que el remoto sea HTTPS correcto o SSH con clave configurada |
| 4 | `Updates were rejected because the remote contains work that you do not have locally` | El remoto tiene commits que tú no tienes | `git pull` (integrar y resolver conflictos) y después `git push`; **nunca** `--force` en ramas compartidas |
| 5 | `fatal: refusing to merge unrelated histories` | Creaste el repo remoto con README/licencia y el local tiene commits propios sin ancestro común | Lo más limpio al empezar: crea el remoto vacío o clona el remoto y copia tus archivos. Si ya pasó: `git pull origin main --allow-unrelated-histories`, resuelve el conflicto y `git push` |
| 6 | `The current branch feature-contacto has no upstream branch` | La rama aún no está enlazada con el remoto | `git push -u origin feature-contacto` y después `git push` |
| 7 | `error: remote origin already exists` tras equivocarte de URL | El remoto apunta a otro sitio | `git remote set-url origin https://github.com/TU-USUARIO/landing.git` |
| 8 | `git pull` se niega por cambios locales | `Your local changes ... would be overwritten` | Confirma con `git commit` o guarda con `git stash`; luego `git pull` y recupera con `git stash pop` |
| 9 | Subir un `.env` con contraseñas o un token | Queda en el historial de GitHub aunque lo borres después | Revoca la credencial inmediatamente; para limpiar el historial usa herramientas como `git filter-repo` o BFG, y avisa al equipo |
| 10 | `git push --force` para «arreglar» un rechazo | Se borran commits de compañeros | Prohibido en `main` y ramas compartidas; integra con `pull`. Solo en una rama propia tras `rebase`: `--force-with-lease` |
| 11 | Editar archivos directamente en la web de GitHub | El repositorio local se queda atrás y el siguiente `push` se rechaza | Antes de trabajar: `git pull`; evita editar en web si trabajas en local |
| 12 | Confundir Pages con un servidor completo | El formulario PHP no envía correos en GitHub Pages | Pages solo sirve archivos estáticos (HTML, CSS, JS) |

---

## 11. Ejercicios

### Ejercicio 1 · Publica un repositorio nuevo

Tienes un repositorio local `recetas` con un commit en `main` y acabas de crear en GitHub el repositorio vacío `recetas`. Escribe los comandos para:

1. Añadir el remoto `origin`.
2. Comprobar que la URL es correcta.
3. Subir `main` y dejar configurado el seguimiento.
4. Comprobar el estado de la rama.

<details>
<summary>Ver solución</summary>

```bash
cd ~/Desktop/recetas
git remote add origin https://github.com/TU-USUARIO/recetas.git
git remote -v
git push -u origin main
git status
```

`git status` debe decir `Your branch is up to date with 'origin/main'`.

</details>

### Ejercicio 2 · ¿fetch, pull o push?

Elige el comando adecuado:

1. Quieres ver si el equipo ha subido commits nuevos, pero sin tocar tu carpeta de trabajo.
2. Quieres enviar tus dos commits locales a GitHub.
3. Quieres descargar e integrar los cambios de GitHub en tu `main`.
4. Eres nueva en el equipo y necesitas una copia completa del proyecto.
5. Quieres borrar de tus referencias locales las ramas remotas que ya no existen.

<details>
<summary>Ver solución</summary>

1. `git fetch` (y `git log --oneline main..origin/main` para mirar).
2. `git push`.
3. `git pull` (desde `main`).
4. `git clone URL`.
5. `git fetch --prune` (o `git remote prune origin`).

</details>

### Ejercicio 3 · Interpreta el diagrama de secuencia

Observa el diagrama de la sección 4 y responde:

1. ¿Quién envía primero commits a GitHub, «Tu equipo» u «Otro equipo»?
2. Cuando «Tu equipo» ejecuta `git fetch origin`, ¿sus archivos cambian? ¿Y su rama `main` local?
3. ¿Qué tiene que hacer «Tu equipo» después de `fetch` antes de poder hacer `push`?
4. Si «Otro equipo» hubiera hecho `push` sin hacer antes `pull`, ¿qué habría pasado?

<details>
<summary>Ver solución</summary>

1. «Tu equipo» hace el primer `git push origin main`.
2. No. `fetch` solo actualiza la referencia `origin/main` y descarga objetos; no toca el directorio de trabajo ni la rama `main` local.
3. Integrar los commits descargados en su `main` local con `git merge origin/main` (o `git pull`, que hace fetch + integrate).
4. Su `push` habría sido rechazado (`rejected ... fetch first`), porque el remoto tendría commits que su rama local no contenía.

</details>

### Ejercicio 4 · Interpreta el `gitGraph` de una pull request

```mermaid
gitGraph
    commit id: "feat: inicio"
    commit id: "docs: README"
    branch feature-carrito
    commit id: "feat: añade carrito"
    commit id: "test: total"
    checkout main
    commit id: "fix: enlace roto"
    merge feature-carrito id: "merge: PR 7 carrito" tag: "v0.4"
```

Responde:

1. ¿Esta historia es compatible con un merge fast-forward? ¿Por qué?
2. ¿Qué commit de `main` hizo que el merge dejara de ser fast-forward?
3. Si en GitHub se hubiera elegido **Squash and merge**, ¿cuántos commits nuevos tendría `main` después de la PR y cómo sería el diagrama?
4. ¿Qué etiqueta tiene la versión fusionada?

<details>
<summary>Ver solución</summary>

1. No: `main` y `feature-carrito` divergieron. `main` tiene «fix: enlace roto» y la rama tiene dos commits propios. Además hay un commit de merge explícito.
2. `fix: enlace roto`.
3. Tendría **un solo commit nuevo** en `main` (un squash de «feat: añade carrito» y «test: total»), sin bifurcación ni commit de merge. El `gitGraph` sería una línea recta con ese commit después de «fix: enlace roto», y la etiqueta podría ponerse en él.
4. `v0.4`.

</details>

### Ejercicio 5 · Limpia después de fusionar una PR

Has fusionado la PR de `feature-oferta` en GitHub usando **Create a merge commit** y has borrado la rama remota desde la web. Escribe los comandos para actualizar tu `main`, borrar la rama local y comprobar que no queda ninguna referencia remota obsoleta.

<details>
<summary>Ver solución</summary>

```bash
git switch main
git pull --prune
git branch -d feature-oferta
git branch -a
git log --oneline --graph --decorate --all
```

`git pull --prune` actualiza `main` y elimina las referencias remotas de ramas borradas. `git branch -d` borra la rama local fusionada.

</details>

### Ejercicio 6 · Corrige los errores

Un alumno hace:

```bash
git init -b main
# crea index.html y hace commit
# crea en GitHub el repo "mi-web" marcando "Add a README file"
git remote add origin https://github.com/alumno/mi-web.git
git push -u origin main
```

Y obtiene un rechazo. Después escribe `git push --force` «para que funcione».

1. ¿Por qué fue rechazado el primer `push`?
2. ¿Por qué `--force` es mala idea aquí?
3. ¿Qué debería haber hecho desde el principio?
4. ¿Cómo puede arreglarlo ahora sin perder el README remoto?

<details>
<summary>Ver solución</summary>

1. Porque el repositorio remoto tiene el commit del README que no existe en el historial local; los historiales no están relacionados y el `push` no es fast-forward.
2. Porque `--force` reescribe el remoto y puede borrar commits que otros (aquí el README) ya tienen; en un equipo puede destruir trabajo ajeno.
3. Haber creado el repositorio remoto **vacío**, sin README, o haber clonado primero el remoto y copiado sus archivos dentro.
4. Integrar el historial remoto antes de subir:

```bash
git pull origin main --allow-unrelated-histories
# resolver el conflicto del README si lo hay
git add README.md
git commit -m "merge: integra README del remoto"
git push -u origin main
```

</details>

### Ejercicio 7 · Dibuja el historial tras una PR

Dibuja el `gitGraph` final de esta historia:

- `main` tiene dos commits: «Inicio» y «Estructura».
- Se crea `feature-oferta` desde `main` con dos commits: «feat: oferta» y «fix: caducidad».
- En `main` se hace «docs: guía».
- Se fusiona la PR con **Create a merge commit**, con id `"merge: PR 8 oferta"` y etiqueta `v0.5`.

<details>
<summary>Ver solución</summary>

```mermaid
gitGraph
    commit id: "Inicio"
    commit id: "Estructura"
    branch feature-oferta
    commit id: "feat: oferta"
    commit id: "fix: caducidad"
    checkout main
    commit id: "docs: guía"
    merge feature-oferta id: "merge: PR 8 oferta" tag: "v0.5"
```

</details>

---

## 12. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Añadir remoto | `git remote add origin https://github.com/USUARIO/repo.git` |
| Ver remotos | `git remote -v` |
| Cambiar URL del remoto | `git remote set-url origin URL` |
| Quitar remoto | `git remote remove origin` |
| Primer push con seguimiento | `git push -u origin main` |
| Subir una rama nueva | `git push -u origin feature-x` |
| Subir commits | `git push` |
| Descargar sin integrar | `git fetch` (o `git fetch --prune`) |
| Descargar e integrar | `git pull` (o `git pull --prune`) |
| Clonar repositorio | `git clone URL` |
| Ver ramas locales y remotas | `git branch -vv` / `git branch -a` |
| Borrar rama remota | `git push origin --delete feature-x` |
| Borrar rama local fusionada | `git branch -d feature-x` |
| Ver qué commits locales faltan por subir | `git log --oneline origin/main..HEAD` |
| Publicar web estática | Settings → Pages → Deploy from a branch → `main` / `(root)` |
| Patrón de colaboración | Rama → commits → push → PR → merge → pull y limpiar |
| Mermaid de una PR fusionada | `branch` + commits + `checkout main` + `merge ... tag: "vX"` |

> Siguiente bloque: cuando algo sale mal, Git tiene herramientas para casi todo. Aprenderás a deshacer sin miedo y sin destruir el historial compartido.
