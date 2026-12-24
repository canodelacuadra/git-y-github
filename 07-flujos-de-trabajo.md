# 07 · Flujos de trabajo con ramas

> **Qué vas a aprender:** qué es un flujo de trabajo, en qué se diferencian GitHub Flow, Git Flow y trunk-based development, y cómo elegir el más adecuado según el proyecto y el equipo.

## Índice

1. [¿Qué es un flujo de trabajo?](#1-qué-es-un-flujo-de-trabajo)
2. [GitHub Flow](#2-github-flow)
3. [Git Flow](#3-git-flow)
4. [Trunk-based development](#4-trunk-based-development)
5. [Comparativa y cómo elegir](#5-comparativa-y-cómo-elegir)
6. [Problemas frecuentes](#6-problemas-frecuentes)

---

## 1. ¿Qué es un flujo de trabajo?

Un **flujo de trabajo** (*workflow*) es el conjunto de reglas acordadas por un equipo para usar Git:

- Qué ramas existen y para qué sirve cada una.
- De qué rama se parte y a qué rama se fusiona cada cambio.
- Quién revisa y quién fusiona.
- Cuándo se etiqueta una versión.
- Cómo se publica o despliega.

No hay un flujo único mejor para todo: depende del tamaño del equipo, de la frecuencia con que publiquéis y de si el producto tiene varias versiones mantenidas a la vez. Lo importante es que **el equipo lo conozca y que el repositorio lo refleje**.

> Si quieres explicar el flujo en el README o en un `CONTRIBUTING.md`, puedes acompañarlo de un diagrama. En [`recursos/gitgraph-para-documentar.md`](recursos/gitgraph-para-documentar.md) tienes una guía opcional para hacerlo con Mermaid `gitGraph`; no es necesaria para usar Git.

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

> Para la mayoría de proyectos web y prácticas, GitHub Flow simplificado con `merge --no-ff` es más que suficiente.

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

### Esquema del flujo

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
| Encaja con releases planificadas y versionado estricto | Excesivo para una web pequeña o un proyecto pequeño |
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

### Recomendación práctica

1. Empieza con **GitHub Flow** (ramas cortas + PR + merges con `--no-ff`). Es suficiente para trabajar con ramas, conflictos, PR y releases sencillas.
2. Pasa a **Git Flow** cuando el proyecto tenga versiones que mantener y necesites hotfixes sobre producción.
3. Valora **trunk-based** si el equipo tiene CI/CD maduro y despliega muchas veces al día.
4. Lo importante no es memorizar el esquema, sino saber **justificar** por qué eliges un flujo y que todo el equipo lo siga.

---

## 6. Problemas frecuentes

| Problema | Por qué es un problema | Cómo evitarlo |
|---|---|---|
| Olvidar fusionar `release` o `hotfix` en `develop` en Git Flow | La próxima release parte de `develop` sin el arreglo y el bug reaparece | Tras cada release/hotfix, fusiona también en `develop`; compruébalo con `git log --all --graph` |
| Ramas de funcionalidad que duran semanas | Acumulan conflictos y merges dolorosos | Ramas cortas, commits pequeños y fusiones frecuentes |
| Trabajar directo en `main` en un equipo con PR | Saltas revisiones y puedes romper la rama estable | Protege `main` y trabaja siempre en ramas para Pull Requests |
| Pull Requests gigantes con decenas de archivos | Nadie las revisa con atención | PR pequeñas y enfocadas en una sola idea |
| Elegir Git Flow para una web pequeña | Demasiadas ramas y merges para poco equipo | Usa GitHub Flow o trunk-based y justifícalo |
| Mezclar varios flujos a la vez sin acuerdo | Cada persona entiende las ramas de una forma distinta | Acuerda el flujo en el README o `CONTRIBUTING.md` y nómbralo explícitamente |
| Dejar ramas antiguas sin borrar | El repositorio se llena de ramas obsoletas y cuesta saber qué está vivo | Borra las ramas locales y remotas después de fusionarlas (`git fetch --prune`) |
| Olvidar subir las etiquetas | La versión existe en local pero no en GitHub | `git push origin v1.0.0` o `git push --tags` |
| Hacer `push --force` en una rama compartida | Se reescribe el historial y se puede borrar trabajo de otras personas | Nunca en ramas compartidas; corrige con `git revert` o integra con `pull` |
