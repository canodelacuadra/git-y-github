# 01 · ¿Qué es Git y qué es GitHub?

> **Qué vas a aprender:** qué problema resuelve el control de versiones, en qué se diferencian Git y GitHub, cómo se mueven tus cambios entre el directorio de trabajo, el staging y el historial, y qué son un commit y una rama.

## Índice

1. [¿Qué problema resuelve el control de versiones?](#1-qué-problema-resuelve-el-control-de-versiones)
2. [Git no es GitHub](#2-git-no-es-github)
3. [Las tres zonas de Git](#3-las-tres-zonas-de-git)
4. [El ciclo de trabajo diario](#4-el-ciclo-de-trabajo-diario)
5. [¿Qué es un commit?](#5-qué-es-un-commit)
6. [Ramas y fusiones](#6-ramas-y-fusiones)
7. [Problemas frecuentes](#7-problemas-frecuentes)

---

## 1. ¿Qué problema resuelve el control de versiones?

Antes de Git, guardar un proyecto era parecido a esto:

```text
trabajo-final/
├── web/
├── web-v2/
├── web-v2-final/
├── web-v2-final-bueno/
├── web-v2-final-bueno-de-verdad/
└── web-v2-final-bueno-de-verdad-corregido-por-ana/
```

El desastre es evidente: no sabes qué cambió entre versiones, no puedes volver atrás con seguridad y, si dos personas tocan el mismo archivo, alguien pisa el trabajo del otro.

Un **sistema de control de versiones** registra quién cambió qué, cuándo y por qué, permite volver a cualquier versión anterior y deja que varias personas trabajen en paralelo.

| Sin control de versiones | Con Git |
|---|---|
| Copias `final`, `final2`, `final_bueno`… | Un único proyecto con historial completo |
| No sabes qué se cambió ni por qué | Cada cambio tiene fecha, autor y mensaje |
| Si algo se rompe, empiezas de cero | Puedes volver a una versión anterior o recuperar un cambio |
| El trabajo en equipo se pisa | Cada persona trabaja en su rama y luego se fusiona |
| La documentación vive fuera del código | Los cambios y su explicación van juntos en el repositorio |

**Git** es el sistema de control de versiones **distribuido** más usado. Es software libre, se instala en tu ordenador y funciona incluso sin conexión.

> Git no es una copia de seguridad mágica: es un **historial de fotografías** del proyecto. Tú decides cuándo hacer cada fotografía (*commit*) y qué explicar en ella.

---

## 2. Git no es GitHub

Es la confusión más común al empezar:

| | Git | GitHub |
|---|---|---|
| ¿Qué es? | Programa de control de versiones | Plataforma web para alojar repositorios Git |
| ¿Dónde vive? | En tu ordenador | En Internet |
| ¿Quién lo hizo? | Comunidad de software libre (Linus Torvalds y colaboradores) | Empresa GitHub (Microsoft) |
| ¿Para qué sirve? | Registrar versiones, ramas y fusiones | Compartir código, colaborar, revisar *pull requests*, publicar webs |
| ¿Se puede usar sin el otro? | Sí, Git funciona en local | No: GitHub aloja repositorios Git |

Alternativas a GitHub: **GitLab**, **Bitbucket** o **Codeberg**. Todas hablan Git.

> Git es la herramienta; GitHub es uno de los sitios donde puedes publicar tus repositorios.

---

## 3. Las tres zonas de Git

Dentro de un proyecto Git, tus archivos pasan por tres zonas:

```mermaid
flowchart LR
    WD["Directorio de trabajo<br/>(tus archivos)"] -->|"git add"| ST["Área de preparación<br/>(staging o índice)"]
    ST -->|"git commit"| LOCAL["Repositorio local<br/>(carpeta .git)"]
    LOCAL -->|"git push"| REMOTE["Repositorio remoto<br/>(GitHub)"]
    REMOTE -->|"git fetch / git pull"| LOCAL
    LOCAL -->|"git restore --staged"| ST
    ST -->|"git restore"| WD
```

| Zona | Nombre técnico | Qué contiene | Cómo se consulta |
|---|---|---|---|
| Directorio de trabajo | *working directory* | Los archivos tal como los editas en VS Code | Abriendo los archivos |
| Área de preparación | *staging area* o índice | Los cambios que has elegido para el próximo commit | `git status` |
| Repositorio local | carpeta `.git` | El historial completo de commits | `git log` |
| Repositorio remoto | `origin` en GitHub | Copia del historial en la nube | En la web de GitHub o con `git log origin/main` |

La carpeta oculta `.git` es el corazón del repositorio. Si la borras, pierdes todo el historial (aunque los archivos de tu directorio de trabajo sigan ahí).

En el directorio de trabajo, cada archivo puede estar en uno de estos estados:

| Estado | Significado | Cómo pasa al siguiente estado |
|---|---|---|
| **Sin seguimiento** (*untracked*) | Git aún no lo conoce | `git add archivo` |
| **Modificado** (*modified*) | Git lo conoce, pero lo has cambiado desde el último commit | `git add archivo` |
| **Preparado** (*staged*) | El cambio está en el área de preparación, listo para el commit | `git commit -m "mensaje"` |
| **Confirmado** (*committed*) | Guardado en el historial local | `git push` para enviarlo al remoto |

> `git status` es tu brújula: dice en qué zona está cada cambio y qué comando te conviene usar a continuación.

---

## 4. El ciclo de trabajo diario

La rutina básica de cualquier proyecto es siempre la misma:

1. **Editar** archivos en VS Code.
2. **Revisar** qué ha cambiado con `git status` y `git diff`.
3. **Preparar** los cambios que forman una unidad con `git add`.
4. **Confirmar** con `git commit -m "mensaje claro"`.
5. **Enviar** al remoto con `git push` (cuando trabajas con GitHub).

> Un commit debe contar **una idea completa**. «Añade formulario de contacto» es un buen commit; «cambios varios» no dice nada.

---

## 5. ¿Qué es un commit?

Un **commit** es una fotografía del proyecto en un momento concreto, acompañada de metadatos:

| Parte | Ejemplo | Para qué sirve |
|---|---|---|
| Identificador | `a1b2c3d` | Nombre único del commit (hash) |
| Autor y fecha | `Ana <ana@example.com>`, 2026-12-24 | Saber quién y cuándo |
| Mensaje | `feat: añade menú de navegación` | Explicar el cambio |
| Padre | commit anterior | Construir la cadena del historial |
| Árbol de archivos | contenido completo del proyecto | Recuperar esa versión |

Un commit **no guarda solo el cambio**: guarda una instantánea del contenido del proyecto en ese momento. Gracias a que Git comparte los archivos que no cambian, el historial ocupa poco espacio.

```bash
git commit -m "feat: añade página de contacto"
```

> En los diagramas de estos apuntes usamos mensajes legibles como etiqueta de cada commit; en un repositorio real el identificador es un hash como `4f3a9c1`, y el mensaje se guarda como texto del commit.

---

## 6. Ramas y fusiones

Una **rama** (*branch*) es una línea de trabajo independiente. La rama inicial se llama `main`. La rama sobre la que estás trabajando se llama **HEAD**.

Las ramas sirven para no mezclar experimentos con la versión estable:

- `main` guarda la versión que funciona.
- `feature-contacto` contiene el trabajo de una funcionalidad nueva.
- Cuando la funcionalidad está lista, se **fusiona** (*merge*) en `main`.

Por ejemplo, una rama de funcionalidad que se integra en `main` se ve así:

```mermaid
gitGraph
    commit id: "Inicio"
    branch feature-contacto
    commit id: "feat: formulario"
    commit id: "test: valida email"
    checkout main
    commit id: "docs: actualiza README"
    merge feature-contacto tag: "v0.2"
```

| Concepto | En Git | Qué hace |
|---|---|---|
| Crear rama y cambiarse a ella | `git switch -c feature-contacto` | Crea la rama desde el commit actual y mueve HEAD a ella |
| Cambiar a una rama existente | `git switch main` | Mueve HEAD a `main` sin tocar el historial |
| Fusionar otra rama en la actual | `git merge feature-contacto` | Integra los commits de `feature-contacto` en la rama actual |
| Etiquetar una versión | `git tag -a v0.2 -m "Versión 0.2"` | Pone un nombre fijo a un commit |

> En Git, `git branch nombre` **solo crea** la rama; para crearla y cambiarte a ella se usa `git switch -c nombre`. Lo verás con detalle en el bloque 04.

---

## 7. Problemas frecuentes

| Problema | Causa | Solución |
|---|---|---|
| Decir «sube el proyecto a Git» cuando quieres decir «a GitHub» | Git es local; GitHub es la plataforma | Usa cada nombre con precisión: `git push` envía a un remoto como GitHub |
| Creer que un commit es una copia de seguridad automática | Si no haces commit, los cambios no están en el historial | Haz commits pequeños y frecuentes; `push` para tenerlos fuera |
| Editar un archivo y hacer `git commit` directamente | Si el archivo no está preparado con `git add`, no entra en el commit | Revisa `git status`; `git add` antes de `git commit` |
| Escribir mensajes como «cambios», «arreglos» o «asdf» | Dentro de un mes no sabrás por qué existía ese commit | Explica qué cambia y por qué; usa prefijos como `feat:`, `fix:`, `docs:` |
| Trabajar siempre en `main` | Un experimento roto ensucia la rama principal | Crea una rama para cada tarea: `git switch -c feature-nombre` |

> Siguiente bloque: instalar y configurar Git en tu equipo.
