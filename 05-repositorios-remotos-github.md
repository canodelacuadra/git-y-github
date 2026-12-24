# 05 · Repositorios remotos y GitHub

> **Qué vas a aprender:** conectar tu repositorio local con GitHub, sincronizar cambios con `push`, `pull` y `fetch`, trabajar con ramas remotas, abrir una *pull request* y publicar una web estática con GitHub Pages.

## Índice

1. [Repositorio local y remoto](#1-repositorio-local-y-remoto)
2. [Crear el repositorio en GitHub](#2-crear-el-repositorio-en-github)
3. [Conectar y publicar: remote y push](#3-conectar-y-publicar-remote-y-push)
4. [clone, fetch, pull y push](#4-clone-fetch-pull-y-push)
5. [Ramas remotas y seguimiento](#5-ramas-remotas-y-seguimiento)
6. [Pull requests y GitHub Flow](#6-pull-requests-y-github-flow)
7. [Publicar con GitHub Pages](#7-publicar-con-github-pages)
8. [Cópialo tú: publica tu landing](#8-cópialo-tú-publica-tu-landing)
9. [GitLab y otras plataformas](#9-gitlab-y-otras-plataformas)
10. [Problemas frecuentes](#10-problemas-frecuentes)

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
| **Description** | Opcional: «Mi primera landing para practicar con Git» |
| **Public / Private** | `Public` para practicar y poder usar GitHub Pages gratis |
| **Add a README file** | **Desmarcado** si ya tienes repositorio local con commits |
| **Add .gitignore** | `None` (ya crearás el tuyo) |
| **Choose a license** | `None` (opcional) |

4. Pulsa **Create repository**.

GitHub te muestra una página con comandos para enlazar un repositorio existente (`…or push an existing repository from the command line`). Esos son los que usaremos.

> Si marcas «Add a README», el repositorio remoto tendrá un commit que tu repositorio local no tiene, y tu primer `push` será rechazado hasta que integres ese commit. Para empezar, lo más fácil es crear el remoto **vacío**. Si ya lo creaste con README, no pasa nada: la sección 10, «Problemas frecuentes», explica cómo salir del paso.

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
- **Conflicto**: si se ha tocado la misma línea. Se resuelve igual que en el bloque 04.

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

### Opciones de fusión en GitHub

| Opción | Qué hace con los commits de la rama |
|---|---|
| **Create a merge commit** | Conserva los commits de la rama y crea un commit de merge con dos padres en `main` |
| **Squash and merge** | Junta todos los commits de la rama en **uno solo** sobre `main`; el historial queda lineal |
| **Rebase and merge** | Reaplica los commits uno a uno sobre `main`, en línea recta y sin commit de merge |

> La Pull Request documenta el proceso de revisión; el historial de Git guarda el resultado de la fusión.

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

Esquema del historial que deberías haber construido:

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

> En tu historial real los hashes y el orden exacto pueden variar según los commits que hicieras. Lo importante es que se vean dos ramas, el commit de merge y que `origin/main` y `main` coincidan (`git status` dirá `Your branch is up to date with 'origin/main'`).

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

## 10. Problemas frecuentes

| # | Problema | Mensaje o síntoma | Solución |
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
