# 01 · Instalación y configuración de Git

> **Objetivo del bloque:** dejar Git instalado y configurado en tu ordenador, manejar la terminal básica y renderizar tu primer diagrama `gitGraph` en VS Code.

## Índice del bloque

1. [¿Qué necesitas instalar?](#1-qué-necesitas-instalar)
2. [Instalar Git en Windows](#2-instalar-git-en-windows)
3. [Abrir la terminal y moverte por carpetas](#3-abrir-la-terminal-y-moverte-por-carpetas)
4. [Configuración inicial de Git](#4-configuración-inicial-de-git)
5. [Autenticación con GitHub](#5-autenticación-con-github)
6. [VS Code y extensiones](#6-vs-code-y-extensiones)
7. [Cópialo tú: deja Git a punto](#7-cópialo-tú-deja-git-a-punto)
8. [Tu primer gitGraph en VS Code](#8-tu-primer-gitgraph-en-vs-code)
9. [Errores típicos](#9-errores-típicos)
10. [Ejercicios](#10-ejercicios)
11. [Chuleta del bloque](#11-chuleta-del-bloque)

---

## 1. ¿Qué necesitas instalar?

| Herramienta | Para qué | ¿Obligatoria? |
|---|---|---|
| **Git** | Control de versiones en tu ordenador | Sí |
| **VS Code** | Editar archivos, terminal integrada, vista previa de Markdown y Mermaid | Sí |
| **Cuenta de GitHub** | Publicar repositorios y hacer *pull requests* | A partir del bloque 04 |
| **Git Bash** | Terminal de Git en Windows | Sí (viene con Git) |
| **Extensión Git Graph** | Ver el historial de tu repositorio como un grafo | Recomendada |
| **Extensión Markdown Preview Mermaid Support** | Renderizar Mermaid en VS Code | Solo si tu VS Code no lo hace ya |
| **Extensión Mermaid Chart** | Editar `.mmd` y exportar SVG/PNG | Opcional |

Si ya tienes Git instalado, salta al paso 3. Para comprobarlo abre una terminal y ejecuta `git --version`; debe responder algo como `git version 2.51.2.windows.1`.

---

## 2. Instalar Git en Windows

1. Entra en [git-scm.com/download/win](https://git-scm.com/download/win) y descarga el instalador de 64 bits.
2. Ejecuta el instalador. Si no tienes un motivo para cambiar las opciones, deja las **opciones recomendadas**.
3. En las pantallas más importantes, comprueba esto:

| Opción del instalador | Valor recomendado | Por qué |
|---|---|---|
| *Adjusting your PATH environment* | **Git from the command line and also from 3rd-party software** | Permite usar `git` desde Git Bash, PowerShell y VS Code |
| *Choosing the SSH executable* | **Use bundled OpenSSH** | Viene listo para autenticación SSH (no lo usaremos al principio) |
| *HTTPS transport backend* | **Use the OpenSSL library** | Compatible con GitHub |
| *Configuring the line ending conversions* | **Checkout Windows-style, commit Unix-style line endings** | Evita problemas al compartir archivos con Linux/macOS |
| *Choosing the default editor used by Git* | **Use Visual Studio Code as Git's default editor** | Saldrá VS Code en vez de Vim |
| *Credential helper* | **Git Credential Manager** | Guarda tus credenciales para GitHub de forma segura |

4. Termina la instalación y **cierra y vuelve a abrir la terminal** (o VS Code) para que se actualice el PATH.
5. Comprueba la instalación:

```bash
git --version
```

```text
git version 2.51.2.windows.1
```

> En macOS y Linux Git suele venir instalado o se instala con el gestor de paquetes (`brew install git`, `sudo apt install git`). Los comandos de estos apuntes son válidos; solo cambia la terminal.

---

## 3. Abrir la terminal y moverte por carpetas

En Windows, Git trae **Git Bash**, una terminal con comandos de estilo Linux. La usarás en todos los apuntes.

### Abrir Git Bash

- Desde el menú Inicio: busca **Git Bash**.
- Desde VS Code: `Terminal → New Terminal` y elige **Git Bash** en la lista de perfiles (o pulsa la flecha junto al `+`).
- Atajo de VS Code para abrir la terminal integrada: ``Ctrl+` `` (la tecla junto al `1`).

### Comandos básicos

| Comando | Qué hace | Ejemplo |
|---|---|---|
| `pwd` | Muestra la carpeta actual | `pwd` |
| `ls` | Lista archivos y carpetas | `ls -la` (incluye ocultos) |
| `cd carpeta` | Entra en una carpeta | `cd Desktop` |
| `cd ..` | Sube a la carpeta padre | `cd ..` |
| `cd ~` | Va a tu carpeta personal | `cd ~` |
| `mkdir nombre` | Crea una carpeta | `mkdir proyectos` |
| `code .` | Abre la carpeta actual en VS Code | `code .` |
| `clear` | Limpia la pantalla | `clear` |

En Git Bash, `~` es tu carpeta de usuario (`C:\Users\TuUsuario`) y las rutas se escriben con `/`:

```bash
cd ~/Desktop
mkdir proyectos-git
cd proyectos-git
code .
```

> Consejo: antes de ejecutar cualquier comando de Git, mira el `pwd` o el nombre de carpeta que aparece en el terminal. Más de la mitad de los errores de principiante son «estoy en la carpeta equivocada».

---

## 4. Configuración inicial de Git

Git necesita saber **quién eres** para firmar los commits. Además conviene fijar la rama inicial y el editor.

### Nombre y correo

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@example.com"
```

- Sustituye los datos por los tuyos.
- El correo aparecerá en el historial de los commits. Si no quieres publicar tu correo real en GitHub, activa en GitHub la opción de correo *noreply* y usa la dirección que te indique (`ID+USUARIO@users.noreply.github.com`).
- `--global` aplica la configuración a todos tus repositorios en este equipo. Si algún repositorio necesita otro autor, se puede sobrescribir con `--local` dentro de él.

### Rama inicial `main`

```bash
git config --global init.defaultBranch main
```

Así, `git init` crea directamente la rama `main` en vez de la antigua `master`.

### Editor y visor de diferencias

```bash
git config --global core.editor "code --wait"
```

- `code --wait` abre VS Code y espera a que cierres la pestaña para continuar.
- Si el comando `code` no funciona, en VS Code pulsa `Ctrl+Shift+P`, escribe **Shell Command: Install 'code' command in PATH** y pulsa Intro; después reinicia la terminal. Como alternativa rápida: `git config --global core.editor "notepad"`.

### Comprobar la configuración

```bash
git config --global user.name
git config --global user.email
git config --global --list --show-origin
```

Este último comando muestra **todas** las opciones activas y el archivo donde están definidas (`~/.gitconfig`).

### ¿Dónde se guarda la configuración?

| Nivel | Archivo | Alcance | Opción |
|---|---|---|---|
| Sistema | `C:/Program Files/Git/etc/gitconfig` | Todos los usuarios | `--system` |
| Global | `~/.gitconfig` | Tu usuario, todos los repos | `--global` |
| Local | `.git/config` del repositorio | Solo ese repositorio | `--local` (por defecto) |

Se aplica la más específica: local gana a global, y global gana a sistema.

---

## 5. Autenticación con GitHub

Para trabajar con GitHub necesitarás una cuenta gratuita en [github.com](https://github.com) (la crearemos en el bloque 04). Al autenticarte, recuerda:

- GitHub **no acepta tu contraseña normal** por HTTPS desde hace años.
- Lo más cómodo al principio es usar **HTTPS + Git Credential Manager**: la primera vez que hagas `git push`, se abrirá el navegador para iniciar sesión en GitHub y guardar el token de forma segura.
- Si usas otra herramienta o un equipo sin navegador, necesitarás un **token de acceso personal (PAT)** con permiso `repo`.
- **SSH** es una alternativa muy usada en equipos profesionales: generas una clave, la añades a GitHub y usas URLs `git@github.com:USUARIO/repo.git`. Lo verás comentado en el bloque 04; para empezar, HTTPS es suficiente.

> No escribas nunca tu contraseña ni un token dentro de un archivo que vayas a subir al repositorio. Si lo haces por error, considera la credencial comprometida y revócala.

---

## 6. VS Code y extensiones

Abre la carpeta de tus apuntes o de tu proyecto en VS Code (`Archivo → Abrir carpeta`). Las extensiones interesantes para este curso:

| Extensión | Autor | Para qué |
|---|---|---|
| **Git Graph** | mhutchie | Ver el historial como un grafo y ejecutar acciones de Git desde VS Code |
| **GitHub Pull Requests** | GitHub | Crear, revisar y fusionar *pull requests* sin salir del editor |
| **Markdown Preview Mermaid Support** | Matt Bierner | Renderizar diagramas Mermaid en la vista previa de Markdown si tu versión no lo hace |
| **Mermaid Chart** | Mermaid Chart | Editar archivos `.mmd` con resaltado y exportar SVG/PNG |
| **Markdown All in One** | Yu Zhang | Atajos y utilidades para Markdown (opcional) |

### La vista previa de Markdown

| Acción | Atajo |
|---|---|
| Abrir vista previa | `Ctrl+Shift+V` |
| Abrir vista previa al lado | `Ctrl+K` y luego `V` |
| Abrir terminal integrada | ``Ctrl+` `` |
| Paleta de comandos | `Ctrl+Shift+P` |

### El panel Source Control

En la barra lateral izquierda, el icono con forma de rama (o `Ctrl+Shift+G`) abre el panel **Source Control**:

- Muestra los archivos modificados (`changes`) y los preparados (`staged changes`).
- Permite hacer `add`, `commit`, `push`, `pull` con botones.
- Es cómodo para revisar, pero **aprende primero los comandos**: son los mismos que usarás en cualquier terminal y los que verás en los exámenes y en el trabajo.

---

## 7. Cópialo tú: deja Git a punto

Ejecuta en Git Bash, sustituyendo los datos por los tuyos:

```bash
git --version
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global user.name
git config --global user.email
git config --global init.defaultBranch
```

Salida esperada (aproximada):

```text
git version 2.51.2.windows.1
Tu Nombre
tu-correo@example.com
main
```

Si `git config --global user.name` no devuelve nada, la configuración no se aplicó: revisa mayúsculas, comillas y que hayas escrito `--global`.

---

## 8. Tu primer gitGraph en VS Code

1. Crea en tu carpeta de trabajo un archivo llamado `prueba.md`.
2. Pega este contenido:

````markdown
# Mi primer gitGraph

```mermaid
gitGraph
    commit id: "Configuro Git"
    branch documentacion
    commit id: "Preparo apuntes"
    commit id: "Añado ejemplos"
    checkout main
    commit id: "Creo README"
    merge documentacion tag: "v0.1"
```
````

3. Pulsa `Ctrl+Shift+V` para ver la vista previa.
4. Si ves el código sin dibujar, instala **Markdown Preview Mermaid Support** y recarga la ventana (`Ctrl+Shift+P` → `Developer: Reload Window`). También puedes pegar solo el bloque Mermaid en [mermaid.live](https://mermaid.live).

Resultado aproximado:

```mermaid
gitGraph
    commit id: "Configuro Git"
    branch documentacion
    commit id: "Preparo apuntes"
    commit id: "Añado ejemplos"
    checkout main
    commit id: "Creo README"
    merge documentacion tag: "v0.1"
```

### Explicación línea a línea

| Línea | Qué hace |
|---|---|
| `gitGraph` | Indica el tipo de diagrama |
| `commit id: "Configuro Git"` | Añade un commit a la rama actual (`main`) |
| `branch documentacion` | Crea la rama `documentacion` **y se cambia a ella** |
| `commit id: "Preparo apuntes"` | Commit en `documentacion` |
| `checkout main` | Vuelve a la rama `main` |
| `commit id: "Creo README"` | Commit en `main` |
| `merge documentacion tag: "v0.1"` | Fusiona `documentacion` en la rama actual (`main`) y etiqueta el merge |

> En Mermaid, `branch nombre` ya cambia de rama: el `checkout nombre` justo después es redundante (aunque no da error). El equivalente real en Git es `git switch -c nombre`.

---

## 9. Errores típicos

| # | Error | Mensaje o síntoma | Solución |
|---|---|---|---|
| 1 | No reiniciar la terminal tras instalar Git | `bash: git: command not found` en Git Bash o `git no se reconoce` en PowerShell | Cierra y abre la terminal o VS Code; si sigue, reinstala marcando la opción de añadir Git al PATH |
| 2 | No configurar identidad | `Author identity unknown` al hacer commit | `git config --global user.name` y `user.email` |
| 3 | Configurar sin `--global` dentro de un repo | Tu nombre no aparece en commits de otros proyectos | Usa `--global` o repite la configuración en cada repo |
| 4 | Escribir el correo con erratas | Los commits no se vinculan a tu cuenta de GitHub | Revisa `git config --global user.email` y corrígelo antes de crear commits |
| 5 | `code` no se reconoce | `bash: code: command not found` | En VS Code: `Ctrl+Shift+P` → `Shell Command: Install 'code' command in PATH` y reinicia terminal |
| 6 | Mermaid se ve como texto en VS Code | El bloque aparece con las líneas `gitGraph`, `commit`… | Instala *Markdown Preview Mermaid Support* y recarga; comprueba que el bloque empieza por ```` ```mermaid ```` |
| 7 | Ejecutar `git` en la carpeta equivocada | `fatal: not a git repository (or any of the parent directories): .git` | Usa `pwd` y `ls`; entra en la carpeta del proyecto con `cd` |
| 8 | Mezclar PowerShell y Git Bash con `code .` | Comandos que funcionan en una terminal fallan en la otra | Elige **Git Bash** como terminal integrada por defecto en VS Code |
| 9 | Avisos `LF will be replaced by CRLF` | Mensaje amarillo al hacer `git add` | Es informativo; déjalo en la opción recomendada del instalador |
| 10 | Poner `git checkout main` después de `branch main` | Error de sintaxis o rama duplicada | No repitas `checkout` tras `branch`: ya estás en la nueva rama |

---

## 10. Ejercicios

### Ejercicio 1 · Configura tu equipo

Escribe los cuatro comandos para configurar tu nombre, tu correo, la rama inicial `main` y VS Code como editor.

<details>
<summary>Ver solución</summary>

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
```

Comprueba con `git config --global --list --show-origin`.

</details>

### Ejercicio 2 · Muévete por la terminal

Escribe los comandos de Git Bash para:

1. Ir a tu carpeta personal.
2. Entrar en `Desktop`.
3. Crear una carpeta llamada `practicas-git`.
4. Entrar en ella.
5. Abrirla en VS Code.

<details>
<summary>Ver solución</summary>

```bash
cd ~
cd Desktop
mkdir practicas-git
cd practicas-git
code .
```

También se puede resumir en `cd ~/Desktop && mkdir practicas-git && cd practicas-git && code .`.

</details>

### Ejercicio 3 · Interpreta el diagrama

Observa el `gitGraph` de la sección 8 y responde:

1. ¿Cuántos commits hay en `main` antes del merge?
2. ¿Cuántos hay en `documentacion`?
3. ¿Cuál es la rama actual después de `checkout main`?
4. ¿Qué pasaría si eliminaras la línea `checkout main`?

<details>
<summary>Ver solución</summary>

1. Dos: «Configuro Git» y «Creo README».
2. Dos: «Preparo apuntes» y «Añado ejemplos».
3. `main`.
4. Que el commit «Creo README» se añadiría a `documentacion` y el `merge documentacion` intentaría fusionar la rama en sí misma, lo que da error en Mermaid. El commit no estaría en `main` y la etiqueta `v0.1` se pondría en otro sitio.

</details>

### Ejercicio 4 · Corrige la configuración

Un alumno ejecuta estos comandos y luego no entiende por qué su nombre no aparece en los commits nuevos de otro repositorio:

```bash
cd ~/proyectos/tienda
git config user.name "Ana"
git config user.email "ana@example.com"
git config init.defaultBranch main
```

¿Qué ha hecho mal? Escribe la versión corregida.

<details>
<summary>Ver solución</summary>

Ha usado configuración **local** (sin `--global`) dentro del repositorio `tienda`. Solo se aplica a ese repositorio; en otros proyectos no hay identidad configurada.

Versión correcta para aplicar a todos los repositorios:

```bash
git config --global user.name "Ana"
git config --global user.email "ana@example.com"
git config --global init.defaultBranch main
```

Si se quiere sobrescribir solo en `tienda`, se puede usar `--local` explícitamente, pero entonces hay que configurarlo también en los demás repositorios.

</details>

### Ejercicio 5 · Dibuja tu presentación

Crea un `gitGraph` en el que:

- `main` tenga un commit inicial.
- Se cree la rama `documentacion`.
- En `documentacion` haya dos commits.
- Vuelvas a `main`, hagas un commit y fusiones `documentacion` con la etiqueta `v0.1`.

<details>
<summary>Ver solución</summary>

```mermaid
gitGraph
    commit id: "Inicio"
    branch documentacion
    commit id: "feat: apuntes"
    commit id: "docs: ejemplos"
    checkout main
    commit id: "chore: configuración"
    merge documentacion tag: "v0.1"
```

</details>

---

## 11. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Comprobar Git | `git --version` |
| Ir a mi carpeta personal | `cd ~` |
| Entrar en Desktop | `cd ~/Desktop` |
| Crear y entrar en carpeta | `mkdir proyecto && cd proyecto` |
| Abrir VS Code en la carpeta actual | `code .` |
| Ver configuración global | `git config --global --list --show-origin` |
| Configurar nombre | `git config --global user.name "Tu Nombre"` |
| Configurar correo | `git config --global user.email "tu@email.com"` |
| Rama inicial | `git config --global init.defaultBranch main` |
| Editor VS Code | `git config --global core.editor "code --wait"` |
| Abrir terminal en VS Code | ``Ctrl+` `` |
| Vista previa Markdown | `Ctrl+Shift+V` |
| Preview al lado | `Ctrl+K` y luego `V` |
| Recargar VS Code | `Ctrl+Shift+P` → `Developer: Reload Window` |
| Probar diagramas online | [mermaid.live](https://mermaid.live) |
| Primer `gitGraph` | `gitGraph` + `commit` + `branch` + `checkout` + `merge` |

> Si algo no renderiza: copia el bloque Mermaid en [mermaid.live](https://mermaid.live) para ver el error exacto y revisa que las etiquetas con espacios vayan entre comillas.
