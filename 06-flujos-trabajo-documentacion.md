# 06 · Flujos de trabajo y documentación con gitGraph

> **Objetivo del bloque:** elegir un flujo de ramas adecuado al proyecto y documentarlo con diagramas `gitGraph` claros, útiles y fieles a la realidad.

## Índice del bloque

1. [¿Qué es un flujo de trabajo?](#1-qué-es-un-flujo-de-trabajo)
2. [GitHub Flow](#2-github-flow)
3. [Git Flow](#3-git-flow)
4. [Trunk-based development](#4-trunk-based-development)
5. [Comparativa y cómo elegir](#5-comparativa-y-cómo-elegir)
6. [Documentar con gitGraph](#6-documentar-con-gitgraph)
7. [Del git log real al diagrama](#7-del-git-log-real-al-diagrama)
8. [Límites de gitGraph](#8-límites-de-gitgraph)
9. [Buenas prácticas de documentación](#9-buenas-prácticas-de-documentación)
10. [Cópialo tú: documenta un historial](#10-cópialo-tú-documenta-un-historial)
11. [Errores típicos](#11-errores-típicos)
12. [Ejercicios](#12-ejercicios)
13. [Chuleta del bloque](#13-chuleta-del-bloque)

---

## 1. ¿Qué es un flujo de trabajo?

Un **flujo de trabajo** (*workflow*) es el conjunto de reglas acordadas por un equipo para usar Git:

- Qué ramas existen y para qué sirve cada una.
- De qué rama se parte y a qué rama se fusiona cada cambio.
- Quién revisa y quién fusiona.
- Cuándo se etiqueta una versión.
- Cómo se publica o despliega.

No hay un flujo único mejor para todo: depende del tamaño del equipo, de la frecuencia con que publicáis y de si el producto tiene varias versiones mantenidas a la vez. Lo importante es que **el equipo lo conozca y que el repositorio lo refleje**. Y ahí es donde `gitGraph` brilla: es la forma más compacta de explicar el flujo en un README o en un `CONTRIBUTING.md`.

---

## 2. GitHub Flow

Es el flujo más sencillo y el más usado en proyectos web con despliegue continuo.

### Reglas

1. `main` **siempre está en un estado desplegable**.
2. Para cualquier cambio se crea una rama corta desde `main`.
3. Se hacen commits en la rama y se sube.
4. Se abre una *pull request* para revisar y ejecutar pruebas.
5. Se fusiona en `main` (normalmente con merge commit) y se despliega.
6. La rama se borra.

No hay rama `develop` ni ramas `release` permanentes. Las versiones se marcan con etiquetas (`v0.2`, `v0.3`…) cuando interesa.

```mermaid
gitGraph
    commit id: "feat: inicio" tag: "v0.1"
    branch feature-contacto
    commit id: "feat: contacto"
    commit id: "fix: estilos"
    checkout main
    commit id: "docs: README"
    merge feature-contacto id: "merge: PR 2" tag: "v0.2"
    branch fix-precio
    commit id: "fix: precio"
    checkout main
    merge fix-precio id: "merge: PR 3" tag: "v0.2.1"
```

| Ventajas | Inconvenientes |
|---|---|
| Muy fácil de entender y aplicar | No pensado para mantener varias versiones antiguas a la vez |
| Ramas cortas: menos conflictos | Requiere cierta disciplina de pruebas y despliegue |
| Encaja con PR, CI/CD y despliegue continuo | Si `main` se rompe, todo el equipo se para |
| El historial cuenta la historia de cada PR | Demasiadas ramas largas lo estropean |

> En este curso y en el taller usaremos GitHub Flow simplificado, con `merge --no-ff` para que el historial y `gitGraph` coincidan.

---

## 3. Git Flow

Es un modelo más estructurado, pensado para productos con **versiones** y ciclos de publicación planificados (aplicaciones de escritorio, librerías, sistemas con soporte a varias versiones).

### Ramas principales

| Rama | Para qué | ¿Se borra? |
|---|---|---|
| `main` | Solo versiones publicadas y estables | Nunca |
| `develop` | Integración continua de lo que será la próxima versión | Nunca |

### Ramas de apoyo

| Rama | Sale de | Se fusiona en | Para qué |
|---|---|---|---|
| `feature-*` | `develop` | `develop` | Nueva funcionalidad |
| `release-*` | `develop` | `main` (con tag) y `develop` | Preparar y estabilizar una versión |
| `hotfix-*` | `main` | `main` (con tag) y `develop` | Corregir un error urgente en producción |

### Diagrama del flujo

```mermaid
gitGraph
    commit id: "inicio" tag: "v0.1"
    branch develop
    commit id: "docs: guía"
    branch feature-login
    commit id: "feat: login"
    commit id: "test: login"
    checkout develop
    merge feature-login id: "merge: login"
    branch release-1.0
    commit id: "chore: versión 1.0"
    checkout main
    merge release-1.0 id: "release: v1.0" tag: "v1.0"
    branch hotfix-1.0.1
    commit id: "fix: login"
    checkout main
    merge hotfix-1.0.1 id: "hotfix: v1.0.1" tag: "v1.0.1"
    checkout develop
    merge release-1.0 id: "merge: release en develop"
    merge hotfix-1.0.1 id: "merge: hotfix en develop"
```

Fíjate en los puntos clave:

- `main` solo recibe merges de `release-*` o `hotfix-*` y un tag por versión.
- `develop` recibe las funcionalidades y también debe recibir la release y el hotfix para no perderlos en la próxima versión. **Olvidar esto es el error clásico de Git Flow.**
- El hotfix sale de `main` (que tenía el tag `v1.0`), no de `develop`, para arreglar exactamente lo que está en producción.
- `release-1.0` primero se fusiona en `main` y luego en `develop`. Así `develop` no se queda sin los ajustes de la release.

| Ventajas | Inconvenientes |
|---|---|
| Muy claro para versiones y soporte a producción | Más complejo: más ramas y más merges |
| Los hotfix llegan rápido a `main` sin mezclar trabajo en curso | Ramas de larga vida (`develop`) → conflictos frecuentes |
| Encaja con releases planificadas y versionado estricto | Excesivo para una web pequeña o un proyecto de clase |
| Mucha documentación y herramientas lo conocen | Requiere disciplina del equipo para no dejar ramas colgando |

---

## 4. Trunk-based development

En su versión más estricta, todo el mundo integra en una única rama principal (*trunk*, normalmente `main`) **varias veces al día**. Las ramas, si existen, duran horas o como mucho un día.

- Las funcionalidades incompletas se protegen con **feature flags** (interruptores en el código) en lugar de con ramas largas.
- Se apoya en pruebas automáticas y CI/CD muy rápidos.
- Se publica desde `main` con etiquetas o desde la propia canalización.

```mermaid
gitGraph
    commit id: "base"
    branch fix-sesion
    commit id: "fix: sesión"
    checkout main
    merge fix-sesion tag: "v1.2.1"
    commit id: "feat: buscador (flag)"
    commit id: "feat: filtros (flag)"
    commit id: "chore: activa filtros"
```

| Ventajas | Inconvenientes |
|---|---|
| Integración continua real y menos conflictos | Exige mucha disciplina, pruebas y automatización |
| Entregas muy frecuentes | Necesitas feature flags y saber usarlos bien |
| Historial lineal y simple | Si no hay CI, es arriesgado |

> En equipos pequeños con buen CI, trunk-based o GitHub Flow simplificado suelen funcionar mejor que un Git Flow completo.

---

## 5. Comparativa y cómo elegir

| Criterio | GitHub Flow | Git Flow | Trunk-based |
|---|---|---|---|
| Ramas principales | `main` | `main` y `develop` | `main` |
| Ramas de apoyo | Ramas de funcionalidad cortas | `feature`, `release`, `hotfix` | Ramas muy cortas o ninguna |
| Complejidad | Baja | Alta | Media (alta disciplina) |
| Frecuencia de despliegue | Alta | Planificada | Muy alta |
| Varias versiones en producción | Se gestiona con tags y ramas de soporte puntuales | Sí, es su objetivo | Se gestiona con tags y despliegues selectivos |
| Riesgo principal | `main` rota si faltan pruebas | Conflictos por ramas largas y merges olvidados | Falta de automatización |
| Uso típico | Web, SaaS, startups, proyectos de clase | Software con releases, productos con mantenimiento | Equipos con CI/CD maduro |

### Recomendación para el aula

1. Empieza con **GitHub Flow** (ramas cortas + PR + merges con `--no-ff`). Es suficiente para aprender ramas, conflictos, PR y documentación.
2. Presenta **Git Flow** como alternativa cuando el proyecto tiene versiones que mantener.
3. Menciona **trunk-based** para que sepan que existe y que es la práctica de muchos equipos actuales.
4. Lo importante no es memorizar el diagrama, sino saber **justificar** por qué eliges un flujo.

---

## 6. Documentar con gitGraph

`gitGraph` permite dibujar el flujo y los hitos del proyecto como parte de la documentación. Es útil para:

| Documento | Qué documentar |
|---|---|
| `README.md` | Diagrama del flujo de ramas adoptado y estado de versiones |
| `CONTRIBUTING.md` | Cómo crear una rama, abrir PR y fusionar |
| `docs/historial.md` | La evolución del proyecto por hitos (no todo el historial) |
| Descripción de una PR | Cómo encaja el cambio en el flujo cuando es complejo |
| `CHANGELOG.md` o notas de versión | Etiquetas y merges de release |
| Apuntes, trabajos y memoria de prácticas | Explicar cómo se ha trabajado en equipo |

### Un ejemplo de `docs/historial.md`

````markdown
# Historial del proyecto Mi Portafolio

## Versión 1.0 · Integración de contacto

```mermaid
gitGraph
    commit id: "feat: estructura"
    branch feature-contacto
    commit id: "feat: formulario" type: HIGHLIGHT
    commit id: "fix: validación"
    checkout main
    commit id: "docs: README"
    merge feature-contacto id: "merge: PR 2" tag: "v1.0.0"
```

- `feature-contacto` salió de `main` después de «feat: estructura».
- Se abrió la PR 2 con dos commits; la revisión detectó un error de validación que se corrigió en la misma rama.
- Se fusionó con merge commit y se etiquetó `v1.0.0` el 15/12/2026.
````

### Opciones útiles de presentación

```mermaid
---
title: Flujo de una release
config:
  gitGraph:
    rotateCommitLabel: false
---
gitGraph LR:
    commit id: "inicio"
    branch release-1.0
    commit id: "prepara versión"
    checkout main
    merge release-1.0 tag: "v1.0.0"
```

| Opción | Dónde | Para qué |
|---|---|---|
| `title:` | Frontmatter YAML | Título visible del diagrama |
| `gitGraph LR:` / `TB:` / `BT:` | Tras `gitGraph` | Izquierda-derecha (por defecto), arriba-abajo o abajo-arriba |
| `rotateCommitLabel: false` | `config.gitGraph` | Etiquetas horizontales, más legibles si son cortas |
| `showCommitLabel: false` | `config.gitGraph` | Oculta etiquetas (útil para muchas ramas sin texto) |
| `showBranches: false` | `config.gitGraph` | Oculta nombres de ramas |
| `mainBranchName: "trunk"` | `config.gitGraph` | Cambia el nombre de la rama inicial por defecto |

> `TB` está disponible desde Mermaid 10.3 y `BT` desde 11.0. Si tu visor no los reconoce, usa `LR` (por defecto). El frontmatter YAML con `title` y `config` puede no funcionar en versiones muy antiguas: en ese caso pon el título como encabezado Markdown fuera del bloque.

---

## 7. Del git log real al diagrama

El diagrama debe salir de la realidad del repositorio, no de la imaginación. Estas son las fuentes:

```bash
git log --oneline --graph --all --decorate
git log --oneline --graph --all --decorate --date=short --format="%h %ad %d %s"
git log --stat --oneline
git show-ref --heads --tags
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

| En el `git log` | En `gitGraph` |
|---|---|
| `* 5c4b3a2 feat: crea página inicial` | `commit id: "feat: página inicial"` |
| `* 2c3b4a1 docs: actualiza README` | `commit id: "docs: README"` |
| La rama `feature-contacto` nace tras `2c3b4a1` | `branch feature-contacto` después de ese commit |
| `7d6e5f4`, `9a8b7c6` están solo en la rama | `commit` mientras la rama actual es `feature-contacto` |
| `(HEAD -> main, tag: v1.0)` en el merge | `checkout main` + `merge feature-contacto ... tag: "v1.0"` |
| `(origin/feature-contacto)` | No se dibuja: es una referencia remota |
| Hashes | No son obligatorios; pueden ir en el `id` si aportan valor |

**No existe un conversor automático fiable de `git log` a `gitGraph`**: Mermaid no lee tu repositorio. Tú resumes, ordenas y decides qué es relevante. Para que el diagrama sea fiel:

- Escribe los commits en orden cronológico (del más antiguo al más reciente).
- Coloca cada `commit` después de la rama en la que se hizo.
- No olvides los `checkout` antes de cambiar de rama.
- Comprueba que cada `merge` coincide con un merge real (o con una PR fusionada).
- Si una PR se fusionó con **Squash**, no dibujes la rama con su merge: dibuja un único commit en `main`.
- Si una PR se fusionó con **Rebase**, dibuja la línea recta resultante.

---

## 8. Límites de gitGraph

Conviene conocerlos para no pedirle al diagrama lo que no puede dar:

| No puede representar | Alternativa |
|---|---|
| Directorio de trabajo, staging ni `git status` | `flowchart` o una tabla |
| Conflictos y su resolución | `flowchart` + explicación en texto |
| Autores, fechas reales, mensajes completos ni hashes reales | Incluir hash corto en el `id` o enlazar al commit; usar tabla aparte |
| El estado remoto (`origin/main`, ramas remotas, tracking) | `sequenceDiagram` o tabla |
| `rebase`, `reset`, `reflog` ni la historia reescrita | Explicar en texto; dibujar solo el resultado final |
| Merges de más de dos ramas (*octopus merge*) | Evitarlos en la documentación o resumirlos |
| Fast-forward real | Mermaid dibuja siempre un commit de merge al usar `merge`; usar `--no-ff` en Git o dibujar el resultado lineal |
| Revisión de PR, comentarios, checks | `sequenceDiagram` o lista de pasos |
| Más de 8 colores de rama personalizados | Reutiliza el tema por defecto o limita el número de ramas del diagrama |
| Un historial enorme | Resumir por hitos: un diagrama por versión o por flujo |

> `gitGraph` es un **modelo didáctico y de comunicación**. La fuente de verdad sigue siendo el repositorio (`git log`), no el diagrama.

---

## 9. Buenas prácticas de documentación

1. **Un diagrama, una idea.** No mezcles el flujo completo de la empresa con el detalle de una PR concreta.
2. **Título y contexto.** Encabeza con un título («Flujo de ramas del proyecto», «Release 1.0») y añade 2–4 líneas explicando qué se ve.
3. **Etiquetas cortas.** El `id` del commit debe leerse bien: `feat: contacto` mejor que toda la frase del commit. Si las etiquetas son largas, usa `rotateCommitLabel: false` o acórtalas.
4. **Resalta lo importante.** `type: HIGHLIGHT` para el commit clave, `type: REVERSE` para un `revert`, `tag:` para versiones.
5. **Coherencia con el repositorio.** Antes de publicar el diagrama, compara con `git log --graph --oneline --all --decorate`.
6. **Actualiza o retira.** Un diagrama desactualizado es peor que no tenerlo: si cambia el flujo, cambia el diagrama en la misma PR.
7. **No inventes commits ni tags.** Si todavía no existe la versión, no la etiquetes en el diagrama.
8. **Complementa con texto.** Explica el porqué de la decisión, no solo el dibujo.
9. **Piensa en quien llega nuevo.** ¿Entendería el flujo en un minuto sin conocer el proyecto?
10. **No lo uses para todo.** Para el estado de un archivo o un conflicto, un flowchart o una tabla es más claro.

---

## 10. Cópialo tú: documenta un historial

### Parte A · Prueba el diagrama completo

Pega este diagrama en [mermaid.live](https://mermaid.live) o en un `.md` de VS Code:

````markdown
```mermaid
---
title: Evolución del proyecto Mi Portafolio
config:
  gitGraph:
    rotateCommitLabel: false
---
gitGraph TB:
    commit id: "feat: inicio" tag: "v0.1.0"
    branch feature-contacto
    commit id: "feat: formulario" type: HIGHLIGHT
    commit id: "fix: validación"
    checkout main
    commit id: "docs: README"
    merge feature-contacto id: "merge: PR 2" tag: "v0.2.0"
    branch release-1.0
    commit id: "chore: prepara v1.0"
    branch hotfix-login
    commit id: "fix: login"
    checkout release-1.0
    cherry-pick id: "fix: login"
    checkout main
    merge release-1.0 id: "release: v1.0" tag: "v1.0.0"
    commit id: "Revert: banner" type: REVERSE
```
````

Localiza en el dibujo:

- Una rama que nace de `main` (`feature-contacto`) y vuelve a integrarse con un merge etiquetado.
- Un commit resaltado (`feat: formulario`).
- Un *cherry-pick* de `fix: login` desde `hotfix-login` hacia `release-1.0`.
- Un commit de liberación (`release: v1.0`) que integra `release-1.0` en `main` y crea la etiqueta `v1.0.0`.
- Un commit de reversión (`Revert: banner`).

### Parte B · Escribe tu `docs/historial.md`

En el repositorio `lab-ramas` del bloque 03 (o en tu proyecto del taller), crea la carpeta `docs` y un archivo `docs/historial.md` que contenga:

1. Un título y un párrafo de contexto (qué proyecto es y qué se documenta).
2. Un diagrama `gitGraph` con la historia **resumida** de tu repositorio: como mínimo un commit inicial, una rama de funcionalidad, un merge y una etiqueta.
3. Un apartado «Decisiones» con 3–5 viñetas que expliquen por qué se hicieron así las ramas y los merges.
4. La salida real de `git log --oneline --graph --all --decorate` dentro de un bloque de código.

Ejemplo de estructura:

````markdown
# Historial de `lab-ramas`

Este proyecto es una práctica de ramas y conflictos...

## Diagrama del flujo

```mermaid
gitGraph
    commit id: "feat: crea index"
    branch feature-contacto
    commit id: "feat: contacto"
    checkout main
    commit id: "docs: personaliza portada"
    merge feature-contacto id: "merge: integra contacto" tag: "v0.2"
```

## Decisiones

- Se creó `feature-contacto` para aislar la página de contacto...
- El merge usó `--no-ff` para conservar la bifurcación...
- Se etiquetó `v0.2` en el commit de integración...

## Salida real de git log

```text
...
```
````

Después añade `docs/historial.md` con `git add docs/historial.md`, haz commit y comprueba que se renderiza en VS Code.

<details>
<summary>Ver una solución orientativa</summary>

Para el repositorio `lab-ramas` del bloque 03, un `docs/historial.md` válido podría ser:

````markdown
# Historial de `lab-ramas`

Práctica de ramas y resolución de conflictos del módulo de Git.

## Diagrama del flujo

```mermaid
gitGraph
    commit id: "feat: crea index"
    branch feature-contacto
    commit id: "feat: contacto"
    checkout main
    commit id: "docs: personaliza portada"
    merge feature-contacto id: "merge: integra contacto" tag: "v0.2"
```

## Decisiones

- La rama `feature-contacto` nació de `main` tras el commit inicial.
- En `main` se personalizó la portada mientras se trabajaba en la rama; por eso
  el merge fue de tres vías y requirió resolver un conflicto en `index.html`.
- Se usó `git merge --no-ff` para dejar constancia de la integración en el
  historial, aunque el merge ya era de tres vías.
- La etiqueta anotada `v0.2` marca la primera versión con página de contacto.

## Salida real de git log

```text
*   c4d5e6f (HEAD -> main, tag: v0.2) merge: integra página de contacto
|\
| * 9a8b7c6 feat: añade contacto y actualiza portada
* | 2c3b4a1 docs: personaliza portada
|/
* 5c4b3a2 feat: crea index.html
```
````

Los hashes son ficticios: en tu repositorio serán distintos. Lo importante es que el diagrama coincida con la salida real y que las decisiones se expliquen.

</details>

---

## 11. Errores típicos

| # | Error | Por qué es un problema | Cómo evitarlo |
|---|---|---|---|
| 1 | Olvidar fusionar `release` o `hotfix` en `develop` en Git Flow | La próxima release parte de `develop` sin el arreglo: el bug reaparece | Tras cada release/hotfix, merge también en `develop`; compruébalo con `git log --all --graph` |
| 2 | Ramas de funcionalidad que duran semanas | Conflictos enormes y merges dolorosos | Ramas cortas, commits pequeños, integrar a menudo |
| 3 | Trabajar directo en `main` en un equipo con PR | Saltas revisiones y puedes romper la rama estable | Protege `main` y trabaja siempre en ramas para Pull Requests |
| 4 | PR gigantes con decenas de archivos | Nadie las revisa bien | PR pequeñas y enfocadas en una sola idea |
| 5 | Dibujar un historial «ideal» que no coincide con el repositorio | La documentación engaña a quien la lee | Copia la estructura de `git log --graph --oneline --all --decorate` |
| 6 | Inventar tags o commits en el diagrama | Parece que hay versiones que no existen | Etiqueta en Git primero (`git tag`), luego dibuja |
| 7 | Poner el `merge` antes de `checkout main` en Mermaid | El merge se hace en la rama equivocada y el dibujo cuenta otra historia | Revisa siempre la rama actual antes de `merge` |
| 8 | Confundir Squash/PR con un merge de rama | El diagrama muestra una bifurcación que GitHub no creó | Según la opción de fusión, dibuja un commit lineal o un merge real |
| 9 | Meter 40 commits en un solo `gitGraph` | El diagrama es ilegible y nadie lo mira | Resume por hitos o versiones; un diagrama por idea |
| 10 | Elegir Git Flow para una landing de clase | Demasiadas ramas y merges para un equipo de una persona | Usa GitHub Flow o trunk-based simplificado y justifícalo |
| 11 | Pensar que `gitGraph` se genera solo desde Git | Pierdes tiempo buscando una función que no existe | Es un diagrama manual de Mermaid; parte del `git log` real |
| 12 | No actualizar el diagrama cuando cambia el flujo | Documentación obsoleta | Actualiza el diagrama en la misma PR que cambia el flujo |

---

## 12. Ejercicios

### Ejercicio 1 · Elige el flujo

Relaciona cada situación con el flujo más adecuado (GitHub Flow, Git Flow o trunk-based) y justifica brevemente:

1. Una startup publica su web varias veces al día y trabaja con PR pequeñas.
2. Una empresa mantiene una aplicación de escritorio con versiones 1.0, 1.1 y 2.0 en soporte, y necesita hotfix urgentes.
3. Un equipo con excelente CI/CD integra cambios en `main` varias veces al día y usa feature flags.
4. Un ciclo formativo hace un proyecto de 3 semanas en equipo con una única entrega final y quiere practicar PR.

<details>
<summary>Ver solución</summary>

1. **GitHub Flow**: `main` desplegable, ramas cortas y PR.
2. **Git Flow**: `release-*` y `hotfix-*` permiten mantener varias versiones y corregir producción sin mezclar desarrollo.
3. **Trunk-based**: una sola rama principal, integración frecuente y feature flags.
4. **GitHub Flow** (simplificado): es suficiente para practicar ramas, PR y merges sin la complejidad de Git Flow. También sería aceptable trunk-based si el equipo es muy disciplinado, pero GitHub Flow encaja mejor con el aula.

</details>

### Ejercicio 2 · Dibuja un GitHub Flow

Dibuja el `gitGraph` de este proceso:

- En `main` hay dos commits: «feat: inicio» (etiqueta `v0.1.0`) y «docs: README».
- Se crea `feature-buscador` desde `main`.
- En la rama: «feat: buscador» y «test: búsqueda».
- En `main`, mientras tanto: «chore: configura CI».
- Se fusiona la PR con merge commit, id `"merge: PR 5"`, etiqueta `v0.2.0`.

<details>
<summary>Ver solución</summary>

```mermaid
gitGraph
    commit id: "feat: inicio" tag: "v0.1.0"
    commit id: "docs: README"
    branch feature-buscador
    commit id: "feat: buscador"
    commit id: "test: búsqueda"
    checkout main
    commit id: "chore: configura CI"
    merge feature-buscador id: "merge: PR 5" tag: "v0.2.0"
```

</details>

### Ejercicio 3 · Mini Git Flow

Dibuja un `gitGraph` que muestre:

- `main` con el commit «versión 1.0» etiquetado `v1.0.0`.
- Se crea `hotfix-pago` desde `main`.
- En `hotfix-pago`: «fix: pago».
- Se fusiona en `main` con id `"hotfix: v1.0.1"` y etiqueta `v1.0.1`.
- Existe una rama `develop` (creada antes del hotfix) que debe recibir también el hotfix.

<details>
<summary>Ver solución</summary>

```mermaid
gitGraph
    commit id: "versión 1.0" tag: "v1.0.0"
    branch develop
    commit id: "docs: guía"
    checkout main
    branch hotfix-pago
    commit id: "fix: pago"
    checkout main
    merge hotfix-pago id: "hotfix: v1.0.1" tag: "v1.0.1"
    checkout develop
    merge hotfix-pago id: "merge: hotfix en develop"
```

`develop` sale de `main` en `v1.0.0`; el hotfix sale de `main` y se fusiona tanto en `main` como en `develop`. En un Git Flow completo, `develop` tendría además las funcionalidades en curso.

</details>

### Ejercicio 4 · Del `git log` al `gitGraph`

Convierte esta salida en un diagrama:

```text
*   8a7b6c5 (HEAD -> main, tag: v0.2.0) merge: integra PR 3 (ofertas)
|\
| * 3d2e1f0 fix: caducidad de oferta
| * 9c8b7a6 feat: página de ofertas
|/
* 4b3a2c1 docs: guía de uso
* 1f2e3d4 feat: estructura base
```

<details>
<summary>Ver solución</summary>

```mermaid
gitGraph
    commit id: "feat: estructura base"
    commit id: "docs: guía de uso"
    branch feature-ofertas
    commit id: "feat: ofertas"
    commit id: "fix: caducidad"
    checkout main
    merge feature-ofertas id: "merge: PR 3" tag: "v0.2.0"
```

El nombre de la rama no aparece en el log, pero se deduce por la PR 3 y el contexto; usando un nombre descriptivo como `feature-ofertas` el diagrama queda más claro.

</details>

### Ejercicio 5 · Detecta los errores del diagrama

Un alumno escribe este diagrama para documentar su proyecto:

```text
gitGraph
    commit id: "Inicio"
    branch feature-contacto
    commit id: "feat: contacto"
    merge feature-contacto
    checkout main
    commit id: "docs: README"
    branch feature-contacto
    commit id: "fix: estilos"
```

Explica al menos tres problemas y escribe una versión corregida.

<details>
<summary>Ver solución</summary>

Problemas:

1. Hace `merge feature-contacto` mientras la rama actual es `feature-contacto`: está intentando fusionar una rama consigo misma; además Mermaid daría error. Debe hacer `checkout main` antes del `merge`.
2. Crea de nuevo `branch feature-contacto` cuando ya existe: Mermaid no permite crear una rama con un nombre duplicado.
3. Lo que probablemente quiere representar es que el segundo commit (`fix: estilos`) continúa en la misma rama de funcionalidad antes de fusionarla; debería hacerlo antes del merge, no después.
4. Además, `checkout main` está después del merge, cuando debería estar antes para que el merge se haga en `main`.

Versión corregida:

```mermaid
gitGraph
    commit id: "Inicio"
    branch feature-contacto
    commit id: "feat: contacto"
    commit id: "fix: estilos"
    checkout main
    commit id: "docs: README"
    merge feature-contacto id: "merge: contacto"
```

</details>

### Ejercicio 6 · Compara Squash y Merge commit

Un equipo tiene en `main` el commit «Inicio» y crea `feature-oferta` con dos commits («feat: oferta» y «fix: texto»). Después hace en `main` el commit «docs: guía».

1. Dibuja el `gitGraph` si la PR se fusiona con **Create a merge commit**.
2. Dibuja el `gitGraph` si se fusiona con **Squash and merge** (el commit squash se llama «feat: oferta de lanzamiento» y lleva etiqueta `v0.3.0`).
3. ¿Qué opción conserva el historial de la rama y cuál lo simplifica?

<details>
<summary>Ver solución</summary>

1. Merge commit:

```mermaid
gitGraph
    commit id: "Inicio"
    branch feature-oferta
    commit id: "feat: oferta"
    commit id: "fix: texto"
    checkout main
    commit id: "docs: guía"
    merge feature-oferta id: "merge: PR oferta" tag: "v0.3.0"
```

2. Squash and merge:

```mermaid
gitGraph
    commit id: "Inicio"
    commit id: "docs: guía"
    commit id: "feat: oferta de lanzamiento" tag: "v0.3.0"
```

3. **Merge commit** conserva los dos commits originales y deja ver la bifurcación. **Squash** los junta en un único commit lineal en `main`; el historial es más simple pero se pierde el detalle de la rama. **Rebase and merge** también daría una línea recta, pero conservando los dos commits reaplicados.

</details>

### Ejercicio 7 · Documenta tu propio repositorio

Usa tu repositorio del bloque 03 o el del taller:

1. Ejecuta `git log --oneline --graph --all --decorate`.
2. Escribe `docs/historial.md` con un título, un párrafo de contexto, un diagrama `gitGraph` resumido y la salida real del log.
3. Comprueba que el diagrama renderiza en VS Code y que coincide con el historial real.
4. Haz commit y súbelo si tienes remoto.

<details>
<summary>Ver solución orientativa</summary>

No hay una única solución: depende de tu historial. Una buena entrega debe cumplir:

- El número y orden de commits del diagrama coincide con los hitos reales del log.
- Se ven al menos una rama, un merge y una etiqueta.
- El `id` de los commits es legible y coherente con los mensajes reales.
- El texto explica por qué se usó esa rama y ese tipo de merge.
- No aparecen commits, etiquetas ni ramas inventadas.
- La salida real de `git log` está incluida y es coherente con el diagrama.

Ejemplo de comprobación rápida: si en el log hay un merge commit, en el diagrama debe haber un `merge`; si en el log no hay merge commit (fue fast-forward o squash), no debe aparecer una bifurcación con merge.

</details>

---

## 13. Chuleta del bloque

### Flujos

| Flujo | Ramas | Cuándo usarlo |
|---|---|---|
| **GitHub Flow** | `main` + ramas cortas + PR | Web, despliegue continuo, equipos pequeños, aula |
| **Git Flow** | `main`, `develop`, `feature-*`, `release-*`, `hotfix-*` | Productos con versiones y mantenimiento |
| **Trunk-based** | `main` + ramas muy cortas o ninguna | Equipos con CI/CD maduro y feature flags |

### Documentar con gitGraph

| Necesito… | Escribo… |
|---|---|
| Título del diagrama | Frontmatter `title: ...` o encabezado Markdown |
| Orientación | `gitGraph LR:` / `TB:` / `BT:` |
| Etiquetas horizontales | `config: gitGraph: rotateCommitLabel: false` |
| Ocultar etiquetas o ramas | `showCommitLabel: false` / `showBranches: false` |
| Cambiar rama principal | `config: gitGraph: mainBranchName: "trunk"` |
| Commit normal | `commit id: "mensaje"` |
| Commit destacado | `commit id: "mensaje" type: HIGHLIGHT` |
| Commit revertido | `commit id: "mensaje" type: REVERSE` |
| Etiqueta | `commit id: "..." tag: "v1.0.0"` o `merge ... tag: "v1.0.0"` |
| Crear y cambiar de rama | `branch nombre` |
| Cambiar de rama | `checkout main` / `switch main` |
| Fusionar en la actual | `merge nombre` |
| Fusionar con id y tag | `merge nombre id: "merge: PR 3" tag: "v1.0.0"` |
| Copiar un commit | `cherry-pick id: "id-del-commit"` |
| Comentario en el código | `%% comentario` (no se dibuja) |

### Reglas de oro al documentar

1. Del más antiguo al más reciente.
2. `branch` en Mermaid ya cambia de rama; en Git real usa `git switch -c`.
3. `checkout main` **antes** de fusionar en `main`.
4. Un `merge` de Mermaid = commit de merge; si fue fast-forward o squash, no dibujes bifurcación.
5. Resume por hitos, no vuelques todo el `git log`.
6. Etiquetas solo si existen en Git (`git push origin v1.0.0` para subirlas).
7. Un diagrama desactualizado es peor que ninguno: actualízalo con el flujo.
