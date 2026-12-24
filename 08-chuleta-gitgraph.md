# 08 · Chuleta rápida de Mermaid gitGraph

> Referencia compacta de la sintaxis de `gitGraph`. Pensada para imprimir y tener al lado mientras documentas un historial.

## Esqueleto mínimo

````markdown
```mermaid
gitGraph
    commit id: "Inicio"
    branch feature-contacto
    commit id: "feat: añade contacto"
    checkout main
    commit id: "docs: README"
    merge feature-contacto tag: "v0.2"
```
````

- La primera línea del bloque es `gitGraph` (o `gitGraph LR:`, `gitGraph TB:`, `gitGraph BT:`).
- Si no indicas nada, la rama inicial se llama `main` y la orientación es `LR` (izquierda a derecha).
- Cada sentencia va en su propia línea; la indentación es opcional pero ayuda a leer.

## Sintaxis esencial

| Elemento | Sintaxis | Efecto |
|---|---|---|
| Diagrama | `gitGraph` | Inicia el diagrama en la rama `main` |
| Orientación | `gitGraph LR:` / `gitGraph TB:` / `gitGraph BT:` | Horizontal (por defecto), vertical hacia abajo o hacia arriba |
| Commit | `commit` | Nuevo commit en la rama actual |
| Commit con id | `commit id: "feat: contacto"` | Etiqueta visible del commit |
| Commit con etiqueta | `commit id: "feat: inicio" tag: "v0.1.0"` | Añade una etiqueta de versión |
| Commit resaltado | `commit id: "clave" type: HIGHLIGHT` | Rectángulo destacado |
| Commit revertido | `commit id: "Revert: ..." type: REVERSE` | Círculo con cruz |
| Commit normal | `commit id: "x" type: NORMAL` | Aspecto normal (por defecto) |
| Crear rama y cambiar | `branch feature-x` | Crea la rama desde el commit actual **y se cambia a ella** |
| Crear rama con orden | `branch feature-x order: 2` | Sitúa la rama en una posición al pintar |
| Cambiar de rama | `checkout main` o `switch main` | Mueve HEAD a una rama existente |
| Fusionar en la actual | `merge feature-x` | Fusiona `feature-x` en la rama actual y dibuja un commit de merge |
| Merge con opciones | `merge feature-x id: "merge: PR 2" tag: "v0.2" type: REVERSE` | Añade id, tag y/o tipo al commit de merge |
| Cherry-pick | `cherry-pick id: "fix-login"` | Copia a la rama actual un commit de otra rama (debe tener `id`) |
| Comentario | `%% texto` | No se dibuja |

> Importante: `branch` tiene doble efecto. En Mermaid **crea y cambia** de rama. No hace falta un `checkout` justo después. En Git real, para crear y cambiar se usa `git switch -c rama`.

## Posición de las ramas y nombres reservados

- La rama inicial se llama `main`; puedes cambiarla con configuración (`mainBranchName`).
- `branch` no puede repetir un nombre ya existente.
- Si el nombre de rama coincide con una palabra reservada, ponlo entre comillas: `branch "cherry-pick"`.
- Los `id` de commits deben ser únicos. Pueden llevar espacios, tildes, dos puntos y paréntesis si van entre comillas: `id: "feat: añade página (v1)"`.
- Los `tag` también van entre comillas: `tag: "v1.0.0"`.

## Configuración con frontmatter YAML

````markdown
```mermaid
---
title: Evolución del proyecto
config:
  gitGraph:
    rotateCommitLabel: false
    showCommitLabel: true
    showBranches: true
    mainBranchName: main
    parallelCommits: false
---
gitGraph TB:
    commit id: "feat: inicio" tag: "v0.1.0"
    commit id: "feat: catálogo"
```
````

| Opción | Valores | Para qué |
|---|---|---|
| `title` | texto | Título visible del diagrama (puede ir también fuera, como encabezado Markdown) |
| `rotateCommitLabel` | `true` (defecto) / `false` | Etiquetas rotadas 45° u horizontales |
| `showCommitLabel` | `true` (defecto) / `false` | Mostrar u ocultar los ids de commits |
| `showBranches` | `true` (defecto) / `false` | Mostrar u ocultar nombres y líneas de ramas |
| `mainBranchName` | cadena | Nombre de la rama raíz (por ejemplo `trunk`) |
| `mainBranchOrder` | número | Posición de la rama principal en el dibujo |
| `parallelCommits` | `false` (defecto) / `true` | Alinea commits de distintas ramas en vertical en lugar de escalonarlos |

> `TB` necesita Mermaid 10.3 o superior; `BT`, 11.0 o superior. Si tu visor no los reconoce, usa `LR`.

## Recetas frecuentes

### 1. Historial lineal

```mermaid
gitGraph
    commit id: "feat: crea index.html"
    commit id: "feat: añade estilos"
    commit id: "fix: corrige menú"
```

### 2. Rama de funcionalidad con merge y etiqueta

```mermaid
gitGraph
    commit id: "feat: estructura"
    branch feature-contacto
    commit id: "feat: formulario"
    commit id: "fix: validación"
    checkout main
    commit id: "docs: README"
    merge feature-contacto id: "merge: PR 2" tag: "v0.2.0"
```

### 3. Varias funcionalidades en secuencia (GitHub Flow)

```mermaid
gitGraph
    commit id: "base" tag: "v0.1.0"
    branch feature-buscador
    commit id: "feat: buscador"
    checkout main
    merge feature-buscador tag: "v0.2.0"
    branch fix-precio
    commit id: "fix: precio"
    checkout main
    merge fix-precio tag: "v0.2.1"
```

### 4. Cherry-pick

```mermaid
gitGraph
    commit id: "inicio"
    branch hotfix
    commit id: "fix-login"
    checkout main
    commit id: "docs-guia"
    cherry-pick id: "fix-login"
```

Requisitos del `cherry-pick` en Mermaid:

1. El commit debe tener un `id` definido en el `commit`.
2. El commit no puede estar ya en la rama actual.
3. La rama actual debe tener al menos un commit.
4. Si el commit origen es un merge, hay que indicar `parent: "id-padre"`.

### 5. Reversión de un commit

```mermaid
gitGraph
    commit id: "feat: login"
    commit id: "fix: importe"
    commit id: "Revert: fix importe" type: REVERSE
```

### 6. Release e hotfix (Git Flow simplificado)

```mermaid
gitGraph
    commit id: "v1.0.0" tag: "v1.0.0"
    branch develop
    commit id: "docs: guía"
    checkout main
    branch hotfix
    commit id: "fix: pago"
    checkout main
    merge hotfix id: "hotfix: v1.0.1" tag: "v1.0.1"
    checkout develop
    merge hotfix id: "merge: hotfix en develop"
```

## Del comando Git al diagrama

| Git real | Mermaid `gitGraph` |
|---|---|
| `git commit -m "feat: x"` | `commit id: "feat: x"` |
| `git reset --soft HEAD~1` y recomitear | Se resume en un solo `commit` |
| `git tag -a v1.0 -m "..."` | `commit id: "..." tag: "v1.0"` o `merge ... tag: "v1.0"` |
| `git switch -c feature-x` | `branch feature-x` |
| `git branch feature-x` (solo crear) | No hay equivalente exacto: `branch` ya cambia |
| `git switch main` | `checkout main` o `switch main` |
| `git merge feature-x` | `merge feature-x` |
| `git merge --no-ff feature-x -m "merge: x"` | `merge feature-x id: "merge: x"` |
| `git cherry-pick HASH` | `cherry-pick id: "id-del-commit"` |
| `git revert HASH` | `commit id: "Revert: ..." type: REVERSE` |
| `git log --oneline --graph --all --decorate` | Fuente para escribir el diagrama a mano |

## Qué no debes hacer

| Error | Por qué falla o engaña | Correcto |
|---|---|---|
| `branch x` seguido de `commit` creyendo que sigues en `main` | `branch` ya cambia de rama | Si quieres trabajar en `x`, escribe el `commit` ahí; si no, `branch` no es lo que buscabas |
| `branch x` y luego `branch x` otra vez | Nombre de rama duplicado | Crea cada rama una sola vez |
| `merge x` estando en `x` | No se puede fusionar una rama consigo misma; error | `checkout main` antes de `merge x` |
| `merge x` sin haber creado `x` | La rama no existe | `branch x` antes |
| `checkout x` sin haber creado `x` | La rama no existe | `branch x` para crearla; `checkout` solo para volver a una existente |
| `cherry-pick id: "x"` sin `id` en el commit origen | Error de sintaxis | Añade `id: "x"` al `commit` que quieres copiar |
| Poner `tag` en un commit que no es el de la versión | El diagrama miente | Etiqueta en el commit/merge correcto; en Git real: `git tag` |
| Dibujar `merge` cuando en Git fue fast-forward o squash | El diagrama muestra un commit de merge que no existe | Dibuja la línea recta resultante o usa `--no-ff` en Git |
| Intentar dibujar conflictos, staging o autores | `gitGraph` no lo soporta | Usa `flowchart`, `sequenceDiagram` o una tabla |
| Un diagrama con 50 commits | Ilegible | Resume por hitos o versiones |

## Plantilla para documentar un hito

````markdown
## Versión X.Y.Z · Nombre del hito

Contexto breve: qué se hizo y por qué.

```mermaid
gitGraph
    commit id: "commit base"
    branch feature-nombre
    commit id: "feat: ..."
    commit id: "fix: ..."
    checkout main
    commit id: "docs: ..."
    merge feature-nombre id: "merge: PR N" tag: "vX.Y.Z"
```

- Decisión 1: por qué se creó la rama.
- Decisión 2: por qué se fusionó así.
- Fecha y enlace a la PR o al commit real.
````
