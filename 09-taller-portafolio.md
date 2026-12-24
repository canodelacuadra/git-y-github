# 09 · Taller: portafolio web con Git y GitHub

> **Objetivo del taller:** construir y publicar un pequeño portafolio estático aplicando todo lo aprendido: repositorio, commits, ramas, conflicto, etiquetas, GitHub, Pull Request, GitHub Pages y documentación con `gitGraph`.

## Índice del taller

1. [Presentación del taller](#1-presentación-del-taller)
2. [Fase 0: planificar y preparar el proyecto](#2-fase-0-planificar-y-preparar-el-proyecto)
3. [Fase 1: repositorio local y página inicial](#3-fase-1-repositorio-local-y-página-inicial)
4. [Fase 2: estilos en una rama](#4-fase-2-estilos-en-una-rama)
5. [Fase 3: página de contacto y conflicto controlado](#5-fase-3-página-de-contacto-y-conflicto-controlado)
6. [Fase 4: etiquetar y publicar](#6-fase-4-etiquetar-y-publicar)
7. [Fase 5: mejora con pull request](#7-fase-5-mejora-con-pull-request)
8. [Fase 6: documentar el historial](#8-fase-6-documentar-el-historial)
9. [Entregables y lista de comprobación](#9-entregables-y-lista-de-comprobación)
10. [Solución de referencia](#10-solución-de-referencia)
11. [Errores frecuentes del taller](#11-errores-frecuentes-del-taller)

---

## 1. Presentación del taller

**Duración orientativa:** 2,5–3 horas (fases 0–5) + 1 hora para la fase 6 y la revisión.

**Modalidad:** individual, con tu propio GitHub. Si trabajas en pareja, una persona es la propietaria del repositorio y la otra abre la Pull Request de la fase 5 o 6.

**Producto final:** un sitio web estático publicado en GitHub Pages y un documento `docs/historial.md` que explica su evolución con diagramas `gitGraph`.

**Requisitos previos:**

- Git instalado y configurado (`user.name`, `user.email`, `init.defaultBranch main`, editor).
- Cuenta de GitHub y acceso al navegador para autenticarte.
- VS Code abierto en la carpeta del proyecto.
- Haber trabajado los bloques 00 a 05.

**Decisiones de partida (escríbelas en el README o en tu cuaderno):**

| Decisión | Valor en este taller |
|---|---|
| Flujo de trabajo | GitHub Flow simplificado: `main` estable + ramas cortas + PR + merges con `--no-ff` |
| Nombres de rama | `feature-estilos`, `feature-contacto`, `docs-url-readme`, `docs-historial` |
| Formato de commits | Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`…) |
| Versiones | `v1.0.0` al publicar la web; `v1.1.0` al añadir la URL al README |
| Publicación | GitHub Pages desde `main` / `(root)` |
| Documentación | `docs/historial.md` con Mermaid `gitGraph` y la salida real de `git log` |

> Sustituye `TU-USUARIO` por tu usuario real de GitHub y `Ana` por tu nombre cuando aparezca en el ejemplo de conflicto.

---

## 2. Fase 0: planificar y preparar el proyecto

### Mini backlog

| Id | Historia | Rama | Criterio de aceptación |
|---|---|---|---|
| H1 | Como visitante quiero una página de inicio con mis datos básicos | `feature-estilos` (incluye estructura base) | `index.html` con cabecera, presentación, navegación y pie; estilos aplicados |
| H2 | Como visitante quiero una página de contacto enlazada desde el menú | `feature-contacto` | `contacto.html` accesible desde ambas páginas; conflicto con el título resuelto |
| H3 | Como visitante quiero una URL pública para ver el portafolio | `docs-url-readme` | README con URL de GitHub Pages; sitio publicado y comprobado |
| H4 | Como docente quiero ver documentado el proceso | `docs-historial` | `docs/historial.md` con dos diagramas `gitGraph`, decisiones y log real |

### Preparar la carpeta

Abre Git Bash:

```bash
cd ~/Desktop
mkdir portafolio
cd portafolio
git init -b main
pwd
```

Comprueba la configuración antes de continuar:

```bash
git config user.name
git config user.email
git status
```

Si no devuelven tus datos, vuelve al bloque 01 y configúralos. Debe aparecer `On branch main` y `No commits yet`.

---

## 3. Fase 1: repositorio local y página inicial

### 1. Crea `.gitignore`

```gitignore
# Archivos temporales y del sistema
*.log
Thumbs.db
.DS_Store

# Secretos: nunca deben subirse
.env
```

### 2. Crea `README.md`

```markdown
# Mi portafolio

Portafolio web estático del taller de Git y GitHub (IFCD0210).

## Página publicada

Pendiente de publicar en GitHub Pages.

## Tecnologías

HTML5 y CSS3.
```

### 3. Crea `index.html` (sin hoja de estilos todavía)

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mi portafolio</title>
</head>
<body>
  <header>
    <h1>Mi portafolio</h1>
    <nav>
      <a href="index.html">Inicio</a>
      <a href="contacto.html">Contacto</a>
    </nav>
  </header>
  <main>
    <p>Proyectos de desarrollo web del curso IFCD0210.</p>
  </main>
  <footer>
    <p>&copy; 2026 Mi portafolio</p>
  </footer>
</body>
</html>
```

> El enlace a `contacto.html` aún no funciona: la página se creará en la fase 3. Es normal.

### 4. Revisa y confirma

```bash
git status
git status -s
git diff --staged
```

Al principio `git diff --staged` está vacío porque aún no has preparado nada. Prepara los tres archivos y confirma:

```bash
git add .gitignore README.md index.html
git diff --staged
git commit -m "feat: crea estructura inicial del portafolio"
git log --oneline --graph --decorate
```

Abre `index.html` en el navegador para comprobar que se ve sin estilos.

**Diagrama hasta aquí:**

```mermaid
gitGraph
    commit id: "feat: estructura inicial"
```

---

## 4. Fase 2: estilos en una rama

### 1. Crea y cambia a la rama

```bash
git switch -c feature-estilos
git branch
```

Debe aparecer `* feature-estilos` y `main`.

### 2. Crea `estilos.css`

```css
:root {
  --color-fondo: #f7f5ef;
  --color-texto: #1f2933;
  --color-acento: #0b5fff;
  --color-borde: #d9d4c7;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
  background: var(--color-fondo);
  color: var(--color-texto);
  line-height: 1.6;
}

header,
main,
footer {
  max-width: 42rem;
  margin: 0 auto;
  padding: 1.5rem;
}

header {
  border-bottom: 1px solid var(--color-borde);
}

h1 {
  margin: 0 0 0.75rem;
  line-height: 1.2;
}

nav {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

nav a {
  color: var(--color-acento);
  font-weight: 600;
  text-decoration: none;
}

nav a:hover {
  text-decoration: underline;
}

main {
  padding-top: 2rem;
  padding-bottom: 2rem;
}

footer {
  border-top: 1px solid var(--color-borde);
  font-size: 0.875rem;
  color: #52606d;
}
```

### 3. Enlaza la hoja de estilos en `index.html`

Añade dentro de `<head>`, después de `<title>`:

```html
  <link rel="stylesheet" href="estilos.css">
```

Actualiza el navegador y comprueba que los colores y la tipografía cambian.

### 4. Confirma en la rama

```bash
git status
git add index.html estilos.css
git diff --staged
git commit -m "feat: añade hoja de estilos y la enlaza"
```

### 5. Fusiona en `main` con `--no-ff`

```bash
git switch main
git merge --no-ff feature-estilos -m "merge: integra estilos"
git log --oneline --graph --decorate --all
git branch -d feature-estilos
```

Aunque `main` no había avanzado y el merge podría haber sido fast-forward, `--no-ff` crea un commit de merge que refleja en el historial que el trabajo se hizo en una rama.

**Diagrama hasta aquí:**

```mermaid
gitGraph
    commit id: "feat: estructura inicial"
    branch feature-estilos
    commit id: "feat: añade estilos"
    checkout main
    merge feature-estilos id: "merge: integra estilos"
```

---

## 5. Fase 3: página de contacto y conflicto controlado

### 1. Crea la rama `feature-contacto`

```bash
git switch -c feature-contacto
```

### 2. En la rama: crea `contacto.html` y cambia el `<h1>` de `index.html`

`contacto.html`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contacto · Mi portafolio</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <header>
    <h1>Contacto</h1>
    <nav>
      <a href="index.html">Inicio</a>
      <a href="contacto.html">Contacto</a>
    </nav>
  </header>
  <main>
    <p>Si quieres hablar sobre un proyecto, escríbeme a
      <a href="mailto:hola@example.com">hola@example.com</a>.</p>
  </main>
  <footer>
    <p>&copy; 2026 Mi portafolio</p>
  </footer>
</body>
</html>
```

En `index.html`, cambia exactamente esta línea:

```html
    <h1>Mi portafolio</h1>
```

por:

```html
    <h1>Mi portafolio web</h1>
```

Confirma en la rama:

```bash
git add index.html contacto.html
git commit -m "feat: añade página de contacto"
```

### 3. Vuelve a `main` y personaliza el título

```bash
git switch main
```

En `index.html`, cambia la misma línea `<h1>Mi portafolio</h1>` por:

```html
    <h1>Portafolio de Ana</h1>
```

> Sustituye `Ana` por tu nombre si quieres. Lo importante es que **modifiques la misma línea** en `main` para provocar el conflicto.

```bash
git add index.html
git commit -m "docs: personaliza título del portafolio"
```

### 4. Provoca el conflicto

```bash
git merge --no-ff feature-contacto
```

Salida esperada:

```text
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

Comprueba el estado:

```bash
git status -s
```

```text
UU index.html
```

Abre `index.html` en VS Code. Verás algo similar a:

```html
<<<<<<< HEAD
    <h1>Portafolio de Ana</h1>
=======
    <h1>Mi portafolio web</h1>
>>>>>>> feature-contacto
```

### 5. Resuelve el conflicto

Elige una solución que combine las dos ideas: **sustituye todo el bloque de conflicto** (desde `<<<<<<< HEAD` hasta `>>>>>>> feature-contacto`, incluidas ambas líneas `<h1>`) por una única línea, por ejemplo:

```html
    <h1>Portafolio web de Ana</h1>
```

Comprueba que no queda ningún marcador (`<<<<<<<`, `=======`, `>>>>>>>`) ni ningún `<h1>` duplicado. Comprueba en el navegador que la página se ve bien y que el enlace a Contacto funciona. Después:

```bash
git add index.html
git status
git commit -m "merge: integra página de contacto"
git branch -d feature-contacto
git log --oneline --graph --decorate --all
```

**Diagrama hasta aquí:**

```mermaid
gitGraph
    commit id: "feat: estructura inicial"
    branch feature-estilos
    commit id: "feat: añade estilos"
    checkout main
    merge feature-estilos id: "merge: integra estilos"
    branch feature-contacto
    commit id: "feat: añade contacto"
    checkout main
    commit id: "docs: personaliza título"
    merge feature-contacto id: "merge: integra contacto"
```

---

## 6. Fase 4: etiquetar y publicar

### 1. Etiqueta la versión 1.0.0

```bash
git tag -a v1.0.0 -m "Primera versión del portafolio"
git tag -n
```

La etiqueta apunta al commit de merge de la fase anterior.

### 2. Crea el repositorio vacío en GitHub

1. En GitHub: **`+` → New repository**.
2. Nombre: `portafolio`.
3. Visibilidad: **Public**.
4. **No** marques «Add a README file», ni `.gitignore`, ni licencia.
5. Pulsa **Create repository**.

### 3. Conecta y sube

```bash
git remote add origin https://github.com/TU-USUARIO/portafolio.git
git remote -v
git push -u origin main
git push origin v1.0.0
```

- La primera vez se abrirá el navegador para autenticarte en GitHub.
- `git push origin v1.0.0` es necesario: `git push` no sube etiquetas por sí solo.
- Comprueba en GitHub que aparecen los commits y la etiqueta `v1.0.0` (en la pestaña **Tags** o **Releases**).

### 4. Activa GitHub Pages

1. En el repositorio: **Settings → Pages**.
2. **Build and deployment → Source**: *Deploy from a branch*.
3. **Branch**: `main`, carpeta `/ (root)`. Pulsa **Save**.
4. Espera 1–3 minutos. La URL aparecerá en la parte superior de esa página:

```text
https://TU-USUARIO.github.io/portafolio/
```

5. Ábrela y comprueba:
   - Se ve la página con estilos.
   - El título dice «Portafolio web de Ana» (o el tuyo).
   - El enlace **Contacto** lleva a `contacto.html` y vuelve a Inicio.

**Diagrama hasta aquí:**

```mermaid
gitGraph
    commit id: "feat: estructura inicial"
    branch feature-estilos
    commit id: "feat: añade estilos"
    checkout main
    merge feature-estilos id: "merge: integra estilos"
    branch feature-contacto
    commit id: "feat: añade contacto"
    checkout main
    commit id: "docs: personaliza título"
    merge feature-contacto id: "merge: integra contacto" tag: "v1.0.0"
```

---

## 7. Fase 5: mejora con pull request

### 1. Actualiza `main` y crea la rama

```bash
git switch main
git pull
git switch -c docs-url-readme
```

### 2. Actualiza `README.md`

Sustituye su contenido por:

```markdown
# Mi portafolio

Portafolio web estático del taller de Git y GitHub (IFCD0210).

## Página publicada

https://TU-USUARIO.github.io/portafolio/

## Estructura

- `index.html`: página de inicio.
- `contacto.html`: página de contacto.
- `estilos.css`: hoja de estilos compartida.

## Tecnologías

HTML5 y CSS3. Publicado con GitHub Pages.
```

> Cambia `TU-USUARIO` por tu usuario real y comprueba que la URL funciona.

### 3. Confirma y sube la rama

```bash
git add README.md
git commit -m "docs: añade URL de publicación al README"
git push -u origin docs-url-readme
```

### 4. Abre y fusiona la Pull Request

1. En GitHub pulsa **Compare & pull request** (o **Pull requests → New pull request**).
2. Base: `main`. Compare: `docs-url-readme`.
3. Título: `docs: añade URL de publicación al README`.
4. Descripción: explica qué cambia y cómo lo has comprobado (por ejemplo: «He verificado que la URL de Pages carga correctamente»).
5. **Create pull request** → revisa **Files changed** → **Merge pull request** → **Confirm merge**.
6. Borra la rama remota cuando GitHub lo ofrezca.

### 5. Actualiza tu repositorio local y etiqueta

```bash
git switch main
git pull --prune
git branch -d docs-url-readme
git log --oneline --graph --decorate --all
git tag -a v1.1.0 -m "Añade URL de publicación al README"
git push origin v1.1.0
```

`git pull --prune` trae el merge commit creado por GitHub y elimina la referencia a la rama remota borrada. Después, `git branch -d` borra la rama local.

**Diagrama hasta aquí:**

```mermaid
gitGraph
    commit id: "feat: estructura inicial"
    branch feature-estilos
    commit id: "feat: añade estilos"
    checkout main
    merge feature-estilos id: "merge: integra estilos"
    branch feature-contacto
    commit id: "feat: añade contacto"
    checkout main
    commit id: "docs: personaliza título"
    merge feature-contacto id: "merge: integra contacto" tag: "v1.0.0"
    branch docs-url-readme
    commit id: "docs: URL de Pages"
    checkout main
    merge docs-url-readme id: "merge: PR 2" tag: "v1.1.0"
```

> El `id` del último merge (`merge: PR 2`) es una etiqueta didáctica: en GitHub el mensaje real será algo como `Merge pull request #2 from TU-USUARIO/docs-url-readme`. En tu documentación puedes usar una etiqueta corta y explicar el número de PR en el texto.

---

## 8. Fase 6: documentar el historial

### 1. Crea la rama de documentación

```bash
git switch main
git pull
git switch -c docs-historial
mkdir -p docs
```

### 2. Crea `docs/historial.md`

Puedes partir de esta plantilla y adaptarla a tus commits, nombres y fechas reales:

````markdown
# Historial del proyecto Mi portafolio

Este documento resume cómo ha evolucionado el repositorio durante el taller de
Git y GitHub (IFCD0210). Se ha seguido un flujo **GitHub Flow simplificado**:
`main` estable, ramas cortas por tarea, Pull Request y merges con `--no-ff`.

## 1. Evolución general (hasta v1.1.0)

```mermaid
gitGraph
    commit id: "feat: estructura inicial"
    branch feature-estilos
    commit id: "feat: añade estilos"
    checkout main
    merge feature-estilos id: "merge: integra estilos"
    branch feature-contacto
    commit id: "feat: añade contacto"
    checkout main
    commit id: "docs: personaliza título"
    merge feature-contacto id: "merge: integra contacto" tag: "v1.0.0"
    branch docs-url-readme
    commit id: "docs: URL de Pages"
    checkout main
    merge docs-url-readme id: "merge: PR 2" tag: "v1.1.0"
```

## 2. Detalle de la rama `feature-contacto`

```mermaid
gitGraph
    commit id: "merge: integra estilos"
    branch feature-contacto
    commit id: "feat: añade contacto"
    checkout main
    commit id: "docs: personaliza título"
    merge feature-contacto id: "merge: integra contacto" tag: "v1.0.0"
```

## 3. Decisiones

- `feature-estilos` se creó desde `main` y se fusionó con `--no-ff` para dejar
  constancia de la rama en el historial.
- `feature-contacto` y `main` modificaron la misma línea `<h1>` de `index.html`.
  El merge se detuvo con un conflicto que se resolvió combinando ambos textos en
  «Portafolio web de Ana».
- La etiqueta anotada `v1.0.0` se creó al publicar la web en GitHub Pages y se
  subió con `git push origin v1.0.0`.
- La mejora del README se hizo en la rama `docs-url-readme`, se subió y se
  fusionó mediante una Pull Request con merge commit. Después se etiquetó
  `v1.1.0`.
- El historial de `docs-historial` no aparece en los diagramas porque este
  documento se escribió antes de fusionar esa rama.

## 4. Salida real de `git log` (antes de esta rama)

```text
PEGA AQUÍ LA SALIDA DE:
git log --oneline --graph --decorate --all
```

## 5. Enlace a la página publicada

- Repositorio: https://github.com/TU-USUARIO/portafolio
- Página: https://TU-USUARIO.github.io/portafolio/
````

Sustituye la sección 4 por la salida real de:

```bash
git log --oneline --graph --decorate --all
```

> Copia tu salida real, aunque los hashes sean distintos de los ejemplos. No inventes hashes ni commits. Si has usado otros nombres de rama o mensajes, actualiza el diagrama para que coincida.

### 3. Confirma, sube y fusiona con PR

```bash
git add docs/historial.md
git commit -m "docs: documenta la evolución del proyecto"
git push -u origin docs-historial
```

En GitHub abre una Pull Request desde `docs-historial` hacia `main` con título `docs: documenta la evolución del proyecto`, revísala y fusiónala con **Create a merge commit**. Después:

```bash
git switch main
git pull --prune
git branch -d docs-historial
git status
git log --oneline --graph --decorate --all
```

`git status` debe decir que estás en `main`, sincronizada con `origin/main` y con el árbol de trabajo limpio.

---

## 9. Entregables y lista de comprobación

### Entregables

1. URL del repositorio público en GitHub.
2. URL de la página publicada en GitHub Pages, funcionando.
3. Repositorio con `main` actualizado y limpio (`git status`).
4. Historial con al menos:
   - 6 commits de contenido y 4 commits de merge (o sus equivalentes según tu ritmo).
   - Ramas `feature-estilos`, `feature-contacto`, `docs-url-readme` y `docs-historial` fusionadas y borradas (local y remoto).
   - Etiquetas anotadas `v1.0.0` y `v1.1.0` subidas a GitHub.
5. `docs/historial.md` con:
   - Al menos dos diagramas `gitGraph` que renderizan correctamente.
   - Explicación de las decisiones y del conflicto.
   - Salida real de `git log`.
6. README con la URL de Pages.

### Comprobación automática rápida

```bash
git status
git branch -a
git tag -n
git remote -v
git log --oneline --graph --decorate --all
git ls-files
```

| Comprobación | Resultado esperado |
|---|---|
| `git status` | `On branch main`, `Your branch is up to date with 'origin/main'`, `nothing to commit, working tree clean` |
| `git branch -a` | Solo `main` y `remotes/origin/main` (las ramas de trabajo ya borradas) |
| `git tag -n` | `v1.0.0` y `v1.1.0` con su mensaje |
| `git remote -v` | `origin` apuntando a tu repositorio de GitHub |
| `git ls-files` | `.gitignore`, `README.md`, `index.html`, `contacto.html`, `estilos.css`, `docs/historial.md` |
| Navegador | La URL de Pages muestra el portafolio con estilos y la página de contacto funciona |
| VS Code | `docs/historial.md` muestra los diagramas dibujados en la vista previa |

### Lista de comprobación de calidad

- [ ] Los mensajes de commit siguen un formato claro (`feat:`, `fix:`, `docs:`…).
- [ ] No se ha subido ningún archivo `.env`, log ni archivo temporal.
- [ ] No quedan marcadores de conflicto (`<<<<<<<`, `=======`, `>>>>>>>`) en ningún archivo.
- [ ] Los diagramas de `docs/historial.md` coinciden con `git log --graph`.
- [ ] Las etiquetas están también en GitHub.
- [ ] El README tiene la URL correcta y el enlace funciona.
- [ ] La página de Pages y la de contacto se enlazan entre sí.

---

## 10. Solución de referencia

Esta sección resume una solución completa para el profesorado. Las rutas y los nombres pueden adaptarse.

<details>
<summary>Ver solución de referencia (comandos y resultado esperado)</summary>

### Secuencia de comandos completa

```bash
# Fase 0 y 1
cd ~/Desktop
mkdir portafolio
cd portafolio
git init -b main
# crear .gitignore, README.md e index.html con el contenido de las fases 1
git add .gitignore README.md index.html
git commit -m "feat: crea estructura inicial del portafolio"

# Fase 2
git switch -c feature-estilos
# crear estilos.css y enlazarlo en index.html
git add index.html estilos.css
git commit -m "feat: añade hoja de estilos y la enlaza"
git switch main
git merge --no-ff feature-estilos -m "merge: integra estilos"
git branch -d feature-estilos

# Fase 3
git switch -c feature-contacto
# crear contacto.html y cambiar el h1 de index.html a "Mi portafolio web"
git add index.html contacto.html
git commit -m "feat: añade página de contacto"
git switch main
# cambiar el h1 de index.html a "Portafolio de Ana"
git add index.html
git commit -m "docs: personaliza título del portafolio"
git merge --no-ff feature-contacto
# resolver el conflicto en index.html: <h1>Portafolio web de Ana</h1>
git add index.html
git commit -m "merge: integra página de contacto"
git branch -d feature-contacto

# Fase 4
git tag -a v1.0.0 -m "Primera versión del portafolio"
git remote add origin https://github.com/TU-USUARIO/portafolio.git
git push -u origin main
git push origin v1.0.0
# activar GitHub Pages: Settings -> Pages -> main / (root)

# Fase 5
git switch main
git pull
git switch -c docs-url-readme
# actualizar README con la URL de Pages
git add README.md
git commit -m "docs: añade URL de publicación al README"
git push -u origin docs-url-readme
# abrir PR en GitHub, revisar y Merge pull request (Create a merge commit)
git switch main
git pull --prune
git branch -d docs-url-readme
git tag -a v1.1.0 -m "Añade URL de publicación al README"
git push origin v1.1.0

# Fase 6
git switch main
git pull
git switch -c docs-historial
mkdir -p docs
# crear docs/historial.md con la plantilla y la salida real de git log
git add docs/historial.md
git commit -m "docs: documenta la evolución del proyecto"
git push -u origin docs-historial
# abrir PR en GitHub y fusionar con Create a merge commit
git switch main
git pull --prune
git branch -d docs-historial
git status
```

### Historial esperado hasta `v1.1.0`

```text
*   [hash] (HEAD -> main, tag: v1.1.0, origin/main) Merge pull request #2 from TU-USUARIO/docs-url-readme
|\
| * [hash] (origin/docs-url-readme) docs: añade URL de publicación al README
|/
*   [hash] (tag: v1.0.0) merge: integra página de contacto
|\
| * [hash] feat: añade página de contacto
* | [hash] docs: personaliza título del portafolio
|/
*   [hash] merge: integra estilos
|\
| * [hash] feat: añade hoja de estilos y la enlaza
|/
* [hash] feat: crea estructura inicial del portafolio
```

Después se añaden el commit de `docs/historial.md` y su merge commit en `main` mediante la PR de la fase 6. Los hashes reales variarán en cada ejecución.

### Diagrama final hasta `v1.1.0`

```mermaid
gitGraph
    commit id: "feat: estructura inicial"
    branch feature-estilos
    commit id: "feat: añade estilos"
    checkout main
    merge feature-estilos id: "merge: integra estilos"
    branch feature-contacto
    commit id: "feat: añade contacto"
    checkout main
    commit id: "docs: personaliza título"
    merge feature-contacto id: "merge: integra contacto" tag: "v1.0.0"
    branch docs-url-readme
    commit id: "docs: URL de Pages"
    checkout main
    merge docs-url-readme id: "merge: PR 2" tag: "v1.1.0"
```

### Variantes aceptables

- El nombre del autor en el `<h1>` puede ser otro; lo importante es que el conflicto se provoque y se resuelva.
- Se puede usar la URL `https://TU-USUARIO.github.io/portafolio/` o la que muestre GitHub Pages.
- El id del merge de la PR puede ser `merge: PR 2 (README)` u otro equivalente claro.
- Si no se llega a la fase 6 en clase, puede quedar como tarea; la entrega mínima es hasta `v1.1.0` y la página publicada.

</details>

---

## 11. Errores frecuentes del taller

| # | Problema | Causa probable | Solución |
|---|---|---|---|
| 1 | `remote origin already exists` | Ya habías añadido `origin` (quizá con URL incorrecta) | `git remote -v`; si está mal, `git remote set-url origin https://github.com/TU-USUARIO/portafolio.git` |
| 2 | `Updates were rejected ... fetch first` al primer push | Creaste el repo en GitHub con README o licencia | Lo más fácil es borrar el repo remoto y crearlo vacío, o clonar el remoto y copiar los archivos. En el examen evita marcar README |
| 3 | `CONFLICT (content): Merge conflict in index.html` | Era lo esperado en la fase 3 | Editar, dejar `<h1>Portafolio web de Ana</h1>`, borrar marcadores, `git add index.html`, `git commit` |
| 4 | Quedan marcadores `<<<<<<<` en la web | No se terminó de resolver el conflicto | Buscar en VS Code (`Ctrl+Shift+F`) `<<<<<<<` y corregir; hacer `git add` y commit |
| 5 | `fatal: The current branch ... has no upstream branch` | Intentaste `git push` en una rama nueva sin `-u` | `git push -u origin nombre-rama` |
| 6 | GitHub Pages muestra 404 | Repo privado, Pages sin activar, falta `index.html` en la raíz o aún no ha desplegado | Revisa Settings → Pages; espera unos minutos; comprueba que el archivo se llama exactamente `index.html` en la raíz |
| 7 | La etiqueta no aparece en GitHub | `git push` no sube etiquetas | `git push origin v1.0.0` o `git push --tags` |
| 8 | `git branch -d docs-url-readme` falla tras fusionar la PR | No has hecho `git pull` en `main` después del merge en GitHub | `git switch main`, `git pull --prune` y reintenta `git branch -d` |
| 9 | `git merge` no crea commit de merge en la fase 2 | Olvidaste `--no-ff` | En la fase 2 usa `git merge --no-ff feature-estilos -m "merge: integra estilos"` |
| 10 | El diagrama de `docs/historial.md` no coincide con el log | Se copió el ejemplo sin adaptarlo a tus commits | Dibuja solo los hitos reales; compara con `git log --oneline --graph --all --decorate` |
| 11 | `git pull` se queja de cambios locales | Editaste archivos en `main` sin confirmar | Confirma o guarda con `git stash`; después `git pull` |
| 12 | Error de autenticación al hacer push | No se completó el inicio de sesión o el remoto usa una URL incorrecta | Repite `git push` y completa el navegador; revisa `git remote -v`; no pegues contraseñas en archivos |

> Al terminar, guarda una copia de la URL del repositorio y de la página publicada en la entrega de tu plataforma educativa.
