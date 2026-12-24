# 04 · Ramas y fusiones

> **Qué vas a aprender:** crear ramas para trabajar sin tocar `main`, cambiar entre ellas, fusionarlas con criterio y resolver conflictos sin perder trabajo.

## Índice

1. [¿Qué es una rama?](#1-qué-es-una-rama)
2. [Crear y cambiar de rama](#2-crear-y-cambiar-de-rama)
3. [Tu primera rama: fast-forward](#3-tu-primera-rama-fast-forward)
4. [Tipos de merge y --no-ff](#4-tipos-de-merge-y---no-ff)
5. [Conflictos](#5-conflictos)
6. [Cópialo tú: un conflicto paso a paso](#6-cópialo-tú-un-conflicto-paso-a-paso)
7. [Buenas prácticas con ramas](#7-buenas-prácticas-con-ramas)
8. [Problemas frecuentes](#8-problemas-frecuentes)

---

## 1. ¿Qué es una rama?

Una **rama** es un puntero móvil a un commit. Al hacer un commit, la rama actual avanza para apuntar al nuevo commit. `HEAD` indica qué rama (o commit) tienes activa.

```mermaid
gitGraph
    commit id: "Inicio"
    branch feature-login
    commit id: "Formulario"
    commit id: "Validación"
    checkout main
    commit id: "Corrige estilos"
```

En el dibujo:

- `main` empieza en «Inicio».
- Al crear `feature-login` desde «Inicio», las dos ramas comparten ese commit.
- «Formulario» y «Validación» solo están en `feature-login`.
- «Corrige estilos» solo está en `main`.
- Las dos ramas han **divergido**: ya no basta con avanzar una; habrá que fusionarlas.

Para qué sirven:

- **Aislar** una funcionalidad, una corrección o un experimento mientras `main` sigue estable.
- **Trabajar en equipo**: cada persona desarrolla su tarea en su rama y luego integra.
- **Revisar** antes de integrar (*pull requests* en GitHub).
- **Documentar** el motivo de los cambios: una rama por funcionalidad deja claro qué commits van juntos.

> Idea clave: las ramas son ligeras (un puntero de 40 caracteres). Crear una rama no copia el proyecto: solo añade una etiqueta móvil a un commit.

---

## 2. Crear y cambiar de rama

### Los comandos de Git

| Acción | Comando moderno | Equivalente antiguo |
|---|---|---|
| Listar ramas locales | `git branch` | — |
| Listar ramas locales y remotas | `git branch -a` | — |
| Ver última confirmación de cada rama | `git branch -vv` | — |
| Crear una rama **sin** cambiarte | `git branch nombre` | — |
| Cambiar a una rama existente | `git switch nombre` | `git checkout nombre` |
| Crear una rama **y** cambiarte | `git switch -c nombre` | `git checkout -b nombre` |
| Volver a la rama anterior | `git switch -` | `git checkout -` |
| Renombrar la rama actual | `git branch -m nuevo-nombre` | — |
| Borrar una rama ya fusionada | `git branch -d nombre` | — |
| Forzar borrado (¡cuidado!) | `git branch -D nombre` | — |

Usa `git switch` para ramas y `git restore` para archivos: son los comandos modernos, más claros que el viejo `git checkout`, que servía para ambas cosas.

> En Git, `git branch nombre` **solo crea** la rama; para crearla y cambiarte a ella se usa `git switch -c nombre`. Si creas la rama con `git branch` y haces commits sin cambiar, los commits acaban en la rama en la que estabas.

### Nombres de rama

- Minúsculas, sin espacios ni tildes: `feature-contacto`, `fix-menu`, `docs-readme`.
- Descriptivos: mejor `feature-login` que `prueba2`.
- Un nombre por tarea. Si una rama hace tres cosas distintas, divídela.
- Las barras están permitidas (`feature/login`, `hotfix/pago`), pero en estos apuntes usaremos guiones para evitar confusiones.

### ¿Qué pasa con los cambios sin confirmar al cambiar de rama?

Si tienes cambios sin confirmar que no chocan con la otra rama, Git te los «lleva» al cambiar. Si chocan, te lo impedirá:

```text
error: Your local changes to the following files would be overwritten by checkout:
        index.html
Please commit your changes or stash them before you switch branches.
```

Antes de cambiar de rama, lo más seguro es dejar el trabajo confirmado (`git commit`) o guardado temporalmente con `git stash` (`git stash` para guardar, `git stash pop` para recuperar).

---

## 3. Tu primera rama: fast-forward

Partimos del repositorio `landing` con algún commit en `main`.

```bash
git switch -c feature-contacto
git status
```

```text
Switched to a new branch 'feature-contacto'
On branch feature-contacto
nothing to commit, working tree clean
```

Crea `contacto.html` con VS Code:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Contacto</title>
</head>
<body>
  <h1>Contacto</h1>
  <p>Escríbeme a hola@example.com</p>
</body>
</html>
```

Confirma en la rama:

```bash
git add contacto.html
git commit -m "feat: añade página de contacto"
```

Vuelve a `main` y fusiona:

```bash
git switch main
git merge feature-contacto
```

```text
Updating 9f8e7d6..c3d4e5f
Fast-forward
 contacto.html | 10 ++++++++++
 1 file changed, 10 insertions(+)
 create mode 100644 contacto.html
```

### ¿Qué ha pasado?

Mientras trabajabas en `feature-contacto`, `main` no recibió ningún commit nuevo. Por eso Git no necesita crear un commit de merge: simplemente adelanta el puntero de `main` hasta el último commit de la rama. Eso es un **fast-forward** (*avance rápido*).

El historial queda lineal:

```text
$ git log --oneline --graph --decorate --all
* c3d4e5f (HEAD -> main, feature-contacto) feat: añade página de contacto
* 9f8e7d6 chore: ignora logs y carpeta privada
* 4c2a1b0 feat: añade hoja de estilos
* 5c4b3a2 feat: crea página inicial
```

El historial queda lineal, sin commit de merge: los commits de `feature-contacto` aparecen seguidos de los de `main`.

Borra la rama ya integrada:

```bash
git branch -d feature-contacto
```

---

## 4. Tipos de merge y --no-ff

### Merge de tres vías (con divergencia)

Si `main` avanzó con otros commits mientras trabajabas en la rama, ya no hay fast-forward posible: Git crea un **commit de merge** con dos padres y combina ambos historiales.

```bash
git switch main
git merge --no-ff feature-contacto -m "merge: integra página de contacto"
git tag -a v0.2 -m "Versión 0.2 con contacto"
git branch -d feature-contacto
```

Esquema del historial resultante:

```mermaid
gitGraph
    commit id: "feat: crea index"
    branch feature-contacto
    commit id: "feat: formulario"
    commit id: "test: valida email"
    checkout main
    commit id: "docs: actualiza README"
    merge feature-contacto id: "merge: integra contacto" tag: "v0.2"
```

### `--no-ff`: forzar un commit de merge

`git merge --no-ff rama` obliga a crear commit de merge aunque Git podría hacer fast-forward.

| Sin `--no-ff` (fast-forward) | Con `--no-ff` |
|---|---|
| `main` simplemente se adelanta | Se crea un commit de merge con dos padres |
| Historial lineal, sin rastro de la rama | Se ve cuándo se creó y se integró la rama |
| Más simple, pero pierdes contexto | Más legible para documentar funcionalidades |
| `git log --graph` no muestra bifurcación | `git log --graph` muestra la bifurcación |
| Si luego quieres saber qué commits eran de la rama, cuesta más | Se distingue claramente el trabajo de la rama y su integración |

En proyectos de clase y en muchos equipos se usa `--no-ff` para ramas de funcionalidad: el historial conserva la información de que aquellos commits se desarrollaron aparte y se integraron en un momento concreto.

> Si el merge ya es de tres vías (ambas ramas tienen commits nuevos), Git crea el commit de merge aunque no pongas `--no-ff`. La opción solo fuerza el merge commit cuando sería fast-forward.

### ¿Qué pasa si `git merge` dice «Already up to date»?

Significa que la rama actual ya contiene todos los commits de la otra: no hay nada que fusionar. No es un error. Comprueba con `git log --oneline --graph --all --decorate`.

---

## 5. Conflictos

Un **conflicto** ocurre cuando Git no puede combinar automáticamente dos cambios porque afectan a las mismas líneas de un archivo (o a un archivo borrado y modificado a la vez, etc.).

Git no adivina: **para el merge** y marca el archivo en conflicto para que lo resuelvas tú.

### Cómo se ven los marcadores

En el archivo `index.html` aparecen algo así:

```html
<<<<<<< HEAD
  <h1>Landing de Ana</h1>
=======
  <h1>Mi landing web</h1>
>>>>>>> feature-contacto
```

| Marcador | Significado |
|---|---|
| `<<<<<<< HEAD` | Empieza el contenido de la rama actual (aquí `main`) |
| `=======` | Separa las dos versiones |
| `>>>>>>> feature-contacto` | Termina el contenido de la rama que estás fusionando |

Para resolverlo:

1. Abre el archivo en VS Code. Verás botones **Accept Current Change**, **Accept Incoming Change**, **Accept Both Changes** y **Compare Changes**.
2. Deja el contenido final que quieras (puede ser una mezcla de ambos) y **borra los tres marcadores**.
3. Comprueba que el archivo funciona (ábrelo en el navegador, revisa el HTML).
4. Prepara el archivo resuelto y completa el merge:

```bash
git add index.html
git commit -m "merge: integra página de contacto"
# Alternativa: git merge --continue
```

Si te lías o quieres empezar de nuevo antes de confirmar:

```bash
git merge --abort
```

El repositorio vuelve al estado anterior al merge. Los cambios que ya estaban en cada rama siguen intactos.

### Flujo de decisión ante un conflicto

```mermaid
flowchart TD
    A["git merge feature-contacto"] --> B{"¿Conflicto?"}
    B -->|"No"| C["Merge terminado"]
    B -->|"Sí"| D["Git para y marca los archivos"]
    D --> E["Editar y quitar los marcadores"]
    E --> F["git add archivo"]
    F --> G["git commit o git merge --continue"]
    G --> C
    D --> H["git merge --abort"]
    H --> I["Se cancela el merge sin perder las ramas"]
```

### Comprobar el estado durante un conflicto

```bash
git status
git status -s
```

```text
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   index.html
```

En `git status -s`, `UU` significa *unmerged, both modified*. Mientras haya archivos sin resolver, `git commit` no te dejará terminar el merge.

---

## 6. Cópialo tú: un conflicto paso a paso

Vamos a provocar un conflicto controlado en un repositorio nuevo.

```bash
cd ~/Desktop
mkdir lab-ramas
cd lab-ramas
git init -b main
```

Crea `index.html` en VS Code:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Laboratorio de ramas</title>
</head>
<body>
  <h1>Mi landing</h1>
</body>
</html>
```

Primer commit:

```bash
git add index.html
git commit -m "feat: crea index.html"
```

Crea la rama de funcionalidad y cambia el `<h1>`:

```bash
git switch -c feature-contacto
```

En `index.html` cambia `<h1>Mi landing</h1>` por `<h1>Mi landing web</h1>` y crea `contacto.html`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Contacto</title>
</head>
<body>
  <h1>Contacto</h1>
  <p>Escríbeme a hola@example.com</p>
</body>
</html>
```

```bash
git add index.html contacto.html
git commit -m "feat: añade contacto y actualiza portada"
```

Vuelve a `main`, cambia **la misma línea** del `<h1>` por `<h1>Landing de Ana</h1>` y confirma:

```bash
git switch main
# editar index.html en VS Code
git add index.html
git commit -m "docs: personaliza portada"
```

Ahora fusiona con `--no-ff`:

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

Abre `index.html`: verás los marcadores de conflicto. **Sustituye todo el bloque** (desde `<<<<<<< HEAD` hasta `>>>>>>> feature-contacto`, incluidas las dos versiones) por una sola línea con la versión final, por ejemplo `<h1>Portafolio de Ana</h1>`. Después:

```bash
git add index.html
git status
git commit -m "merge: integra página de contacto"
git log --oneline --graph --decorate --all
```

El historial debe mostrar la bifurcación y el commit de merge. Etiqueta la versión y borra la rama:

```bash
git tag -a v0.2 -m "Versión 0.2 con página de contacto"
git branch -d feature-contacto
```

Esquema final del historial:

```mermaid
gitGraph
    commit id: "feat: crea index"
    branch feature-contacto
    commit id: "feat: contacto"
    checkout main
    commit id: "docs: personaliza portada"
    merge feature-contacto id: "merge: integra contacto" tag: "v0.2"
```

> Si antes de resolver prefieres cancelar el merge, ejecuta `git merge --abort`. Si ya has hecho `git add` pero aún no el commit, `git merge --abort` suele seguir funcionando; si no, puedes deshacer el `add` con `git restore --staged index.html`.

---

## 7. Buenas prácticas con ramas

- **Una rama por tarea**: funcionalidad, corrección, documentación o experimento. Nómbrala según el objetivo.
- **Ramas cortas**: cuanto más tiempo vive una rama, más se separa de `main` y más conflictos aparecerán.
- **Parte de `main` actualizado**: antes de crear la rama, `git switch main` y `git pull` (si hay remoto).
- **Commits pequeños y claros** dentro de la rama.
- **No mezcles refactorizaciones enormes** con la funcionalidad: hazlo en otra rama.
- **Fusiona con `--no-ff`** cuando quieras que el historial documente la integración de la rama.
- **Borra la rama** después de fusionarla (local y remota cuando exista).
- **Si un merge se complica**, `git merge --abort` y replantéalo en commits más pequeños.

---

## 8. Problemas frecuentes

| Problema | Qué ocurre | Solución |
|---|---|---|
| `git branch feature-login` y hacer commit sin cambiar | El commit cae en `main`; la rama nueva se queda en el commit anterior | `git switch -c feature-login` para crear **y** cambiar; si ya creaste la rama, `git switch feature-login` |
| Intentar cambiar de rama con cambios sin confirmar que chocan | `Your local changes would be overwritten` | Confirma con `git commit` o guarda con `git stash`; luego cambia |
| Fusionar desde la rama equivocada | `git merge` fusiona **en la rama actual**, no en la que nombras | `git switch main` antes de `git merge feature-x` |
| Entrar en pánico con un conflicto | `CONFLICT` y archivos con `<<<<<<<` | Editar, quitar marcadores, `git add`, `git commit`; o `git merge --abort` |
| Confirmar el archivo con los marcadores dentro | El proyecto queda roto aunque Git no se queje | Abre el archivo y comprueba que no queda `<<<<<<<`, `=======` ni `>>>>>>>` |
| `git branch -d rama` y Git se niega | `error: the branch 'rama' is not fully merged` | La rama tiene commits sin fusionar: fusiónala primero; solo usa `-D` si estás seguro de que quieres descartarla |
| Poner espacios en el nombre de rama | `fatal: 'feature login' is not a valid branch name` | Usa guiones: `feature-login` |
| Fusionar una rama ya fusionada | `Already up to date` | No es un error; comprueba el historial con `git log --oneline --graph --all --decorate` |

> Siguiente bloque: llevar tu repositorio a GitHub y trabajar con repositorios remotos.
