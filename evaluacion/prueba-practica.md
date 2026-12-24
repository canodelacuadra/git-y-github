# Prueba práctica · Git y GitHub con gitGraph

| Campo | Detalle |
|---|---|
| **Módulo** | IFCD0210 · Control de versiones con Git y documentación con Mermaid |
| **Alumno/a** | ________________________________________ |
| **Grupo** | __________ |
| **Fecha** | ____ / ____ / 2026 |
| **Duración** | 90 minutos |
| **Puntuación total** | 10 puntos |
| **Material permitido** | Git Bash, VS Code, apuntes y chuletas 07 y 08. No se permite copiar repositorios de compañeros ni ayuda externa |

> Esta prueba es individual. Puedes trabajar con conexión a GitHub o en **modo local** con un remoto bare (se indica en la tarea 4). Al terminar, avisa al profesorado y deja el repositorio en `main`, limpio y publicado.

---

## Contexto

Vas a crear un pequeño sitio web de práctica, `practica-git`, y a reproducir un historial con:

- dos commits iniciales y un `.gitignore`;
- una rama de funcionalidad con un **conflicto** resuelto y fusionado con `--no-ff`;
- un commit erróneo deshecho con **`revert`**;
- un commit copiado desde otra rama con **`cherry-pick`**;
- una etiqueta anotada `v1.0.0`;
- publicación en un remoto (GitHub o remoto local);
- documentación del historial con **`gitGraph`**.

**Entrega:**

1. Repositorio local `~/Desktop/practica-git` con el historial descrito.
2. URL del repositorio remoto (GitHub) o ruta del remoto bare local.
3. `docs/historial.md` con los diagramas y explicaciones, subido al remoto.
4. Si trabajas con GitHub: URL de GitHub Pages funcionando (o indicación de que se ha activado).

---

## Preparación

```bash
cd ~/Desktop
mkdir practica-git
cd practica-git
git init -b main
git config user.name
git config user.email
```

Si `user.name` o `user.email` no devuelven nada, configúralos antes de continuar (con `--global` o `--local`).

### Si trabajas con GitHub

Crea ahora un repositorio **vacío** en GitHub llamado `practica-git`, público, **sin** README, sin `.gitignore` y sin licencia. No añadas el remoto hasta la tarea 4.

### Si trabajas en modo local (sin conexión)

No crees nada todavía: en la tarea 4 crearás un repositorio bare como remoto.

---

## Tarea 1 · Repositorio inicial, commits y `.gitignore` (2 puntos)

1. Crea `.gitignore` con estas reglas (como mínimo):

```gitignore
*.log
.env
```

2. Crea `README.md`:

```markdown
# Práctica de Git

Repositorio de práctica del módulo IFCD0210.
```

3. Crea `index.html` (todavía sin hoja de estilos):

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Práctica de Git</title>
</head>
<body>
  <h1>Mi práctica</h1>
  <p>Práctica de control de versiones.</p>
</body>
</html>
```

4. Haz el primer commit con mensaje `feat: crea estructura inicial`.

5. Crea `estilos.css`:

```css
body {
  font-family: system-ui, sans-serif;
  margin: 2rem;
  color: #1f2933;
}

h1 {
  color: #0b5fff;
}
```

Añade en `index.html`, dentro de `<head>`, el enlace:

```html
  <link rel="stylesheet" href="estilos.css">
```

6. Haz el segundo commit con mensaje `feat: añade estilos`.

7. Crea los archivos `debug.log` y `.env` con cualquier contenido. Comprueba que **no** aparecen en `git status` gracias a `.gitignore`.

**Se valorará:** repositorio inicializado en `main`, dos commits correctos con esos mensajes, `.gitignore` versionado y funcionando.

---

## Tarea 2 · Rama, conflicto y merge con `--no-ff` (2 puntos)

1. Crea y cambia a la rama `feature-contacto`.

2. En `index.html`, cambia la línea:

```html
  <h1>Mi práctica</h1>
```

por:

```html
  <h1>Práctica de Git</h1>
```

3. Crea `contacto.html`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Contacto · Práctica de Git</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <h1>Contacto</h1>
  <p>Escríbeme a <a href="mailto:hola@example.com">hola@example.com</a>.</p>
  <p><a href="index.html">Volver al inicio</a></p>
</body>
</html>
```

4. Confirma en la rama con el mensaje `feat: añade página de contacto`.

5. Vuelve a `main` y cambia esa misma línea `<h1>` por:

```html
  <h1>Práctica personal</h1>
```

Confirma con el mensaje `docs: personaliza la portada`.

6. Fusiona `feature-contacto` en `main` forzando commit de merge (`--no-ff`). Debe aparecer un conflicto en `index.html`.

7. Resuelve el conflicto **sustituyendo todo el bloque de conflicto** (desde `<<<<<<< HEAD` hasta `>>>>>>> feature-contacto`, incluidas las dos versiones de `<h1>`) por una sola línea con este contenido final (puedes sustituir «Ana» por tu nombre):

```html
  <h1>Práctica de Git de Ana</h1>
```

Comprueba que no queda ningún marcador ni `<h1>` duplicado, prepara el archivo y completa el merge con el mensaje `merge: integra página de contacto`.

8. Borra la rama `feature-contacto` una vez fusionada.

**Se valorará:** creación y uso correcto de la rama, conflicto realmente provocado, resolución sin dejar marcadores, commit de merge con dos padres y borrado de la rama.

---

## Tarea 3 · Deshacer y copiar commits (2 puntos)

### 3.1 · Revertir un commit (1 punto)

1. En `main`, crea `error.txt` con el contenido `borrador`.
2. Confírmalo con el mensaje `docs: añade borrador por error`.
3. Deshaz ese commit **sin borrar el historial** usando `git revert --no-edit HEAD`.
4. Comprueba que `error.txt` ya no existe y que en el historial aparecen tanto el commit original como el de reversión.

### 3.2 · Cherry-pick y actualización del README (1 punto)

1. Crea la rama `experimento` desde `main`.
2. En ella, crea `aviso.txt` con el contenido `Aviso importante` y confírmalo con el mensaje `feat: añade aviso`.
3. Vuelve a `main` y copia ese commit con `git cherry-pick` usando su hash o el nombre de la rama.
4. Comprueba que `aviso.txt` existe en `main`.
5. Borra la rama `experimento` (si `git branch -d` se niega, explica por qué y usa la opción adecuada).
6. Añade al final de `README.md` la línea:

```markdown
Práctica de Git: repositorio de examen.
```

y confírmalo con el mensaje `docs: actualiza README`.

**Se valorará:** uso correcto de `revert` (no `reset`), commit de reversión en el historial, uso correcto de `cherry-pick`, borrado justificado de la rama y commit del README.

---

## Tarea 4 · Etiqueta, remoto y publicación (2 puntos)

1. Crea una etiqueta **anotada** `v1.0.0` en el commit actual de `main` con el mensaje `Versión 1.0.0 de la práctica`.

2. Configura el remoto y sube `main` y la etiqueta:

**Opción A · GitHub (con conexión):**

- Crea el repositorio vacío `practica-git` en GitHub (si no lo hiciste ya).
- Ejecuta:

```bash
git remote add origin https://github.com/TU-USUARIO/practica-git.git
git remote -v
git push -u origin main
git push origin v1.0.0
git ls-remote --tags origin
```

- Si lo permite el centro, activa **Settings → Pages** desde `main` / `(root)` y espera a que publique. Anota la URL.

**Opción B · Remoto local (sin conexión):**

```bash
git init --bare ../practica-git-remoto.git
git remote add origin ../practica-git-remoto.git
git remote -v
git push -u origin main
git push origin v1.0.0
git ls-remote --tags origin
```

- En tu hoja de entrega, indica la URL que tendría la página en GitHub Pages si el repositorio se publicara como `TU-USUARIO/practica-git`.

3. Comprueba que `git status` indica que `main` está sincronizada con `origin/main` y que la etiqueta está en el remoto (`git ls-remote --tags origin`).

**Se valorará:** etiqueta anotada creada y subida, remoto correcto, `main` sincronizada y evidencia de publicación (URL funcionando o remoto bare correcto).

---

## Tarea 5 · Documentar el historial con `gitGraph` (2 puntos)

1. Antes de crear este archivo, ejecuta y guarda la salida de:

```bash
git log --oneline --graph --decorate --all
```

2. Crea `docs/historial.md` con:

- Un título y un párrafo breve de contexto.
- Un diagrama `gitGraph` que represente el historial real de `main` **hasta la etiqueta `v1.0.0`** (sin incluir el propio commit de documentación). Debe contener:
  - los dos commits iniciales;
  - la rama `feature-contacto`, su commit y su fusión con commit de merge;
  - el commit erróneo y su commit de reversión usando `type: REVERSE`;
  - la rama `experimento` con su commit y la copia mediante `cherry-pick`;
  - el commit final del README con la etiqueta `v1.0.0`.
- Un apartado «Decisiones» que explique:
  - cómo se resolvió el conflicto y por qué se usó `--no-ff`;
  - por qué se usó `revert` y no `reset`;
  - qué hace `cherry-pick` y por qué la rama `experimento` no se fusionó.
- La salida real de `git log` que guardaste en el paso 1.
- Si has activado GitHub Pages, la URL de la página.

> Nota sobre Mermaid: `cherry-pick id: "..."` no permite poner un `id` propio al commit copiado. Usa el `id` del commit original y explica en el texto que es la copia creada en `main`.

3. Añade `docs/historial.md` al repositorio con el mensaje `docs: documenta el historial`.

4. Sube el commit al remoto (`git push`) y comprueba que `git status` queda limpio y sincronizado.

5. Verifica que el diagrama renderiza correctamente en VS Code o en [mermaid.live](https://mermaid.live).

**Se valorará:** fidelidad del diagrama al historial real (ramas, merge, revert, cherry-pick y tag), sintaxis Mermaid válida, explicación de las decisiones y evidencia del `git log` real.

---

## Comprobación final antes de entregar

Ejecuta y revisa:

```bash
git status
git branch -a
git tag -n
git remote -v
git log --oneline --graph --decorate --all
git ls-files
```

| Comprobación | Debe verse |
|---|---|
| `git status` | `On branch main`, sincronizado con `origin/main`, `nothing to commit, working tree clean` |
| `git branch -a` | `main`, `remotes/origin/main`; sin ramas de trabajo pendientes |
| `git tag -n` | `v1.0.0` con su mensaje |
| `git log` | Los commits de las tareas 1–3, el revert, el cherry-pick y el merge de contacto |
| `git ls-files` | `.gitignore`, `README.md`, `index.html`, `estilos.css`, `contacto.html`, `aviso.txt`, `docs/historial.md` (y **no** `debug.log`, `.env` ni `error.txt`) |
| Remoto | `git ls-remote --tags origin` muestra `v1.0.0` |
| Diagrama | Se dibuja en VS Code y coincide con el historial real |

---

## Resumen de puntuación

| Tarea | Criterio | Puntos |
|---|---|---:|
| 1 | Repositorio, dos commits, `.gitignore` funcionando | 2 |
| 2 | Rama, conflicto resuelto, merge `--no-ff`, borrado de rama | 2 |
| 3 | `revert` (1) y `cherry-pick` + README + limpieza de rama (1) | 2 |
| 4 | Etiqueta anotada subida, remoto configurado, `main` sincronizada, publicación/evidencia | 2 |
| 5 | Diagrama fiel y válido (1), decisiones (0,5), log real y commit subido (0,5) | 2 |
| **Total** | | **10** |

**Nota mínima para superar la prueba:** 4,0. La rúbrica detallada por niveles está en [`rubrica.md`](rubrica.md).
