# 00 · Control de versiones con Git

> **Objetivo del bloque:** entender qué problema resuelve Git, distinguirlo de GitHub, reconocer las tres zonas de un repositorio y leer un historial de ramas y fusiones.

## Índice del bloque

1. [¿Qué problema resuelve el control de versiones?](#1-qué-problema-resuelve-el-control-de-versiones)
2. [Git no es GitHub](#2-git-no-es-github)
3. [Las tres zonas de Git](#3-las-tres-zonas-de-git)
4. [El ciclo de trabajo diario](#4-el-ciclo-de-trabajo-diario)
5. [¿Qué es un commit?](#5-qué-es-un-commit)
6. [Ramas y fusiones](#6-ramas-y-fusiones)
7. [¿Por qué documentar con gitGraph?](#7-por-qué-documentar-con-gitgraph)
8. [Cópialo tú: tu primer gitGraph](#8-cópialo-tú-tu-primer-gitgraph)
9. [Errores típicos](#9-errores-típicos)
10. [Ejercicios](#10-ejercicios)
11. [Chuleta del bloque](#11-chuleta-del-bloque)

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

El desastre es evidente: no sabes qué cambió entre versiones, no puedes volver atrás con seguridad y si dos personas tocan el mismo archivo, alguien pisa el trabajo del otro.

Un **sistema de control de versiones** deduce quién cambió qué, cuándo y por qué, te deja volver a cualquier versión anterior y permite que varias personas trabajen en paralelo.

| Sin control de versiones | Con Git |
|---|---|
| Copias `final`, `final2`, `final_bueno`… | Un único proyecto con historial completo |
| No sabes qué se cambió ni por qué | Cada cambio tiene fecha, autor y mensaje |
| Si algo se rompe, empiezas de cero | Puedes volver a una versión anterior o recuperar un cambio |
| El trabajo en equipo se pisa | Cada persona trabaja en su rama y luego se fusiona |
| La documentación vive fuera del código | Los cambios y su explicación van juntos en el repositorio |

**Git** es el sistema de control de versiones **distribuido** más usado del mundo. Es software libre, se instala en tu ordenador y funciona incluso sin conexión.

> Idea clave: Git no es una copia de seguridad mágica; es un **historial de fotografías** del proyecto. Tú decides cuándo hacer cada fotografía (*commit*) y qué explicar en ella.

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

En diagrama `gitGraph`, tres commits en la rama principal se ven así:

```mermaid
gitGraph
    commit id: "docs: crea README"
    commit id: "feat: añade index.html"
    commit id: "style: crea estilos.css"
```

Cada círculo es un **commit**, cada etiqueta es su `id` (aquí usamos el mensaje del commit) y la línea horizontal es la rama `main`.

> Consejo: un commit debe contar **una idea completa**. «Añade formulario de contacto» es un buen commit; «cambios varios» no dice nada.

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

> En los diagramas `gitGraph` usamos etiquetas legibles como `id: "feat: añade contacto"`; en un repositorio real el identificador es un hash como `4f3a9c1`, y el mensaje se guarda como texto del commit.

---

## 6. Ramas y fusiones

Una **rama** (*branch*) es una línea de trabajo independiente. La rama inicial se llama `main`. La rama sobre la que estás trabajando se llama **HEAD**.

Las ramas sirven para no mezclar experimentos con la versión estable:

- `main` guarda la versión que funciona.
- `feature-contacto` contiene el trabajo de una funcionalidad nueva.
- Cuando la funcionalidad está lista, se **fusiona** (*merge*) en `main`.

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

| Concepto | En Git | En Mermaid `gitGraph` |
|---|---|---|
| Crear rama y cambiarse a ella | `git switch -c feature-contacto` | `branch feature-contacto` |
| Cambiar a una rama que ya existe | `git switch main` | `checkout main` (o `switch main`) |
| Fusionar otra rama en la actual | `git merge feature-contacto` | `merge feature-contacto` |
| Etiquetar una versión | `git tag v0.2` | `tag: "v0.2"` en el commit o merge |

> Ojo con el matiz: en Git, `git branch nombre` **solo crea** la rama; para crearla y cambiarte a ella se usa `git switch -c nombre`. En Mermaid, `branch nombre` hace las dos cosas. Lo veremos con calma en el bloque 03.

---

## 7. ¿Por qué documentar con gitGraph?

`gitGraph` es un tipo de diagrama de Mermaid que dibuja commits, ramas, fusiones, etiquetas y *cherry-picks*. Es útil para:

- **Explicar un flujo de trabajo** en el README o en la documentación del proyecto.
- **Preparar una práctica o un examen**: los alumnos predicen qué comandos producen el dibujo (o al revés).
- **Documentar una decisión**: «así se organizó la rama de esta funcionalidad».
- **Contar la historia de una versión**: qué se integró, cuándo y con qué etiqueta.

Ventajas frente a una captura de pantalla:

- Es **texto**: se versiona con el propio proyecto, se revisa en un *pull request* y se modifica en segundos.
- Es **legible** en GitHub, GitLab, VS Code y [mermaid.live](https://mermaid.live).
- No depende de la herramienta de dibujo ni de una imagen que se queda obsoleta.

Pero no lo confundas con la realidad:

| `gitGraph` sí representa | `gitGraph` no representa |
|---|---|
| Commits y su orden narrativo | El área de trabajo ni el staging |
| Ramas y su punto de creación | Conflictos ni su resolución |
| Fusiones y etiquetas | Autores, fechas reales ni hashes |
| *Cherry-pick* | `rebase`, `reset`, `reflog` ni el estado remoto |
| Un historial resumido y didáctico | Todo el historial real de un repositorio grande |

> Idea clave: `gitGraph` documenta **lo que quieres contar** del historial. Para ver el historial real de tu repositorio se usa `git log --graph --oneline --all --decorate`.

---

## 8. Cópialo tú: tu primer gitGraph

No necesitas instalar nada para este paso.

1. Abre [mermaid.live](https://mermaid.live).
2. Borra el contenido del editor y pega esto:

```mermaid
gitGraph
    commit id: "Inicio"
    commit id: "Estructura base"
    branch feature-contacto
    commit id: "Formulario"
    commit id: "Validación"
    checkout main
    commit id: "Corrige estilos"
    merge feature-contacto tag: "v0.1"
```

3. Observa el dibujo y responde:
   - ¿Cuántos commits hay en total, contando el commit de merge?
   - ¿En qué rama están «Formulario» y «Validación»?
   - ¿Sobre qué rama se hizo `merge`?
   - ¿Qué etiqueta lleva el commit de merge?
4. Ahora modifica el diagrama: añade un commit `"Añade página de contacto"` en `feature-contacto` antes de volver a `main`. Vuelve a copiar y comprueba que el dibujo cambia.
5. Cambia `merge feature-contacto tag: "v0.1"` por `merge feature-contacto id: "Integra contacto" tag: "v0.1"`. ¿Qué aparece ahora en la etiqueta del merge?

<details>
<summary>Ver solución</summary>

- Hay **6 commits**: 2 en `main` antes de la rama, 2 en `feature-contacto`, 1 en `main` después y 1 commit de merge.
- «Formulario» y «Validación» están en la rama `feature-contacto`.
- El `merge` se hizo sobre la rama actual, que era `main` (porque se había hecho `checkout main` justo antes).
- El commit de merge lleva la etiqueta `v0.1`.
- Al añadir un commit en la rama, este aparece entre «Validación» y el merge.
- Con `id: "Integra contacto"`, el commit de merge muestra ese id en lugar del id generado automáticamente.

</details>

---

## 9. Errores típicos

| # | Error | Por qué es un problema | Solución |
|---|---|---|---|
| 1 | Decir «sube el proyecto a Git» cuando quieres decir «a GitHub» | Git es local; GitHub es la plataforma | Usa cada nombre con precisión: `git push` envía a un remoto como GitHub |
| 2 | Creer que un commit es una copia de seguridad automática | Si no haces `commit`, los cambios no están en el historial | Haz commits pequeños y frecuentes; `push` para tenerlos fuera |
| 3 | Editar un archivo y hacer `git commit` directamente | Si el archivo no está preparado con `git add`, no entra en el commit | Revisa `git status`; `git add` antes de `git commit` |
| 4 | Escribir mensajes como «cambios», «arreglos» o «asdf» | Dentro de un mes no sabrás por qué existía ese commit | Explica qué cambia y por qué; usa prefijos como `feat:`, `fix:`, `docs:` |
| 5 | Trabajar siempre en `main` | Un experimento roto ensucia la rama principal | Crea una rama para cada tarea: `git switch -c feature-nombre` |
| 6 | Confundir `branch` de Mermaid con `git branch` | En Mermaid `branch` crea y cambia de rama; en Git solo crea | En Git usa `git switch -c rama` para crear y cambiar |
| 7 | Sacar `gitGraph` de un proyecto real y pensar que es automático | Mermaid no lee el repositorio: el diagrama se escribe a mano | Resume lo importante con `gitGraph` y usa `git log --graph` para la salida real |
| 8 | Dibujar `merge` como si no fuera un commit | En Mermaid `merge` siempre dibuja un commit de merge | En el bloque 03 verás la diferencia entre fast-forward y `--no-ff` |

---

## 10. Ejercicios

### Ejercicio 1 · ¿Qué comando uso?

Asocia cada comando con lo que hace:

1. `git add contacto.html`
2. `git commit -m "feat: añade contacto"`
3. `git push`
4. `git restore --staged contacto.html`
5. `git switch main`

a) Envía los commits al repositorio remoto.  
b) Quita el archivo del área de preparación, sin perder los cambios.  
c) Pasa los cambios del directorio de trabajo al área de preparación.  
d) Cambia HEAD a la rama `main`.  
e) Guarda los cambios preparados en el historial local.

<details>
<summary>Ver solución</summary>

| Comando | Respuesta |
|---|---|
| `git add contacto.html` | **c** — del directorio de trabajo al staging |
| `git commit -m "feat: añade contacto"` | **e** — del staging al repositorio local |
| `git push` | **a** — del repositorio local al remoto |
| `git restore --staged contacto.html` | **b** — del staging de vuelta al directorio de trabajo |
| `git switch main` | **d** — mueve HEAD a `main` |

</details>

### Ejercicio 2 · Lee el diagrama

```mermaid
gitGraph
    commit id: "Inicio"
    branch feature-login
    commit id: "Formulario"
    commit id: "Validación"
    checkout main
    commit id: "Corrige footer"
    merge feature-login tag: "v0.2"
    commit id: "Prepara curso"
```

Responde:

1. ¿Cuántos commits hay en total?
2. ¿En qué rama está el commit «Corrige footer»?
3. ¿Cuántos commits tiene `feature-login` que no estén en `main` antes del merge?
4. ¿Qué rama es la actual al final del diagrama?
5. ¿Qué etiqueta tiene el commit de merge?

<details>
<summary>Ver solución</summary>

1. **6 commits**: Inicio (1), Formulario (2), Validación (3), Corrige footer (4), el commit de merge (5) y Prepara curso (6).
2. En `main`.
3. **Dos**: «Formulario» y «Validación».
4. `main` (después del merge se quedó en `main` y el commit «Prepara curso» se hizo allí).
5. `v0.2`.

</details>

### Ejercicio 3 · Dibuja el flujo de las tres zonas

Representa con un `flowchart` las zonas **directorio de trabajo**, **área de preparación** y **repositorio local**, con las flechas de `git add`, `git commit`, `git restore --staged` y `git restore`.

<details>
<summary>Ver solución</summary>

```mermaid
flowchart LR
    WD["Directorio de trabajo"] -->|"git add"| ST["Área de preparación"]
    ST -->|"git commit"| LOCAL["Repositorio local"]
    LOCAL -->|"git restore --staged"| ST
    ST -->|"git restore"| WD
```

</details>

### Ejercicio 4 · Detecta los errores

Corrige estas frases:

1. «He hecho `git commit` y ya se ha subido a GitHub.»
2. «Git es la web donde se guardan los repositorios.»
3. «Para crear una rama y cambiarme a ella en Git uso `git branch feature-x`.»
4. «Si no me gusta un archivo modificado, puedo ejecutar `git restore archivo` y recupero la última versión del último commit.» (¿Es cierta? ¿En qué caso no lo sería?)

<details>
<summary>Ver solución</summary>

1. Falso: `git commit` solo guarda en el repositorio **local**. Para subirlo a GitHub hace falta `git push`.
2. Falso: Git es el programa de control de versiones; GitHub es la plataforma web donde se alojan repositorios.
3. Falso: `git branch feature-x` solo crea la rama. Para crearla y cambiar a ella: `git switch -c feature-x`.
4. Es cierta **si el archivo está en el directorio de trabajo y no está preparado**. Si ya está en staging, `git restore archivo` no revierte sin más: primero hay que sacarlo con `git restore --staged archivo` y luego `git restore archivo`. Además, `restore` recupera la versión del último commit (o del staging), y se pierde lo modificado en el directorio de trabajo.

</details>

### Ejercicio 5 · De la narración al diagrama

Dibuja un `gitGraph` con esta historia:

- En `main` hay dos commits: «Inicio» y «Estructura».
- Se crea la rama `feature-buscar`.
- En esa rama se hacen dos commits: «Formulario» y «Filtro».
- Mientras tanto, en `main` se hace el commit «Corrige estilos».
- Se fusiona `feature-buscar` en `main` con la etiqueta `v0.3`.
- Después se hace un commit «Añade pruebas» en `main`.

<details>
<summary>Ver solución</summary>

```mermaid
gitGraph
    commit id: "Inicio"
    commit id: "Estructura"
    branch feature-buscar
    commit id: "Formulario"
    commit id: "Filtro"
    checkout main
    commit id: "Corrige estilos"
    merge feature-buscar tag: "v0.3"
    commit id: "Añade pruebas"
```

> En Git real, para que el merge cree un commit de merge como el del dibujo, `main` debe haberse movido desde que se creó la rama (aquí ocurre con «Corrige estilos»), o usar `git merge --no-ff`.

</details>

---

## 11. Chuleta del bloque

| Concepto | Qué es | Comando o dato clave |
|---|---|---|
| Control de versiones | Historial de cambios del proyecto | Git |
| Git | Programa local de control de versiones | `git --version` |
| GitHub | Plataforma para alojar repositorios Git | `origin` |
| Directorio de trabajo | Tus archivos editables | — |
| Staging o índice | Cambios preparados para commit | `git add archivo` |
| Repositorio local | Historial dentro de `.git` | `git log` |
| Repositorio remoto | Copia en GitHub u otro servidor | `git push` |
| Commit | Instantánea con hash, autor, mensaje y padre | `git commit -m "..."` |
| Rama | Línea de trabajo independiente | `git switch -c nombre` |
| HEAD | Rama o commit en el que estás | `git status` |
| Merge | Unión de una rama con la actual | `git merge rama` |
| Tag | Etiqueta de versión | `git tag v1.0` |
| Flujo diario | Editar → añadir → commit → push | `status`, `add`, `commit`, `push` |

En Mermaid:

```text
gitGraph
    commit id: "mensaje"          commit con etiqueta
    branch nombre                 crea la rama Y se cambia a ella
    checkout main                 vuelve a main
    merge nombre tag: "v1.0"      fusiona en la rama actual y etiqueta
```

> Siguiente bloque: dejar Git instalado y configurado en tu equipo y probar el primer `gitGraph` en VS Code.
