# GitGraph en Mermaid: recurso opcional

> **Qué es este documento:** una referencia opcional para dibujar el historial de un repositorio con Mermaid `gitGraph`. No hace falta para usar Git ni para seguir los apuntes: es un recurso para ilustrar ramas, merges y versiones en un README, en apuntes o en la documentación de un proyecto.

## Cómo ver los diagramas

Los bloques `gitGraph` se escriben dentro de un bloque Markdown con la palabra `mermaid`:

````markdown
```mermaid
gitGraph
    commit id: "Inicio"
    commit id: "Fin"
```
````

Para que se dibujen:

- En **GitHub** o **GitLab**, el archivo `.md` se renderiza automáticamente.
- En **VS Code**, pulsa `Ctrl+Shift+V`; si ves el código sin dibujar, instala la extensión **Markdown Preview Mermaid Support**.
- En el navegador, pega el código en [mermaid.live](https://mermaid.live).
- Para exportar SVG/PNG puedes usar la extensión **Mermaid Chart** o mermaid.live.

## Esqueleto mínimo

```mermaid
gitGraph
    commit id: "Inicio"
    branch feature-contacto
    commit id: "feat: añade contacto"
    checkout main
    commit id: "docs: README"
    merge feature-contacto tag: "v0.2"
```

- La primera línea es `gitGraph` (también `gitGraph LR:`, `gitGraph TB:` o `gitGraph BT:`).
- La rama inicial se llama `main` y la orientación por defecto es `LR` (izquierda a derecha).
- Cada sentencia va en su propia línea. Los textos con espacios van entre comillas.

## Sintaxis esencial

| Elemento | Sintaxis | Efecto |
|---|---|---|
| Commit | `commit` | Nuevo commit en la rama actual |
| Commit con etiqueta | `commit id: "feat: contacto"` | Texto visible del commit; debe ser único |
| Commit con versión | `commit id: "feat: inicio" tag: "v0.1.0"` | Añade una etiqueta de versión |
| Commit resaltado | `commit id: "clave" type: HIGHLIGHT` | Rectángulo destacado |
| Commit revertido | `commit id: "Revert: ..." type: REVERSE` | Círculo con cruz |
| Crear rama y cambiar | `branch feature-x` | Crea la rama desde el commit actual **y se cambia a ella** |
| Cambiar de rama | `checkout main` o `switch main` | Vuelve a una rama existente |
| Fusionar en la actual | `merge feature-x` | Fusiona `feature-x` en la rama actual y dibuja un commit de merge |
| Merge con etiqueta | `merge feature-x id: "merge: PR 2" tag: "v0.2"` | Personaliza el id y añade una etiqueta |
| Cherry-pick | `cherry-pick id: "fix-login"` | Copia a la rama actual un commit de otra rama |
| Comentario | `%% texto` | No se dibuja |
| Orientación | `gitGraph LR:` / `TB:` / `BT:` | Horizontal (por defecto), hacia abajo o hacia arriba |

> `branch` en Mermaid ya cambia de rama: no hace falta un `checkout` justo después. En Git real, el equivalente es `git switch -c nombre`.

## Ejemplos útiles

### 1. Historial lineal

```mermaid
gitGraph
    commit id: "Inicio"
    commit id: "Estructura"
    commit id: "Estilos"
    commit id: "Contenido"
```

### 2. Rama de funcionalidad con merge y versión

```mermaid
gitGraph
    commit id: "Inicio"
    commit id: "Estructura"
    branch feature-contacto
    commit id: "feat: formulario"
    commit id: "test: validación"
    checkout main
    commit id: "docs: README"
    merge feature-contacto id: "merge: PR 2" tag: "v0.2"
```

### 3. Releases y etiquetas

```mermaid
gitGraph
    commit id: "feat: inicio" tag: "v0.1.0"
    commit id: "feat: catálogo"
    branch release-1.0
    commit id: "chore: prepara v1.0.0"
    checkout main
    merge release-1.0 id: "release: v1.0.0" tag: "v1.0.0"
    commit id: "fix: texto" tag: "v1.0.1"
```

### 4. Cherry-pick

```mermaid
gitGraph
    commit id: "Inicio"
    branch hotfix
    commit id: "fix-login" type: HIGHLIGHT
    checkout main
    commit id: "docs: guía"
    cherry-pick id: "fix-login"
    commit id: "feat: contacto"
```

Reglas del `cherry-pick` en Mermaid:

1. El commit original debe tener un `id` definido.
2. Ese commit no puede estar ya en la rama actual.
3. La rama actual debe tener al menos un commit.
4. El commit copiado aparece con un icono de cereza y un id automático: no se le puede poner un `id` propio.

## Configuración opcional

Se puede añadir un bloque YAML al principio del diagrama para poner título o cambiar la presentación:

```mermaid
---
title: Evolución del proyecto
config:
  gitGraph:
    rotateCommitLabel: false
    showCommitLabel: true
    showBranches: true
---
gitGraph TB:
    commit id: "feat: inicio" tag: "v0.1.0"
    commit id: "feat: catálogo"
```

| Opción | Valores | Para qué |
|---|---|---|
| `title` | texto | Título visible del diagrama |
| `rotateCommitLabel` | `true` (defecto) / `false` | Etiquetas rotadas 45° u horizontales |
| `showCommitLabel` | `true` (defecto) / `false` | Mostrar u ocultar el id de los commits |
| `showBranches` | `true` (defecto) / `false` | Mostrar u ocultar nombres y líneas de rama |
| `mainBranchName` | cadena | Nombre de la rama raíz (por ejemplo `trunk`) |
| `parallelCommits` | `false` (defecto) / `true` | Alinear commits de distintas ramas en vertical |

> `TB` necesita Mermaid 10.3 o superior y `BT` 11.0 o superior. Si tu visor no los reconoce, usa `LR`. Si el frontmatter no funciona en una versión antigua, pon el título como encabezado Markdown fuera del bloque.

## Del historial real al diagrama

No hay un conversor automático de `git log` a `gitGraph`: Mermaid no lee tu repositorio. El diagrama se escribe a mano resumiendo lo importante. Toma la información de:

```bash
git log --oneline --graph --all --decorate
git tag -n
```

Ejemplo de salida real:

```text
*   c4d5e6f (HEAD -> main, tag: v1.0) merge: integra PR 4 (contacto)
|\
| * 9a8b7c6 fix: valida email vacío
| * 7d6e5f4 feat: añade formulario de contacto
|/
* 2c3b4a1 docs: actualiza README
* 5c4b3a2 feat: crea página inicial
```

Traducción a `gitGraph`:

```mermaid
gitGraph
    commit id: "feat: página inicial"
    commit id: "docs: README"
    branch feature-contacto
    commit id: "feat: formulario"
    commit id: "fix: valida email"
    checkout main
    merge feature-contacto id: "merge: PR 4" tag: "v1.0"
```

Pautas para que sea fiel:

- Escribe los commits del más antiguo al más reciente.
- Coloca cada `commit` después de la rama en la que se hizo.
- Haz `checkout main` antes de fusionar en `main`.
- Un `merge` en Mermaid dibuja un commit de merge. Si en Git hubo fast-forward o squash, dibuja el resultado lineal (sin bifurcación) para no representar un merge que no existió.
- Etiqueta (`tag`) solo versiones que existan de verdad en Git y se hayan subido (`git push origin v1.0`).
- Si una PR se fusionó con **Squash and merge**, representa un único commit en `main`; si fue **Rebase and merge**, una línea recta.

## Límites de `gitGraph`

| No puede representar | Cómo documentarlo |
|---|---|
| Directorio de trabajo, staging y `git status` | Un `flowchart` o una tabla |
| Conflictos y su resolución | Un `flowchart` y texto explicativo |
| Autores, fechas reales y hashes reales | Una tabla aparte o enlazar al commit; el `id` es solo una etiqueta |
| Estado remoto (`origin/main`, ramas remotas) | Un `sequenceDiagram` o una tabla |
| `rebase`, `reset`, `reflog` y otra historia reescrita | Explicarlo en texto y dibujar solo el resultado final |
| Fast-forward real | Dibujar la línea recta resultante |
| Merges de más de dos ramas | Evitarlos o resumirlos |
| Un historial enorme | Resumir por hitos o versiones; un diagrama por idea |

> `gitGraph` es un modelo para comunicar, no la fuente de verdad. La fuente de verdad es siempre el repositorio (`git log --graph`).

## Buenas prácticas

1. Un diagrama, una idea: un flujo de trabajo, una release o una integración concreta.
2. Título y dos o tres líneas de contexto; explica por qué se tomaron las decisiones.
3. Etiquetas cortas y legibles; resalta solo lo importante con `type: HIGHLIGHT` o `type: REVERSE`.
4. Comprueba el diagrama contra `git log --graph` antes de publicarlo.
5. Actualízalo cuando cambie el flujo; un diagrama obsoleto confunde más que ayuda.

## Plantillas

En [`plantillas/`](plantillas/) hay cuatro esqueletos `.mmd` listos para copiar:

- [`01-historial-lineal.mmd`](plantillas/01-historial-lineal.mmd)
- [`02-rama-feature.mmd`](plantillas/02-rama-feature.mmd)
- [`03-release-etiquetas.mmd`](plantillas/03-release-etiquetas.mmd)
- [`04-cherry-pick.mmd`](plantillas/04-cherry-pick.mmd)
