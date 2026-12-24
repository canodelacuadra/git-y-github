# 02 · Primer repositorio y commits

> **Objetivo del bloque:** inicializar un repositorio, preparar y confirmar cambios con commits limpios y leer el historial con `git log`, `git diff` y `gitGraph`.

## Índice del bloque

1. [Crear el repositorio](#1-crear-el-repositorio)
2. [El ciclo add y commit](#2-el-ciclo-add-y-commit)
3. [git status en detalle](#3-git-status-en-detalle)
4. [git add: preparar cambios](#4-git-add-preparar-cambios)
5. [Buenos mensajes de commit](#5-buenos-mensajes-de-commit)
6. [git log, git show y git diff](#6-git-log-git-show-y-git-diff)
7. [.gitignore](#7-gitignore)
8. [Renombrar y borrar archivos](#8-renombrar-y-borrar-archivos)
9. [Cópialo tú: tres commits en un proyecto](#9-cópialo-tú-tres-commits-en-un-proyecto)
10. [Del historial real al gitGraph](#10-del-historial-real-al-gitgraph)
11. [Errores típicos](#11-errores-típicos)
12. [Ejercicios](#12-ejercicios)
13. [Chuleta del bloque](#13-chuleta-del-bloque)

---

## 1. Crear el repositorio

Un repositorio Git es una carpeta del proyecto más una carpeta oculta `.git` con todo el historial. Se crea con `git init` desde dentro de la carpeta del proyecto:

```bash
mkdir landing
cd landing
git init -b main
```

```text
Initialized empty Git repository in C:/Users/TuUsuario/Desktop/landing/.git/
```

| Parte del comando | Significado |
|---|---|
| `git init` | Crea un repositorio Git vacío en la carpeta actual |
| `-b main` | Nombra `main` a la rama inicial (evita depender de `init.defaultBranch`) |

Comprueba dónde estás y qué hay:

```bash
pwd
ls -la
```

Verás `index.html` y demás archivos de tu proyecto, y una carpeta `.git` oculta. **No toques manualmente `.git`**: ahí viven los commits, las ramas y la configuración local.

> Si ejecutas `git init` dentro de un repositorio que ya existe, Git no lo estropea, pero puede crear un repositorio anidado que te confundirá. Antes de inicializar, comprueba con `pwd` y `ls -la` que no haya un `.git` en la carpeta o en una carpeta superior.

Para comprobar si una carpeta pertenece a un repositorio:

```bash
git rev-parse --show-toplevel
```

Devuelve la ruta de la raíz del repositorio o un error si no hay ninguno.

---

## 2. El ciclo add y commit

Crea un archivo `index.html` en VS Code dentro de `landing`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Mi landing</title>
</head>
<body>
  <h1>Hola, mundo</h1>
</body>
</html>
```

Ahora míralo con `git status`:

```bash
git status
```

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html

nothing added to commit but untracked files present (use "git add" to track)
```

Git lo ve, pero aún no lo sigue. Añádelo al área de preparación y confírmalo:

```bash
git add index.html
git status
git commit -m "feat: crea página inicial"
```

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   index.html

[main (root-commit) 5c4b3a2] feat: crea página inicial
 1 file changed, 11 insertions(+)
 create mode 100644 index.html
```

Ya tienes el primer commit, el **commit raíz** (*root-commit*). El historial es una línea recta que empieza en él:

```mermaid
gitGraph
    commit id: "feat: crea página inicial"
```

`git add` no «guarda» el archivo en el historial: solo lo coloca en la antesala. El que guarda de verdad es `git commit`.

---

## 3. git status en detalle

`git status` es el comando que más usarás. Estos son los mensajes más importantes:

| Mensaje | Qué significa | Qué hacer |
|---|---|---|
| `Untracked files` | Hay archivos que Git no sigue todavía | `git add archivo` si quieres incluirlos (o añadirlos a `.gitignore`) |
| `Changes to be committed` | Hay cambios preparados en el staging | `git commit -m "..."` |
| `Changes not staged for commit` | Hay archivos seguidos con cambios sin preparar | `git add archivo` o descartar con `git restore archivo` |
| `nothing to commit, working tree clean` | No hay cambios pendientes | Nada: todo está confirmado |
| `nothing added to commit but untracked files present` | Solo hay archivos nuevos sin seguimiento | `git add` si forman parte del commit |
| `On branch main` | Rama actual | Cambia con `git switch` si hace falta |
| `Your branch is ahead of 'origin/main' by 2 commits` | Tienes 2 commits locales sin subir | `git push` |

Versión corta, muy usada en clase y en el trabajo:

```bash
git status -s
```

```text
?? index.html
A  estilos.css
 M index.html
```

| Código | Significado |
|---|---|
| `??` | Archivo sin seguimiento |
| `A ` | Añadido al staging |
| ` M` | Modificado en el directorio de trabajo, no preparado |
| `M ` | Modificado y preparado en el staging |
| `MM` | Modificado en el staging y vuelto a modificar después |
| `D ` / ` D` | Borrado preparado / borrado sin preparar |

> Un archivo puede estar preparado y, aun así, volver a modificarse. En ese caso Git guarda la versión preparada para el commit y deja la nueva modificación fuera, esperando otro `git add`.

---

## 4. git add: preparar cambios

| Comando | Qué prepara |
|---|---|
| `git add index.html` | Ese archivo |
| `git add index.html estilos.css` | Varios archivos concretos |
| `git add css/` | Todo lo que hay en una carpeta |
| `git add .` | Todo lo nuevo y modificado desde la carpeta actual hacia abajo |
| `git add -u` | Solo archivos ya seguidos (modificados o borrados), no archivos nuevos |
| `git add -p` | Permite elegir *trocitos* de cambio (hunks) interactivamente (avanzado) |
| `git restore --staged index.html` | Saca del staging lo que hayas preparado, sin perder los cambios |

Ejemplo de preparar solo lo que quieres:

```bash
git add index.html
git restore --staged estilos.css
```

Buenas prácticas:

- Prepara cambios relacionados entre sí; no mezcles en un commit la corrección de una errata con una funcionalidad nueva.
- Revisa siempre `git status` y `git diff --staged` antes de hacer commit.
- Si un archivo no debe entrar nunca, ponlo en `.gitignore` antes de hacer `git add .`.

---

## 5. Buenos mensajes de commit

El mensaje de un commit explica **qué cambia y por qué**. Un formato sencillo y extendido es *Conventional Commits*:

```text
tipo(alcance opcional): descripción breve en imperativo
```

| Tipo | Cuándo usarlo | Ejemplo |
|---|---|---|
| `feat:` | Nueva funcionalidad | `feat: añade formulario de contacto` |
| `fix:` | Corrección de un error | `fix: valida el email vacío` |
| `docs:` | Documentación | `docs: actualiza instrucciones de instalación` |
| `style:` | Formato, sin cambiar la lógica | `style: ordena propiedades CSS` |
| `refactor:` | Reorganizar código sin cambiar comportamiento | `refactor: extrae función validarEmail` |
| `test:` | Pruebas | `test: añade caso de contraseña corta` |
| `chore:` | Tareas de mantenimiento | `chore: actualiza .gitignore` |

Reglas prácticas:

- Usa **imperativo**: «añade», «corrige», «elimina» (como si completaras «Este commit…»).
- Primera línea de **50–72 caracteres** como máximo.
- No termines con punto.
- Explica el **por qué** en el cuerpo si no es obvio. Para un cuerpo, usa dos `-m`:

```bash
git commit -m "fix: corrige el cálculo del total" -m "Los descuentos se aplicaban antes de sumar el IVA."
```

| Mal mensaje | Problema | Buen mensaje |
|---|---|---|
| `cambios` | No dice qué | `feat: añade página de contacto` |
| `arreglado` | No dice qué ni dónde | `fix: corrige enlace roto del menú` |
| `asdf` | No sirve para nada | — |
| `subida` | No describe el contenido | `docs: añade guía de instalación` |
| `feat: he añadido una página de contacto con un formulario y estilos y también cambios en el menú` | Demasiado larga y mezcla cosas | Divídela en commits pequeños |

---

## 6. git log, git show y git diff

### Ver el historial

```bash
git log
```

Muestra autor, fecha, hash y mensaje de todos los commits (se abre en un paginador: sal con `q`). Opciones muy útiles:

| Comando | Qué muestra |
|---|---|
| `git log --oneline` | Una línea por commit: hash corto y mensaje |
| `git log --oneline --graph --all --decorate` | Grafo de ramas, todas las ramas y referencias (`HEAD`, `origin/main`, tags) |
| `git log --stat` | Archivos cambiados y número de líneas por commit |
| `git log -p` | El parche completo de cada commit |
| `git log -3` | Los tres últimos commits |
| `git log --author="Ana"` | Filtra por autor |
| `git log --grep="contacto"` | Filtra por texto del mensaje |
| `git log -- index.html` | Historial de un archivo concreto |
| `git log --reverse` | Del más antiguo al más reciente |

### Ver un commit concreto

```bash
git show HEAD
git show 5c4b3a2
```

`HEAD` es el último commit de la rama actual. `git show` enseña el mensaje, el autor y los cambios introducidos.

### Ver diferencias con git diff

| Comando | Compara… |
|---|---|
| `git diff` | Directorio de trabajo con el staging (solo cambios **no** preparados) |
| `git diff --staged` | Staging con el último commit (cambios **preparados**) |
| `git diff HEAD` | Directorio de trabajo con el último commit (preparados + no preparados) |
| `git diff 5c4b3a2 9f8e7d6` | Dos commits cualesquiera |
| `git diff main feature-contacto` | Dos ramas |

En la salida de `git diff`, las líneas con `-` son las que desaparecen y las que llevan `+` las que se añaden.

> Si `git diff` no muestra nada y acabas de hacer `git add`, prueba `git diff --staged`. Es el error número uno al revisar antes de un commit.

---

## 7. .gitignore

`.gitignore` es un archivo de texto en la raíz del repositorio que indica a Git qué rutas **no** debe seguir ni añadir al staging. Se usa para secretos, dependencias descargables, archivos temporales y artefactos de compilación.

Ejemplo de `.gitignore` para un proyecto web:

```gitignore
# Dependencias
node_modules/

# Variables de entorno y secretos
.env
.env.local

# Logs y archivos temporales
*.log
*.tmp
Thumbs.db
.DS_Store

# Artefactos de compilación
dist/
coverage/
```

| Patrón | Ignora… |
|---|---|
| `*.log` | Cualquier archivo terminado en `.log` en cualquier carpeta |
| `node_modules/` | La carpeta `node_modules` y todo su contenido (la barra final indica carpeta) |
| `/dist/` | Solo la carpeta `dist` de la raíz (la barra inicial ancla a la raíz) |
| `!importante.log` | Excepción: vuelve a incluir un archivo que coincidía con un patrón anterior |
| `docs/**/*.pdf` | PDFs dentro de subcarpetas de `docs` |
| `**/tmp/` | Cualquier carpeta `tmp` en cualquier nivel |

Reglas de oro:

- `.gitignore` **se versiona** como un archivo más: añádelo y haz commit con él.
- Solo afecta a archivos **sin seguimiento**. Si un archivo ya estaba en el historial, añadirlo a `.gitignore` no lo deja de seguir.
- Para dejar de seguir un archivo ya rastreado sin borrarlo del disco:

```bash
git rm --cached .env
git commit -m "chore: deja de rastrear .env"
git add .gitignore
git commit -m "chore: ignora archivos de entorno"
```

- Comprueba por qué se ignora un archivo:

```bash
git check-ignore -v archivo.log
```

- Nunca subas secretos reales (contraseñas, tokens, claves privadas). Si ya están en un commit publicado, **cámbialos**: quitarlos de un commit posterior no los borra del historial.

> Buen hábito: crea `.gitignore` como primer o segundo commit de cualquier proyecto nuevo, antes de llenar el repositorio de archivos.

---

## 8. Renombrar y borrar archivos

Git no guarda «renombres» de forma explícita: los detecta por similitud de contenido. Lo más cómodo es usar sus propios comandos:

```bash
git mv index.html inicio.html
git rm antiguo.html
git rm -r carpeta-obsoleta/
```

Equivalen a mover o borrar el archivo y preparar el cambio en el staging (`git add`/`git rm`), así que después basta con:

```bash
git commit -m "refactor: renombra index.html a inicio.html"
```

Si haces el `mv` o borras a mano desde el explorador de VS Code, Git verá un archivo borrado y otro nuevo; tendrás que preparar ambos con `git add -A` o `git rm` + `git add`. Para el historial es equivalente, pero acostúmbrate a revisar `git status` después.

---

## 9. Cópialo tú: tres commits en un proyecto

Sigue los pasos en Git Bash. Partimos de la carpeta `landing` del apartado 1.

```bash
cd ~/Desktop/landing
git status
```

Crea `estilos.css` en VS Code:

```css
body {
  font-family: system-ui, sans-serif;
  margin: 2rem;
}

h1 {
  color: #0b5fff;
}
```

Añade la hoja de estilos a `index.html`:

```html
<link rel="stylesheet" href="estilos.css">
```

dentro de `<head>`. Comprueba y confirma:

```bash
git status
git diff
git add index.html estilos.css
git diff --staged
git commit -m "feat: añade hoja de estilos"
```

Ahora crea `.gitignore`:

```gitignore
*.log
privado/
```

Crea archivos que debe ignorar:

```bash
echo "prueba" > depuracion.log
mkdir privado
echo "dato privado" > privado/clave.txt
git status -s
```

`depuracion.log` y `privado/` no deben aparecer en `git status`: Git ya los ignora. Confirma el cambio:

```bash
git add .gitignore
git commit -m "chore: ignora logs y carpeta privada"
```

Comprueba el resultado:

```bash
git log --oneline --decorate --graph
git status
```

Salida aproximada (los hashes serán distintos en tu equipo):

```text
* 9f8e7d6 (HEAD -> main) chore: ignora logs y carpeta privada
* 4c2a1b0 feat: añade hoja de estilos
* 5c4b3a2 feat: crea página inicial
```

El diagrama equivalente en `gitGraph`:

```mermaid
gitGraph
    commit id: "feat: crea página inicial"
    commit id: "feat: añade hoja de estilos"
    commit id: "chore: ignora logs y carpeta privada"
```

> Si `git status` te muestra `depuracion.log` como `??`, revisa que `.gitignore` esté en la raíz del repositorio y que el archivo se llame exactamente así (sin `.txt` oculto).

---

## 10. Del historial real al gitGraph

Para documentar un proyecto no copias todos los commits: **resumes** los que cuentan la historia. Así se traduce la salida real de `git log` a Mermaid:

```text
$ git log --oneline --decorate --graph
* a1b2c3d (HEAD -> main) fix: corrige el menú
* 9f8e7d6 feat: añade estilos
* 5c4b3a2 (tag: v0.1) feat: crea página inicial
```

```mermaid
gitGraph
    commit id: "feat: página inicial" tag: "v0.1"
    commit id: "feat: estilos"
    commit id: "fix: menú"
```

| En `git log` | En `gitGraph` |
|---|---|
| `* 5c4b3a2 feat: crea página inicial` | `commit id: "feat: página inicial"` |
| `(tag: v0.1)` | `tag: "v0.1"` |
| `(HEAD -> main)` | No se dibuja: la rama actual se deduce del orden |
| Hash `5c4b3a2` | No es obligatorio; si quieres, `id: "5c4b3a2 · feat: página inicial"` |
| Orden cronológico descendente (más nuevo arriba) | Se escribe del más antiguo al más reciente |

> Los hashes de estos apuntes son ficticios y sirven solo como ejemplo. En tu repositorio cada commit tendrá un hash distinto.

---

## 11. Errores típicos

| # | Error | Síntoma | Solución |
|---|---|---|---|
| 1 | Hacer `git init` en la carpeta personal o en una carpeta padre | `git status` muestra miles de archivos raros | Comprueba `pwd` y `git rev-parse --show-toplevel`; si te has equivocado, borra `.git` solo si estás seguro |
| 2 | Olvidar `git add` | `Changes not staged` o el archivo no entra en el commit | `git add archivo` y revisa `git status` antes de confirmar |
| 3 | `git add .` con secretos o dependencias | `node_modules/` o `.env` acaban en el commit | Crea `.gitignore` antes; si ya están rastreados, `git rm --cached` |
| 4 | Añadir un archivo a `.gitignore` cuando ya estaba rastreado | Sigue apareciendo en `git status` | `git rm --cached archivo` y commit; cambia las credenciales si eran secretas |
| 5 | Mensajes como `cambios` o `final` | Historial inútil | Usa Conventional Commits y explica el porqué |
| 6 | Mezclar cambios no relacionados en un commit | Un commit enorme y difícil de revertir | `git add` por archivos o `git add -p`; commits pequeños |
| 7 | `git diff` no muestra cambios que ya preparé | Confusión al revisar | `git diff --staged` o `git diff HEAD` |
| 8 | `git log` se queda «atascado» en la terminal | Aparece `:` al final | Pulsa `q` para salir del paginador; usa `git log --oneline` si no quieres paginador |
| 9 | Commit raíz con medio proyecto a medias | Primer commit incompleto | No pasa nada: se puede `git add` y `git commit --amend` si aún no está publicado |
| 10 | Archivos binarios enormes versionados | Repositorio lento e irreparablemente grande | No los subas; usa Git LFS o enlaces externos si son necesarios |

---

## 12. Ejercicios

### Ejercicio 1 · Ordena el arranque

Ordena estos comandos para crear un proyecto `recetas` y su primer commit:

```text
git commit -m "feat: crea receta de tortilla"
git init -b main
mkdir recetas
git add index.html
cd recetas
```

<details>
<summary>Ver solución</summary>

```bash
mkdir recetas
cd recetas
git init -b main
# (crear index.html en VS Code)
git add index.html
git commit -m "feat: crea receta de tortilla"
```

`mkdir` y `cd` van antes de `git init`; `git add` antes de `git commit`.

</details>

### Ejercicio 2 · Qué comando usarías

Escribe el comando para cada situación:

1. Ver el estado resumido del repositorio.
2. Preparar solo `contacto.html` y `estilos.css`.
3. Ver los cambios preparados antes de confirmar.
4. Confirmar con el mensaje `feat: añade página de contacto`.
5. Ver el historial en una línea por commit, con ramas y etiquetas.
6. Quitar `estilos.css` del staging sin perder los cambios.

<details>
<summary>Ver solución</summary>

```bash
git status -s
git add contacto.html estilos.css
git diff --staged
git commit -m "feat: añade página de contacto"
git log --oneline --graph --decorate --all
git restore --staged estilos.css
```

</details>

### Ejercicio 3 · Predice la salida

Tienes un repositorio con un commit. Modificas `index.html`, ejecutas `git add index.html` y luego vuelves a modificar `index.html` en VS Code. Responde:

1. ¿Qué muestra `git status -s`?
2. ¿Qué muestra `git diff`?
3. ¿Qué muestra `git diff --staged`?
4. ¿Qué versión de `index.html` entraría en el commit si ejecutaras `git commit` ahora mismo?
5. ¿Qué comando debes ejecutar para incluir también la segunda modificación?

<details>
<summary>Ver solución</summary>

1. `MM` en `index.html`: hay cambios preparados y otros cambios sin preparar.
2. Los cambios de la **segunda** modificación (los no preparados).
3. Los cambios preparados con el `git add` (los de la primera modificación).
4. La versión preparada, es decir, la del primer `git add`, no la última que escribiste.
5. `git add index.html` de nuevo y después `git commit`.

</details>

### Ejercicio 4 · Crea tu `.gitignore`

Escribe un `.gitignore` para un proyecto Node.js que ignore `node_modules/`, cualquier archivo `.log`, `.env`, `.env.local`, la carpeta `dist/` y `.DS_Store`. Después, explica cómo dejar de rastrear `.env` si ya estaba en el repositorio.

<details>
<summary>Ver solución</summary>

```gitignore
node_modules/
*.log
.env
.env.local
dist/
.DS_Store
```

Para un archivo ya rastreado:

```bash
git rm --cached .env
git add .gitignore
git commit -m "chore: deja de rastrear .env y lo ignora"
```

> Si `.env` ya estaba en un commit publicado con secretos reales, cámbialos: siguen en el historial.

</details>

### Ejercicio 5 · Del `git log` al `gitGraph`

Convierte esta salida en un diagrama `gitGraph`:

```text
$ git log --oneline --decorate --graph
* 7d1e0f2 (HEAD -> main, tag: v1.0) docs: añade guía
* 2c3b4a1 fix: corrige estilos del pie
* 9a8b7c6 feat: añade catálogo
* 1f2e3d4 feat: estructura inicial
```

<details>
<summary>Ver solución</summary>

```mermaid
gitGraph
    commit id: "feat: estructura inicial"
    commit id: "feat: añade catálogo"
    commit id: "fix: corrige pie"
    commit id: "docs: añade guía" tag: "v1.0"
```

El orden se invierte: `gitGraph` se escribe del commit más antiguo al más reciente.

</details>

### Ejercicio 6 · Reto: historial de una landing

Crea en un repositorio nuevo llamado `landing-personal` tres commits:

1. `feat: crea estructura HTML` con `index.html`.
2. `feat: añade estilos` con `estilos.css` enlazado desde el HTML.
3. `chore: configura .gitignore` con `*.log` y `.env`.

Comprueba con `git status` que `pruebas.log` y `.env` no aparecen como archivos pendientes y dibuja el `gitGraph` resultante.

<details>
<summary>Ver solución</summary>

Secuencia de comandos:

```bash
mkdir landing-personal
cd landing-personal
git init -b main
# crear index.html con VS Code
git add index.html
git commit -m "feat: crea estructura HTML"
# crear estilos.css y enlazarlo en index.html
git add index.html estilos.css
git commit -m "feat: añade estilos"
# crear .gitignore con *.log y .env
git add .gitignore
git commit -m "chore: configura .gitignore"
git status
git log --oneline --graph --decorate
```

```mermaid
gitGraph
    commit id: "feat: estructura HTML"
    commit id: "feat: añade estilos"
    commit id: "chore: configura .gitignore"
```

Si creas `pruebas.log` y `.env` después, `git status` debe seguir diciendo `working tree clean`.

</details>

---

## 13. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Inicializar repositorio | `git init -b main` |
| Ver estado | `git status` o `git status -s` |
| Ver dónde está la raíz del repo | `git rev-parse --show-toplevel` |
| Preparar un archivo | `git add archivo` |
| Preparar todo | `git add .` |
| Sacar del staging | `git restore --staged archivo` |
| Confirmar | `git commit -m "tipo: mensaje"` |
| Confirmar con cuerpo | `git commit -m "título" -m "explicación"` |
| Ver historial corto | `git log --oneline` |
| Ver historial con grafo | `git log --oneline --graph --all --decorate` |
| Ver un commit | `git show HEAD` o `git show HASH` |
| Ver cambios sin preparar | `git diff` |
| Ver cambios preparados | `git diff --staged` |
| Ver cambios totales respecto al último commit | `git diff HEAD` |
| Ignorar archivos | Crear `.gitignore` y versionarlo |
| Comprobar ignorados | `git check-ignore -v archivo` |
| Dejar de rastrear sin borrar | `git rm --cached archivo` |
| Renombrar / borrar | `git mv viejo nuevo` / `git rm archivo` |
| Diagrama de un historial lineal | `gitGraph` + un `commit id: "mensaje"` por commit |

> Siguiente bloque: ramas y fusiones. Ya tienes el historial lineal; ahora aprenderás a bifurcarlo sin romper `main`.
