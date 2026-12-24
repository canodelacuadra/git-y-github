# 08 · Chuleta rápida de Git

> Referencia compacta de comandos y conceptos. Pensada para imprimir y tener al lado mientras trabajas.

## Entorno y atajos

| Acción | Cómo |
|---|---|
| Abrir terminal integrada en VS Code | ``Ctrl+` `` |
| Elegir perfil Git Bash | Flecha junto al `+` en el panel Terminal |
| Vista previa Markdown | `Ctrl+Shift+V` |
| Vista previa al lado | `Ctrl+K` y luego `V` |
| Salir del paginador de `git log` | `q` |
| Ayuda de un comando | `git help COMANDO` o `git COMANDO -h` |
| Ver versión de Git | `git --version` |

## Configuración

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global --list --show-origin
```

| Nivel | Dónde | Alcance |
|---|---|---|
| `--system` | `C:/Program Files/Git/etc/gitconfig` | Todos los usuarios |
| `--global` | `~/.gitconfig` | Tu usuario, todos los repos |
| `--local` | `.git/config` | Solo el repositorio actual |

## Crear repositorio y primer commit

```bash
mkdir proyecto && cd proyecto
git init -b main
git status
# crear archivos
git add archivo1 archivo2
git diff --staged
git commit -m "feat: crea estructura inicial"
git log --oneline --graph --decorate --all
```

| Comando | Para qué |
|---|---|
| `pwd` / `ls` / `cd carpeta` / `cd ..` | Moverte por carpetas (Git Bash) |
| `git rev-parse --show-toplevel` | Ver la raíz del repositorio |
| `git status` / `git status -s` | Ver estado de archivos |
| `git add archivo` | Preparar un archivo |
| `git add .` | Preparar todo lo nuevo y modificado desde la carpeta actual |
| `git add -u` | Preparar solo archivos ya seguidos |
| `git add -p` | Preparar por trozos |
| `git commit -m "mensaje"` | Confirmar cambios preparados |
| `git commit -m "título" -m "cuerpo"` | Commit con cuerpo |
| `git commit --amend -m "mensaje"` | Corregir mensaje del último commit (no publicado) |
| `git add olvidado && git commit --amend --no-edit` | Añadir archivo olvidado al último commit |

### Códigos de `git status -s`

| Código | Significado |
|---|---|
| `??` | Sin seguimiento |
| `A ` | Nuevo y preparado |
| ` M` | Modificado sin preparar |
| `M ` | Modificado y preparado |
| `MM` | Preparado y vuelto a modificar |
| `D ` / ` D` | Borrado preparado / sin preparar |
| `UU` | Conflicto sin resolver |

## Mensajes de commit (Conventional Commits)

```text
tipo(alcance): descripción breve en imperativo

Cuerpo opcional: por qué se hace, no qué se ve en el diff.
```

| Tipo | Uso | Ejemplo |
|---|---|---|
| `feat:` | Nueva funcionalidad | `feat: añade página de contacto` |
| `fix:` | Corrección | `fix: valida email vacío` |
| `docs:` | Documentación | `docs: actualiza README` |
| `style:` | Formato, sin lógica | `style: ordena CSS` |
| `refactor:` | Reorganizar sin cambiar comportamiento | `refactor: extrae función validar` |
| `test:` | Pruebas | `test: añade caso carrito vacío` |
| `chore:` | Mantenimiento | `chore: actualiza .gitignore` |

## Ver cambios e historial

| Comando | Qué muestra |
|---|---|
| `git diff` | Sin preparar (working vs staging) |
| `git diff --staged` | Preparados (staging vs último commit) |
| `git diff HEAD` | Todo lo no confirmado |
| `git diff A B` | Entre dos commits o ramas |
| `git log --oneline` | Una línea por commit |
| `git log --oneline --graph --all --decorate` | Grafo con todas las ramas y etiquetas |
| `git log --stat` | Archivos y líneas por commit |
| `git log -p` | Parche completo |
| `git log -3` | Últimos tres commits |
| `git log --author="Ana"` | Filtra por autor |
| `git log --grep="texto"` | Filtra por mensaje |
| `git log -- archivo` | Historial de un archivo |
| `git show HASH` | Detalle de un commit |
| `git blame archivo` | Quién cambió cada línea |

## `.gitignore`, renombrar y borrar

```gitignore
node_modules/
.env
.env.local
*.log
dist/
coverage/
Thumbs.db
.DS_Store
```

| Comando | Para qué |
|---|---|
| `git check-ignore -v archivo` | Ver qué regla ignora un archivo |
| `git rm --cached archivo` | Dejar de rastrear sin borrar del disco |
| `git mv viejo nuevo` | Renombrar y preparar el cambio |
| `git rm archivo` / `git rm -r carpeta/` | Borrar y preparar el borrado |

> `.gitignore` solo afecta a archivos sin seguimiento. Si un archivo ya está rastreado, usa `git rm --cached` y haz commit. Nunca subas `.env`, tokens ni contraseñas.

## Deshacer y recuperar

| Situación | Comando |
|---|---|
| Descartar cambios locales de un archivo | `git restore archivo` |
| Sacar del staging sin perder cambios | `git restore --staged archivo` |
| Recuperar versión antigua de un archivo | `git restore --source=HASH archivo` |
| Deshacer último commit, conservando cambios preparados | `git reset --soft HEAD~1` |
| Deshacer último commit, conservando cambios sin preparar | `git reset HEAD~1` |
| Deshacer último commit y descartar cambios | `git reset --hard HEAD~1` (¡peligro!) |
| Deshacer commit publicado | `git revert HASH` / `git revert --no-edit HEAD` |
| Continuar / abortar revert | `git revert --continue` / `git revert --abort` |
| Revertir un merge | `git revert -m 1 HASH_MERGE` |
| Ver movimientos de HEAD | `git reflog` |
| Recuperar rama o commit perdido | `git switch -c recuperar HASH` (hash del reflog) |
| Copiar commit de otra rama | `git switch destino && git cherry-pick HASH` |
| Continuar / abortar cherry-pick | `git cherry-pick --continue` / `git cherry-pick --abort` |
| Guardar cambios temporalmente | `git stash` / `git stash pop` |
| Ver lista de stashes | `git stash list` |

## Ramas y fusiones

| Comando | Para qué |
|---|---|
| `git branch` | Listar ramas locales |
| `git branch -a` | Listar locales y remotas |
| `git branch -vv` | Ver upstream y estado de cada rama |
| `git switch -c feature-x` | Crear rama y cambiarse a ella |
| `git branch feature-x` | Crear rama **sin** cambiarse |
| `git switch feature-x` | Cambiar a rama existente |
| `git switch -` | Volver a la rama anterior |
| `git branch -m nuevo` | Renombrar rama actual |
| `git merge feature-x` | Fusionar `feature-x` en la rama actual |
| `git merge --no-ff feature-x -m "merge: ..."` | Forzar commit de merge |
| `git merge --abort` | Cancelar merge con conflicto |
| `git branch -d feature-x` | Borrar rama fusionada |
| `git branch -D feature-x` | Borrar rama a la fuerza (¡cuidado!) |
| `git log --oneline --graph --all --decorate` | Ver el resultado |

### Conflicto en 4 pasos

1. `git status` → ver archivos `both modified` / `UU`.
2. Abrir cada archivo y resolver entre `<<<<<<<`, `=======`, `>>>>>>>`; borrar los marcadores.
3. `git add archivo`.
4. `git commit -m "merge: ..."` o `git merge --continue`. Para cancelar: `git merge --abort`.

## Repositorios remotos y GitHub

| Comando | Para qué |
|---|---|
| `git remote add origin URL` | Añadir remoto |
| `git remote -v` | Ver remotos |
| `git remote set-url origin URL` | Cambiar URL |
| `git remote remove origin` | Quitar remoto |
| `git clone URL` | Clonar repositorio |
| `git push -u origin main` | Primer push con seguimiento |
| `git push` | Subir commits de la rama actual |
| `git push -u origin feature-x` | Subir rama nueva |
| `git push origin --delete feature-x` | Borrar rama remota |
| `git fetch` / `git fetch --prune` | Descargar novedades sin integrar / limpiar ramas borradas |
| `git pull` / `git pull --prune` | Descargar e integrar |
| `git log --oneline origin/main..HEAD` | Ver commits locales sin subir |
| `git log --oneline HEAD..origin/main` | Ver commits del remoto que no tienes |

### GitHub Flow

```text
git switch main && git pull
git switch -c feature-x
# commits
git push -u origin feature-x
# abrir Pull Request en GitHub y fusionar
git switch main && git pull --prune
git branch -d feature-x
```

| Opción en GitHub | Resultado en `main` |
|---|---|
| Create a merge commit | Conserva commits de la rama + commit de merge |
| Squash and merge | Un solo commit lineal con el resumen |
| Rebase and merge | Commits reaplicados en línea recta, sin merge commit |

- GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
- URL: `https://USUARIO.github.io/REPO/` (o `https://USUARIO.github.io/` si el repo se llama `USUARIO.github.io`).
- Solo sirve archivos estáticos.

## Etiquetas

| Comando | Para qué |
|---|---|
| `git tag -a v1.0.0 -m "Versión 1.0.0"` | Crear etiqueta anotada |
| `git tag -a v0.9.0 HASH -m "..."` | Etiquetar un commit pasado |
| `git tag` / `git tag -n` | Listar etiquetas / con mensaje |
| `git show v1.0.0` | Ver etiqueta y commit |
| `git push origin v1.0.0` | Subir una etiqueta |
| `git push --tags` | Subir todas las etiquetas |
| `git tag -d v1.0.0` | Borrar etiqueta local |
| `git push origin --delete v1.0.0` | Borrar etiqueta remota |
| `git switch --detach v1.0.0` | Mirar una versión antigua (HEAD separado) |

## Flujos de trabajo

| Flujo | Ramas principales | Úsalo si… |
|---|---|---|
| GitHub Flow | `main` + features cortas | Despliegue continuo, web, equipos pequeños |
| Git Flow | `main`, `develop`, `feature-*`, `release-*`, `hotfix-*` | Varias versiones y releases planificadas |
| Trunk-based | `main` (+ ramas muy cortas) | CI/CD maduro, feature flags |

## Tabla de emergencias

| Mensaje / problema | Causa probable | Solución |
|---|---|---|
| `not a git repository` | Estás fuera de la carpeta del repo o falta `git init` | `pwd`, `cd` a la carpeta correcta o `git init -b main` |
| `Author identity unknown` | Falta `user.name`/`user.email` | `git config --global user.name` y `user.email` |
| `nothing to commit` | No hay cambios o no has hecho `git add` | `git status`, `git add` |
| `Updates were rejected ... fetch first` | El remoto tiene commits nuevos | `git pull`, resolver y `git push` |
| `remote origin already exists` | Ya hay un remoto `origin` | `git remote set-url origin URL` |
| `has no upstream branch` | Rama local sin remoto configurado | `git push -u origin rama` |
| `refusing to merge unrelated histories` | Remoto con README y local con commits sin ancestro común | Clonar o `git pull origin main --allow-unrelated-histories` |
| `CONFLICT` en merge/revert/cherry-pick | Misma zona modificada en dos ramas | Editar, `git add`, continuar o `--abort` |
| `Your local changes would be overwritten` | Cambios sin confirmar al cambiar de rama o hacer pull | `git commit` o `git stash`, después operar |
| `src refspec main does not match any` | No hay commits o la rama no se llama `main` | Crear commit o `git branch -M main` |
| `fatal: bad config line ...` | Error de sintaxis en `.gitconfig` o `.git/config` | Revisa `git config --global --list --show-origin` y corrige el archivo con un editor |
| `fatal: not possible to fast-forward` | No es un problema: hay divergencia | Usa merge normal (o rebase si el equipo lo usa) |

## Reglas de oro

1. Revisa `git status` antes de add, antes de commit y antes de push.
2. Commits pequeños, con mensaje en imperativo y prefijo de tipo.
3. No reescribas historial publicado: `revert` antes que `reset`/`amend`.
4. No uses `push --force` en ramas compartidas.
5. Nunca subas secretos; si pasan, revócalos.
6. Una rama por tarea; bórrala después de fusionar.
7. Antes de crear una rama: `git switch main && git pull`.
8. Antes de fusionar, actualiza `main` con `git pull`; después borra la rama integrada.
