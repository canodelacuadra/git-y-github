# 03 · Ramas y fusiones

> **Objetivo del bloque:** crear ramas para trabajar sin tocar `main`, fusionarlas con criterio, resolver conflictos sin pánico y representar todo el proceso con `gitGraph`.

## Índice del bloque

1. [¿Qué es una rama?](#1-qué-es-una-rama)
2. [Crear y cambiar de rama](#2-crear-y-cambiar-de-rama)
3. [Tu primera rama: fast-forward](#3-tu-primera-rama-fast-forward)
4. [Tipos de merge y --no-ff](#4-tipos-de-merge-y---no-ff)
5. [Conflictos](#5-conflictos)
6. [Cópialo tú: un conflicto paso a paso](#6-cópialo-tú-un-conflicto-paso-a-paso)
7. [Buenas prácticas con ramas](#7-buenas-prácticas-con-ramas)
8. [Errores típicos](#8-errores-típicos)
9. [Ejercicios](#9-ejercicios)
10. [Chuleta del bloque](#10-chuleta-del-bloque)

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

### ¿Y en Mermaid `gitGraph`?

| Acción real | En `gitGraph` |
|---|---|
| `git branch feature-login` (solo crear) | No tiene equivalente directo; `branch` ya cambia de rama |
| `git switch -c feature-login` (crear y cambiar) | `branch feature-login` |
| `git switch main` | `checkout main` o `switch main` |
| `git switch feature-login` | `checkout feature-login` |

> **Truco de examen:** en Mermaid, `branch nombre` **crea y cambia** a la nueva rama. En Git real, `git branch nombre` **solo crea**; para crear y cambiar se usa `git switch -c nombre`. Muchos alumnos escriben `git branch feature` y luego hacen commits… que acaban en `main`.

### Nombres de rama

- Minúsculas, sin espacios ni tildes: `feature-contacto`, `fix-menu`, `docs-readme`.
- Descriptivos: mejor `feature-login` que `prueba2`.
- Un nombre por tarea. Si una rama hace tres cosas distintas, divídela.
- Las barras están permitidas (`feature/login`, `hotfix/pago`), pero en estos apuntes usaremos guiones para evitar confusiones en los diagramas.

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

Por eso, si dibujas el resultado final con `gitGraph`, los commits aparecen en una sola línea:

```mermaid
gitGraph
    commit id: "feat: crea página inicial"
    commit id: "feat: añade hoja de estilos"
    commit id: "chore: ignora logs"
    commit id: "feat: añade contacto"
```

> Ojo: si dibujas `branch feature-contacto`, un commit y luego `merge feature-contacto`, Mermaid **sí** dibuja un commit de merge. Eso no coincide con un fast-forward real. Para que el dibujo y la realidad coincidan, usa `git merge --no-ff` (como veremos ahora) o dibuja el historial lineal resultante.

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

Diagrama equivalente:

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
| El `gitGraph` con `branch` + `merge` **no** encaja | El `gitGraph` con `branch` + `commit` + `merge` **sí** encaja |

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

Diagrama final:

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

## 8. Errores típicos

| # | Error | Qué ocurre | Solución |
|---|---|---|---|
| 1 | `git branch feature-login` y hacer commit sin cambiar | El commit cae en `main`; la rama nueva se queda en el commit anterior | `git switch -c feature-login` para crear **y** cambiar; si ya creaste la rama, `git switch feature-login` |
| 2 | Creer que `branch` de Mermaid solo crea | El diagrama no coincide con los comandos que escribes | Recuerda: `branch` en Mermaid equivale a `git switch -c` |
| 3 | Intentar cambiar de rama con cambios sin confirmar que chocan | `Your local changes would be overwritten` | Confirma con `git commit` o guarda con `git stash`; luego cambia |
| 4 | Fusionar desde la rama equivocada | `git merge` fusiona **en la rama actual**, no en la que nombras | `git switch main` antes de `git merge feature-x` |
| 5 | Entrar en pánico con un conflicto | `CONFLICT` y archivos con `<<<<<<<` | Editar, quitar marcadores, `git add`, `git commit`; o `git merge --abort` |
| 6 | Confirmar el archivo con los marcadores dentro | El proyecto queda roto aunque Git no se queje | Abre el archivo y comprueba que no queda `<<<<<<<`, `=======` ni `>>>>>>>` |
| 7 | `git branch -d rama` y Git se niega | `error: the branch 'rama' is not fully merged` | La rama tiene commits sin fusionar: fusiónala primero; solo usa `-D` si estás seguro de que quieres descartarla |
| 8 | Poner espacios en el nombre de rama | `fatal: 'feature login' is not a valid branch name` | Usa guiones: `feature-login` |
| 9 | Repetir `checkout` justo después de `branch` en Mermaid | Es redundante, aunque no da error | `branch nueva` ya cambia de rama; solo usa `checkout` para volver a otra |
| 10 | Pensar que fast-forward y el `merge` de Mermaid son iguales | El diagrama muestra un commit de merge que Git no creó | Usa `git merge --no-ff` o dibuja el historial lineal real |
| 11 | Fusionar una rama ya fusionada | `Already up to date` | No es un error; comprueba el historial con `git log --graph --all --oneline` |

---

## 9. Ejercicios

### Ejercicio 1 · Escribe los comandos

Escribe la secuencia de comandos para:

1. Crear la rama `feature-buscador` y cambiarte a ella.
2. Hacer dos commits en esa rama (inventa mensajes adecuados).
3. Volver a `main`.
4. Fusionar la rama forzando commit de merge con el mensaje `merge: integra buscador`.
5. Etiquetar la versión como `v0.3` con etiqueta anotada.
6. Borrar la rama local.

<details>
<summary>Ver solución</summary>

```bash
git switch -c feature-buscador
# editar archivos y confirmar dos veces
git add .
git commit -m "feat: añade caja de búsqueda"
git add .
git commit -m "test: prueba búsqueda sin resultados"
git switch main
git merge --no-ff feature-buscador -m "merge: integra buscador"
git tag -a v0.3 -m "Versión 0.3 con buscador"
git branch -d feature-buscador
```

</details>

### Ejercicio 2 · Interpreta el diagrama

```mermaid
gitGraph
    commit id: "Inicio"
    branch feature-menu
    commit id: "feat: menú"
    commit id: "fix: enlace"
    checkout main
    commit id: "docs: README"
    commit id: "chore: CI"
    merge feature-menu id: "merge: menú" tag: "v0.3"
    checkout feature-menu
    commit id: "refactor: limpieza"
```

Responde:

1. ¿Cuántos commits hay en `main` antes del merge (sin contar el merge)? ¿Y cuántos en `feature-menu`?
2. ¿Qué dos commits tiene `main` que no estaban cuando se creó la rama?
3. ¿Cuántos commits hay en total, contando el merge?
4. ¿La rama `feature-menu` está fusionada completamente en `main` al final del diagrama? ¿Por qué?
5. ¿Qué diferencia hay entre este merge y un fast-forward?

<details>
<summary>Ver solución</summary>

1. En `main` hay **3 commits** antes del merge: «Inicio», «docs: README» y «chore: CI». En `feature-menu` hay **2 commits propios**: «feat: menú» y «fix: enlace» (además del ancestro común «Inicio»).
2. «docs: README» y «chore: CI».
3. 7: Inicio, feat menú, fix enlace, docs README, chore CI, merge y refactor limpieza.
4. **No**: después del merge se hace `checkout feature-menu` y se añade «refactor: limpieza» solo a esa rama. `main` no contiene ese último commit.
5. En un fast-forward no habría commit de merge ni bifurcación visible: `main` simplemente avanzaría hasta el último commit de `feature-menu`. Aquí hay un merge de tres vías (con commit de merge) porque ambas ramas avanzaron.

</details>

### Ejercicio 3 · Del guion al diagrama

Dibuja el `gitGraph` resultante:

- `main`: commits «Inicio» y «Estructura».
- Se crea `feature-carrito` desde `main`.
- En `feature-carrito`: «feat: carrito» y «fix: total».
- Mientras tanto, en `main`: «docs: guía».
- Se fusiona `feature-carrito` en `main` con `--no-ff`, con id `"merge: carrito"` y etiqueta `v0.4`.
- Después se borra la rama (no cambia el dibujo).

<details>
<summary>Ver solución</summary>

```mermaid
gitGraph
    commit id: "Inicio"
    commit id: "Estructura"
    branch feature-carrito
    commit id: "feat: carrito"
    commit id: "fix: total"
    checkout main
    commit id: "docs: guía"
    merge feature-carrito id: "merge: carrito" tag: "v0.4"
```

</details>

### Ejercicio 4 · Resuelve el conflicto

Durante `git merge --no-ff feature-precio`, `index.html` queda así:

```html
<section>
  <h2>Precios</h2>
<<<<<<< HEAD
  <p>Desde 10 € al mes.</p>
=======
  <p>Desde 12 € al mes. IVA incluido.</p>
  <p>Primer mes gratis.</p>
>>>>>>> feature-precio
</section>
```

Y `git status -s` muestra `UU index.html`.

1. ¿Qué rama es `HEAD`? ¿Qué rama se está fusionando?
2. Escribe cómo dejarías el párrafo final si quieres conservar el precio de `feature-precio` y la aclaración de que el primer mes es gratis, pero manteniendo el texto «IVA incluido».
3. ¿Qué comandos ejecutarías para completar el merge? ¿Y para cancelarlo?

<details>
<summary>Ver solución</summary>

1. `HEAD` es la rama actual, normalmente `main` si lanzaste el merge desde ahí. Se está fusionando `feature-precio`.
2. Una posible resolución (borrando los tres marcadores):

```html
<section>
  <h2>Precios</h2>
  <p>Desde 12 € al mes. IVA incluido.</p>
  <p>Primer mes gratis.</p>
</section>
```

3. Para completar:

```bash
git add index.html
git commit -m "merge: integra rama de precios"
# o: git merge --continue
```

Para cancelar antes de confirmar:

```bash
git merge --abort
```

</details>

### Ejercicio 5 · Fast-forward o merge commit

Un compañero hace:

```bash
git switch -c feature-ayuda
# dos commits en feature-ayuda
git switch main
git merge feature-ayuda
```

Y luego dibuja:

```mermaid
gitGraph
    commit id: "Inicio"
    branch feature-ayuda
    commit id: "docs: ayuda 1"
    commit id: "docs: ayuda 2"
    checkout main
    merge feature-ayuda
```

Explica si el diagrama es fiel al resultado real y cómo lo arreglarías.

<details>
<summary>Ver solución</summary>

No es fiel si `main` no recibió commits mientras tanto: el merge sería **fast-forward**, sin commit de merge. El historial real sería lineal:

```text
* docs: ayuda 2 (HEAD -> main, feature-ayuda)
* docs: ayuda 1
* Inicio
```

Para que el diagrama coincida con la realidad hay dos opciones:

1. En el repositorio, usar `git merge --no-ff feature-ayuda` para crear de verdad el commit de merge.
2. En el diagrama, dibujar el resultado lineal sin `branch`/`merge`, o representar la rama y anotar que el merge fue fast-forward.

</details>

### Ejercicio 6 · Detecta los errores

Corrige las siguientes situaciones:

1. Un alumno ejecuta `git branch feature-x`, hace `git add .` y `git commit -m "feat: x"`. Luego `git branch` muestra que `feature-x` está en el commit anterior y `main` tiene el commit nuevo.
2. Otro intenta `git merge feature-x` desde `feature-x` y obtiene `Already up to date`.
3. Al intentar `git branch -d feature-y`, Git responde `error: the branch 'feature-y' is not fully merged`.
4. En un archivo resuelto queda una línea `>>>>>>> feature-z`.

<details>
<summary>Ver solución</summary>

1. Creó la rama con `git branch` (solo crea) y siguió en `main`. Debe cambiar a la rama antes de trabajar: `git switch -c feature-x` desde el principio; ahora puede mover el commit con `git switch feature-x` y después reajustar `main` (por ejemplo con `git branch -f main <commit-anterior>` o `git reset --hard` si aún no ha publicado nada). Lo importante es entender el porqué.
2. Está fusionando una rama consigo misma (la rama actual es `feature-x`). Debe cambiar a la rama destino: `git switch main` y luego `git merge feature-x`.
3. `feature-y` tiene commits que no están en la rama actual. Debe fusionarla primero; si de verdad quiere descartar esos commits, `git branch -D feature-y` (con cuidado).
4. El conflicto no está terminado: queda un marcador. Hay que abrir el archivo, borrar todos los marcadores y revisar el contenido antes de `git add`.

</details>

---

## 10. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Ver ramas locales | `git branch` |
| Ver todas las ramas | `git branch -a` |
| Crear rama y cambiarme | `git switch -c nombre` |
| Crear rama sin cambiar | `git branch nombre` |
| Cambiar de rama | `git switch nombre` |
| Volver a la rama anterior | `git switch -` |
| Renombrar rama actual | `git branch -m nuevo` |
| Fusionar rama en la actual | `git merge nombre` |
| Fusionar forzando merge commit | `git merge --no-ff nombre -m "merge: ..."` |
| Etiquetar versión anotada | `git tag -a v1.0 -m "Versión 1.0"` |
| Ver historial con ramas | `git log --oneline --graph --all --decorate` |
| Ver última confirmación por rama | `git branch -vv` |
| Cancelar merge con conflicto | `git merge --abort` |
| Guardar cambios temporalmente | `git stash` / `git stash pop` |
| Borrar rama fusionada | `git branch -d nombre` |
| Borrar rama a la fuerza | `git branch -D nombre` |
| En Mermaid crear y cambiar de rama | `branch nombre` |
| En Mermaid cambiar de rama | `checkout nombre` (o `switch nombre`) |
| En Mermaid fusionar en la actual | `merge nombre` |
| En Mermaid etiquetar | `tag: "v1.0"` en un `commit` o `merge` |

> Siguiente bloque: llevar tu repositorio local a GitHub, compartirlo y colaborar con `push`, `pull` y *pull requests*.
