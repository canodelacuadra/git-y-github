# 05 · Deshacer y recuperar

> **Objetivo del bloque:** saber qué herramienta usar cuando algo sale mal, distinguir lo que reescribe el historial de lo que lo respeta y recuperar commits perdidos con `reflog`.

## Índice del bloque

1. [Mapa de deshacer](#1-mapa-de-deshacer)
2. [git restore: deshacer cambios locales](#2-git-restore-deshacer-cambios-locales)
3. [git commit --amend: retocar el último commit](#3-git-commit---amend-retocar-el-último-commit)
4. [git reset: mover la rama](#4-git-reset-mover-la-rama)
5. [git revert: deshacer un commit publicado](#5-git-revert-deshacer-un-commit-publicado)
6. [git reflog: red de seguridad](#6-git-reflog-red-de-seguridad)
7. [git cherry-pick: llevar un commit a otra rama](#7-git-cherry-pick-llevar-un-commit-a-otra-rama)
8. [Etiquetas](#8-etiquetas)
9. [Cópialo tú: laboratorio de deshacer](#9-cópialo-tú-laboratorio-de-deshacer)
10. [Errores típicos](#10-errores-típicos)
11. [Ejercicios](#11-ejercicios)
12. [Chuleta del bloque](#12-chuleta-del-bloque)

---

## 1. Mapa de deshacer

Antes de tocar nada, hazte siempre estas preguntas:

1. **¿Está el cambio en un commit?** Si no, casi todo se resuelve con `git restore`.
2. **¿Ese commit ya lo has compartido (`push`)?** Si sí, no reescribas el historial: usa `git revert`.
3. **¿Quieres conservar los cambios o descartarlos?** `reset --soft`/`--mixed` conservan; `--hard` descarta.
4. **¿Tienes prisa?** Si dudas, crea una rama de respaldo antes de experimentar: `git switch -c copia-antes-de-des`.

| Lo que quiero… | Comando | ¿Reescribe historial? | ¿Seguro si ya está publicado? |
|---|---|---|---|
| Descartar cambios sin confirmar de un archivo | `git restore archivo` | No | — |
| Sacar un archivo del staging | `git restore --staged archivo` | No | Sí |
| Corregir el mensaje del último commit | `git commit --amend -m "..."` | Sí (cambia el hash) | No |
| Añadir un archivo olvidado al último commit | `git add archivo && git commit --amend --no-edit` | Sí | No |
| Deshacer el último commit y conservar cambios preparados | `git reset --soft HEAD~1` | Sí | No |
| Deshacer el último commit y conservar cambios sin preparar | `git reset HEAD~1` | Sí | No |
| Deshacer el último commit y tirar los cambios | `git reset --hard HEAD~1` | Sí | No |
| Deshacer un commit ya publicado | `git revert HASH` | No (crea commit nuevo) | Sí |
| Recuperar una rama o commit «perdido» | `git reflog` + `git switch -c` / `reset` | Depende | Solo local |
| Copiar un commit concreto de otra rama | `git cherry-pick HASH` | No (crea copia) | Sí |
| Etiquetar una versión | `git tag -a v1.0 -m "..."` | No | Sí |

> Regla de oro: **lo publicado no se reescribe; se revierte**. `amend`, `reset` y `rebase` cambian hashes ya conocidos por otros; si ya están en GitHub, obligarían a un `push --force` que puede borrar trabajo ajeno.

---

## 2. git restore: deshacer cambios locales

### Descartar cambios de un archivo no preparado

Has editado `index.html` y quieres volver a la última versión confirmada (o a lo que haya en staging):

```bash
git diff index.html
git restore index.html
git status
```

- `git restore index.html` sustituye el archivo por la versión del **staging** (si no hay nada preparado, la del último commit).
- Los cambios descartados **se pierden** si no estaban en ningún commit ni en el staging. No hay papelera.
- `git restore .` descarta todos los cambios no preparados del directorio actual y subcarpetas: úsalo solo con mucha seguridad.

Equivalente antiguo: `git checkout -- index.html`.

### Sacar un archivo del staging sin perder los cambios

Has hecho `git add index.html` por error (o quieres preparar otra cosa):

```bash
git restore --staged index.html
git status -s
```

El archivo vuelve a estar modificado pero **no** preparado; los cambios siguen en tu directorio de trabajo. Si además quieres descartarlos:

```bash
git restore index.html
```

Equivalente antiguo: `git reset HEAD index.html`.

### Recuperar un archivo de una versión anterior

```bash
git restore --source=HEAD~1 index.html
git diff --staged
```

Esto escribe en tu directorio de trabajo la versión de `index.html` de hace un commit. Si quieres que ese contenido quede confirmado, tendrás que hacer `git add` y `git commit` (o hacer antes `git restore --staged --worktree` según el caso).

### Resumen de `git restore`

| Comando | Efecto |
|---|---|
| `git restore archivo` | Directorio de trabajo ← staging/last commit (descarta cambios locales) |
| `git restore --staged archivo` | Staging ← HEAD (deja de estar preparado, conserva los cambios) |
| `git restore --staged --worktree archivo` | Staging y directorio de trabajo ← HEAD (descarta todo lo no confirmado del archivo) |
| `git restore --source=HASH archivo` | Directorio de trabajo ← versión del commit HASH |

> `git restore` no toca commits. Solo mueve contenido entre tus archivos y el staging.

---

## 3. git commit --amend: retocar el último commit

`--amend` sirve para **corregir el último commit** en lugar de crear uno nuevo encima. Tiene dos usos típicos:

### Cambiar el mensaje del último commit

```bash
git commit --amend -m "feat: añade página de contacto y formulario"
```

### Añadir un archivo olvidado al último commit

```bash
git add contacto.html
git commit --amend --no-edit
```

- `--no-edit` conserva el mensaje original.
- Si no añades nada, `--amend` solo cambia el mensaje (y abre el editor si no pasas `-m`).
- El commit **se reemplaza por otro nuevo** con otro hash. El anterior deja de ser accesible desde la rama (aunque sigue en el `reflog` un tiempo).

> No uses `--amend` en commits ya publicados o compartidos. Si ya hiciste `push` y quieres corregir el mensaje, lo habitual es dejarlo así o hacer un commit nuevo; si es imprescindible, coordina con el equipo y usa `git push --force-with-lease`.

Diagrama antes y después:

```mermaid
gitGraph
    commit id: "feat: login"
    commit id: "feat: contacto"
    commit id: "fix: validación" type: HIGHLIGHT
```

El último commit (resaltado) es el único que se ve afectado por `--amend`. Los anteriores no cambian.

---

## 4. git reset: mover la rama

`git reset` mueve el puntero de la **rama actual** (y HEAD) a otro commit. Según el modo, decide qué pasa con el staging y con tu directorio de trabajo.

Supongamos tres commits `A ← B ← C` y que `HEAD` es `C`. Ejecutamos `git reset ... HEAD~1` (que apunta a `B`):

| Modo | Rama y HEAD | Staging | Directorio de trabajo | ¿Se conservan los cambios de C? |
|---|---|---|---|---|
| `--soft` | → B | Siguen preparados como estaban en C | Sin tocar | Sí, en staging listos para nuevo commit |
| `--mixed` (por defecto) | → B | Se vacía a B | Sin tocar | Sí, pero sin preparar |
| `--hard` | → B | Se vacía a B | Se sobrescribe como en B | **No** (se descartan) |

```bash
# Deshacer el último commit y dejar sus cambios preparados
git reset --soft HEAD~1

# Deshacer el último commit y dejar los cambios sin preparar
git reset HEAD~1

# Deshacer el último commit y descartar sus cambios del directorio de trabajo
git reset --hard HEAD~1
```

### Otros usos de `git reset`

| Comando | Para qué |
|---|---|
| `git reset HEAD archivo` | Sacar del staging (equivalente moderno: `git restore --staged archivo`) |
| `git reset --hard origin/main` | Descartar todo lo local y dejar `main` igual que el remoto (¡pierdes commits y cambios locales!) |
| `git reset --soft HEAD~2` | Deshacer los dos últimos commits conservando todo preparado (útil para reagrupar commits) |

> `git reset --hard` es el comando más peligroso de esta lista. Antes de usarlo, mira `git log --oneline --graph --all` y, si hay algo que quieras conservar, crea una rama de respaldo (`git switch -c respaldo`) o guarda los cambios con `git stash`. Si lo que quieres es deshacer un commit **publicado**, usa `git revert`.

### ¿Y si me arrepiento de un `reset --hard`?

El commit al que apuntaba la rama sigue existiendo en el `reflog` durante un tiempo. Se recupera con:

```bash
git reflog
git reset --hard HASH_DEL_COMMIT
# o más seguro: crear una rama nueva en ese commit
git switch -c recuperar HASH_DEL_COMMIT
```

Lo que **no** se recupera por `reflog` son los cambios que nunca llegaste a commitear y que `--hard` borró del directorio de trabajo.

---

## 5. git revert: deshacer un commit publicado

`git revert` **no borra** el commit del historial: crea un **commit nuevo** que aplica el cambio inverso. Por eso es la herramienta segura cuando el commit ya está en GitHub.

```bash
git revert HEAD
# Abre el editor con el mensaje "Revert ...". Para no abrirlo:
git revert --no-edit HEAD
```

| Situación | Comando |
|---|---|
| Revertir el último commit | `git revert HEAD` o `git revert --no-edit HEAD` |
| Revertir un commit concreto | `git revert HASH` |
| Revertir varios commits | `git revert HASH1 HASH2` (se revierten en el orden indicado) |
| Continuar tras resolver conflicto | `git revert --continue` |
| Cancelar una reversión con conflicto | `git revert --abort` |
| Revertir un commit de merge | `git revert -m 1 HASH_MERGE` (indica el padre principal; avanzado) |

```mermaid
gitGraph
    commit id: "feat: login"
    commit id: "feat: banner"
    commit id: "fix: importe"
    commit id: "Revert: fix importe" type: REVERSE
```

### Reset frente a revert

| | `git reset` | `git revert` |
|---|---|---|
| ¿Qué hace? | Mueve la rama hacia atrás | Crea un commit nuevo con el cambio inverso |
| ¿Borra commits del historial? | Sí, deja de ser alcanzable desde la rama | No, el commit original sigue ahí |
| ¿Cambia hashes? | Sí | No |
| ¿Seguro en ramas publicadas? | No (requiere `force-push`) | Sí |
| ¿Cuándo usarlo? | Commits locales, aún sin publicar | Commits ya publicados o compartidos |

> `git revert` puede tener conflictos si el commit revertido ya no se puede deshacer limpiamente. Se resuelven como un merge: editar, `git add`, `git revert --continue`; o `git revert --abort`.

---

## 6. git reflog: red de seguridad

`git reflog` es un registro **local** de todos los movimientos de `HEAD`: commits, cambios de rama, resets, merges, cherry-picks, amends… Es tu red de seguridad si «pierdes» una rama o un commit.

```bash
git reflog
```

```text
5c4b3a2 HEAD@{0}: reset: moving to HEAD~1
9f8e7d6 HEAD@{1}: commit: feat: añade estilos
5c4b3a2 HEAD@{2}: commit: feat: crea página inicial
...
```

Cada entrada tiene un hash y una referencia (`HEAD@{1}`). Para recuperar un estado:

```bash
# Opción segura: crear una rama en ese commit y revisarla
git switch -c rama-recuperada 9f8e7d6

# Opción directa: mover la rama actual a ese commit
git reset --hard 9f8e7d6
```

| Pregunta | Respuesta |
|---|---|
| ¿Se sube el `reflog` a GitHub? | No, es local de tu repositorio |
| ¿Existe en un `clone` recién hecho? | No incluye tus acciones locales pasadas de otro equipo |
| ¿Dura para siempre? | No: Git va limpiando entradas antiguas (por defecto unos 90 días para alcanzables y 30 para inalcanzables); no lo uses como única copia de seguridad |
| ¿Recupera archivos nunca commiteados? | No. Si nunca hiciste `git add`/`git commit`, Git no los conoce |

> Si acabas de hacer un `reset --hard`, un `amend` o un `rebase` desafortunado, **no sigas haciendo commits a lo loco**: mira `git reflog` cuanto antes y crea una rama de recuperación.

---

## 7. git cherry-pick: llevar un commit a otra rama

`cherry-pick` copia **un commit concreto** de otra rama a la rama actual, creando un commit nuevo con los mismos cambios.

```bash
git switch main
git cherry-pick HASH
# Si quieres dejar constancia del commit original en el mensaje:
git cherry-pick -x HASH
```

Casos típicos:

- Un error corregido en `main` también debe estar en una rama de mantenimiento `release-1.0`.
- Una compañera hizo un commit con una utilidad en su rama y lo necesitas ya, sin fusionar toda su rama.
- Te equivocaste de rama al hacer un commit: creas la rama correcta, haces `cherry-pick` del commit y limpias la rama equivocada.

```mermaid
gitGraph
    commit id: "Inicio"
    branch hotfix
    commit id: "fix: login" type: HIGHLIGHT
    checkout main
    commit id: "docs: guía"
    cherry-pick id: "fix: login"
    commit id: "feat: contacto"
```

En el diagrama:

- `fix: login` se creó en `hotfix` (resaltado con `type: HIGHLIGHT`).
- `cherry-pick id: "fix: login"` crea una **copia** de ese commit en `main`.
- La rama `hotfix` no se fusiona: sigue teniendo su propio commit.
- El commit copiado tiene un hash distinto del original.

### Conflictos en cherry-pick

```bash
git cherry-pick HASH
# CONFLICT ...
# editar archivos y quitar marcadores
git add archivo
git cherry-pick --continue
# o cancelar:
git cherry-pick --abort
```

> En Mermaid, `cherry-pick id: "..."` necesita que el commit referenciado tenga un `id` definido, que pertenezca a **otra rama** y que la rama actual tenga al menos un commit. Si no se cumple, Mermaid da error.

---

## 8. Etiquetas

Una **etiqueta** (*tag*) es un nombre fijo que apunta a un commit concreto, normalmente una versión publicada. A diferencia de una rama, un tag **no se mueve**.

| Tipo | Creación | Uso |
|---|---|---|
| Ligera (*lightweight*) | `git tag v1.0` | Marca rápida; sin metadatos |
| Anotada (*annotated*) | `git tag -a v1.0 -m "Versión 1.0"` | Recomendada: guarda autor, fecha y mensaje |

```bash
# Crear etiqueta anotada en el commit actual
git tag -a v1.0 -m "Primera versión estable"

# Crear etiqueta en un commit pasado
git tag -a v0.9 5c4b3a2 -m "Versión 0.9"

# Listar y ver
git tag
git tag -n
git show v1.0
git log --oneline --decorate
```

### Versionado semántico

```text
vMAYOR.MENOR.PARCHE
v1.0.0  → primera versión estable
v1.1.0  → nueva funcionalidad compatible
v1.1.1  → corrección de errores compatible
v2.0.0  → cambio incompatible
```

No es obligatorio usar SemVer en clase, pero es la convención más extendida. En estos apuntes usamos a veces `v0.2` o `v1.0` de forma simplificada; en un proyecto real escribe siempre las tres cifras.

### Subir, borrar y mover etiquetas

| Acción | Comando |
|---|---|
| Subir una etiqueta concreta | `git push origin v1.0` |
| Subir todas las etiquetas | `git push --tags` |
| Subir commits y etiquetas anotadas alcanzables | `git push --follow-tags` |
| Borrar etiqueta local | `git tag -d v1.0` |
| Borrar etiqueta remota | `git push origin --delete v1.0` |
| Mover una etiqueta (solo si no está publicada) | `git tag -f v1.0 HASH` (y `git push -f origin v1.0`) |

> `git push` **no sube las etiquetas por sí solo**. Si publicas una versión, acuérdate de subirla; si no, en GitHub no aparecerá en *Releases* ni en la pestaña de tags.

### Etiquetas y `gitGraph`

En Mermaid, una etiqueta se añade a un commit o a un merge:

```text
commit id: "feat: inicio" tag: "v0.1.0"
merge release-1.0 tag: "v1.0.0"
```

Es una representación visual: en Git real la etiqueta es una referencia independiente que apunta a ese commit. Para ver tu versión real: `git show v1.0`.

### Ver una versión antigua: cuidado con el HEAD separado

```bash
git switch --detach v1.0
```

`--detach` te deja en un **HEAD separado** (no estás en ninguna rama). Puedes mirar los archivos, ejecutar pruebas o compilar, pero si haces commits ahí y luego cambias a `main`, esos commits pueden quedarse huérfanos. Para trabajar sobre una versión antigua, crea una rama:

```bash
git switch -c arreglo-v1.0 v1.0
```

Para volver: `git switch main`.

---

## 9. Cópialo tú: laboratorio de deshacer

Crea un repositorio nuevo y reproduce estos pasos. No necesitas GitHub.

```bash
cd ~/Desktop
mkdir lab-deshacer
cd lab-deshacer
git init -b main
printf "version 1\n" > notas.txt
git add notas.txt
git commit -m "docs: crea notas"
printf "version 2\n" >> notas.txt
git add notas.txt
git commit -m "docs: añade versión 2"
printf "version 3\n" >> notas.txt
git add notas.txt
git commit -m "docs: añade versión 3"
git log --oneline
```

### 1. Descartar un cambio local con `restore`

```bash
printf "cambio temporal\n" >> notas.txt
git diff
git restore notas.txt
cat notas.txt
```

`cat notas.txt` debe mostrar solo las versiones 1, 2 y 3 (sin «cambio temporal»).

### 2. Sacar del staging con `restore --staged`

```bash
printf "version 4\n" >> notas.txt
git add notas.txt
git restore --staged notas.txt
git status -s
git restore notas.txt
```

`git status -s` debe mostrar ` M notas.txt` (modificado, no preparado); después `git restore` descarta ese cambio.

### 3. Corregir el mensaje con `--amend`

```bash
git commit --amend -m "docs: añade versión 3 con ejemplos"
git log --oneline -1
```

El hash del último commit cambia. El commit anterior de «versión 3» ya no está en la rama, aunque sigue en el `reflog`.

### 4. Deshacer el último commit conservando cambios con `reset --soft`

```bash
git reset --soft HEAD~1
git status -s
git commit -m "docs: añade versión 3 con ejemplos"
git log --oneline
```

Tras el `reset --soft`, `notas.txt` aparece como preparado (`M  notas.txt`). Al volver a confirmar, tienes de nuevo tres commits.

### 5. Revertir el último commit con `revert`

```bash
git revert --no-edit HEAD
git log --oneline
cat notas.txt
```

Aparece un cuarto commit con mensaje `Revert "docs: añade versión 3 con ejemplos"` y `notas.txt` vuelve a contener solo las versiones 1 y 2. El commit original **sigue en el historial**.

### 6. Llevar un commit de otra rama con `cherry-pick`

```bash
git switch -c experimento
printf "idea nueva\n" > experimento.txt
git add experimento.txt
git commit -m "feat: prueba experimento"
git switch main
git cherry-pick experimento
git branch -D experimento
git log --oneline
```

`main` recibe un commit nuevo con `experimento.txt`. El commit original de la rama `experimento` se queda fuera de `main`, por eso `git branch -D` (forzado) es necesario si quieres borrar la rama: `cherry-pick` **no** fusiona la rama.

### 7. Etiquetar y mirar el `reflog`

```bash
git tag -a v1.0 -m "Versión 1.0 del laboratorio"
git tag -n
git log --oneline --decorate --graph
git reflog
```

En `git reflog` verás todos los movimientos: commits, `reset`, `revert`, cambios de rama y `cherry-pick`.

Diagrama final aproximado:

```mermaid
gitGraph
    commit id: "docs: crea notas"
    commit id: "docs: añade versión 2"
    commit id: "docs: añade versión 3"
    commit id: "Revert: versión 3" type: REVERSE
    commit id: "feat: prueba experimento" tag: "v1.0"
```

> En tu historial real el `Revert` tendrá el mensaje completo `Revert "docs: añade versión 3 con ejemplos"`; en el diagrama se abrevia para que quepa.

---

## 10. Errores típicos

| # | Error | Qué ocurre | Cómo evitarlo o arreglarlo |
|---|---|---|---|
| 1 | `git restore archivo` con cambios sin guardar que querías conservar | Se pierden los cambios del directorio de trabajo; no hay papelera | Revisa `git diff` antes; si dudas, haz `git stash` o un commit en una rama |
| 2 | `git reset --hard` sin pensar | Se pierden commits y cambios locales | Crea una rama de respaldo o `git stash`; para publicados usa `revert`; si acaba de pasar, busca en `git reflog` |
| 3 | `--amend` o `reset` sobre commits ya publicados | Tu rama local y la remota divergen; el siguiente `push` es rechazado | No lo hagas en ramas compartidas; si es tu rama personal y estás seguro, `git push --force-with-lease` |
| 4 | `git push --force` en `main` | Puedes borrar commits de otras personas | Nunca en ramas compartidas; integra con `pull` o corrige con `revert` |
| 5 | `git revert HASH_MERGE` sin `-m` | `error: commit ... is a merge but no -m option was given` | `git revert -m 1 HASH_MERGE` (indica el padre que se considera principal) |
| 6 | Revertir un merge sin entender qué rama se conserva | Se deshacen cambios de la otra rama de forma inesperada | Estudia los padres con `git show HASH_MERGE`; prueba en una rama; documenta la decisión |
| 7 | `cherry-pick` y querer borrar la rama con `-d` | Git dice que la rama no está fusionada | Es normal: `cherry-pick` copia, no fusiona. Usa `-D` si ya no quieres la rama, o fusiónala si quieres el historial |
| 8 | Resolver un conflicto de `cherry-pick` o `revert` y olvidar continuar | El proceso queda a medias | `git add` + `git cherry-pick --continue` / `git revert --continue`; o `--abort` para cancelar |
| 9 | Creer que `reflog` está en GitHub | En otro equipo no puedes recuperar tus movimientos locales | El `reflog` es local; para respaldo remoto, haz `push` de ramas y tags |
| 10 | Hacer commits en HEAD separado tras `switch --detach` | Al volver a `main` parecen desaparecer | Crea una rama antes de commitear (`git switch -c arreglo v1.0`) o recupéralos con `reflog` |
| 11 | Olvidar subir la etiqueta | En GitHub no aparece la versión | `git push origin v1.0` o `git push --tags` |
| 12 | Borrar solo la etiqueta local | La etiqueta sigue en GitHub | `git push origin --delete v1.0` además de `git tag -d v1.0` |
| 13 | Commitear un archivo con secretos y luego borrarlo en otro commit | El secreto sigue en el historial | Revoca la credencial; para limpiar el historial usa `git filter-repo` o BFG, coordinado con el equipo |

---

## 11. Ejercicios

### Ejercicio 1 · Elige la herramienta

Indica el comando más adecuado para cada caso:

1. Has modificado `estilos.css` y no quieres conservar los cambios.
2. Has hecho `git add estilos.css` pero quieres preparar otro archivo distinto; no quieres perder lo editado.
3. Acabas de hacer un commit local con el mensaje `wip` y quieres cambiar solo el mensaje.
4. Olvidaste incluir `contacto.html` en el último commit local (aún no publicado).
5. Quieres deshacer un commit que ya está en `origin/main` y que rompió la web.
6. Has hecho un `reset --hard` y quieres recuperar el commit anterior.
7. Necesitas llevar a `release-1.0` un único commit de `main` con una corrección urgente.

<details>
<summary>Ver solución</summary>

1. `git restore estilos.css`
2. `git restore --staged estilos.css`
3. `git commit --amend -m "mensaje corregido"`
4. `git add contacto.html && git commit --amend --no-edit`
5. `git revert HASH` (y `git push` para publicar la reversión)
6. `git reflog` para localizar el hash y `git switch -c recuperado HASH` (o `git reset --hard HASH`)
7. `git switch release-1.0` y `git cherry-pick HASH`

</details>

### Ejercicio 2 · Predice el resultado de reset

Tienes tres commits `A ← B ← C` en `main` y el directorio de trabajo limpio. Ejecutas `git reset` hasta `B`. Completa la tabla para `--soft`, `--mixed` y `--hard`:

| | Rama `main` apunta a | ¿Cambios de C en staging? | ¿Cambios de C en el directorio de trabajo? |
|---|---|---|---|
| `--soft` | | | |
| `--mixed` | | | |
| `--hard` | | | |

<details>
<summary>Ver solución</summary>

| | Rama `main` apunta a | ¿Cambios de C en staging? | ¿Cambios de C en el directorio de trabajo? |
|---|---|---|---|
| `--soft` | B | Sí, preparados | Sí |
| `--mixed` | B | No | Sí, sin preparar |
| `--hard` | B | No | No (descartados) |

En los tres casos C deja de estar en la rama `main`. Tras `--hard`, C todavía se puede recuperar del `reflog` durante un tiempo; los cambios de C nunca confirmados no.

</details>

### Ejercicio 3 · Interpreta `revert` y `cherry-pick`

```mermaid
gitGraph
    commit id: "feat: inicio"
    branch hotfix
    commit id: "fix: login" type: HIGHLIGHT
    checkout main
    commit id: "docs: guía"
    cherry-pick id: "fix: login"
    commit id: "Revert: docs guía" type: REVERSE
    commit id: "feat: contacto" tag: "v0.3"
```

Responde:

1. ¿Cuántos commits hay en `main` y cuántos en `hotfix`?
2. ¿Aplica `main` el cambio de `fix: login`? ¿Es el mismo commit (mismo hash) que el de `hotfix`?
3. ¿Por qué `fix: login` aparece resaltado y `Revert: docs guía` aparece como revertido?
4. ¿Qué etiqueta tiene la versión final y sobre qué commit está?
5. Escribe los comandos reales aproximados que producirían esta historia.

<details>
<summary>Ver solución</summary>

1. En `main` hay **5 commits**: «feat: inicio», «docs: guía», la copia de «fix: login», «Revert: docs guía» y «feat: contacto». En `hotfix` hay **1 commit propio**: «fix: login» (además del ancestro común «Inicio»).
2. Sí, `main` recibe una copia del cambio de `fix: login`, pero es un **commit nuevo con otro hash**, creado por `cherry-pick`.
3. `fix: login` está resaltado con `type: HIGHLIGHT` para destacar que es el commit origen que se va a copiar. `Revert: docs guía` usa `type: REVERSE` para indicar que es un commit de reversión (deshace los cambios de un commit anterior).
4. La etiqueta es `v0.3` y está sobre el último commit, `feat: contacto`.
5. Una secuencia posible:

```bash
# en main
git add . && git commit -m "feat: inicio"
git switch -c hotfix
# cambios de login
git add . && git commit -m "fix: login"
git switch main
# cambios de documentación
git add . && git commit -m "docs: guía"
git cherry-pick hotfix            # o el hash del commit
git revert --no-edit HEAD~1       # revierte docs: guía (o usar su hash)
# cambios de contacto
git add . && git commit -m "feat: contacto"
git tag -a v0.3 -m "Versión 0.3"
```

> La rama `hotfix` no se ha fusionado en `main`: sigue teniendo su commit original.

</details>

### Ejercicio 4 · Dibuja el `gitGraph` de una reversión

Dibuja el diagrama de este historial lineal:

1. `feat: crea cabecera`
2. `feat: añade carrito`
3. `fix: calcula IVA`
4. Un commit de reversión de `fix: calcula IVA`
5. `docs: añade guía` con etiqueta `v1.0.1`

Usa `type: REVERSE` para el commit de reversión y `tag` para la etiqueta.

<details>
<summary>Ver solución</summary>

```mermaid
gitGraph
    commit id: "feat: crea cabecera"
    commit id: "feat: añade carrito"
    commit id: "fix: calcula IVA"
    commit id: "Revert: fix calcula IVA" type: REVERSE
    commit id: "docs: añade guía" tag: "v1.0.1"
```

</details>

### Ejercicio 5 · Corrige las frases

1. «Para deshacer un commit que ya he subido a GitHub, hago `git reset --hard HEAD~1` y `git push --force`.»
2. «He hecho `git restore index.html` y he perdido los cambios que no había guardado. ¿Cómo los recupero?»
3. «He hecho `git commit --amend` de un commit que ya estaba en `main` compartido y ahora `git push` me lo rechaza.»
4. «Hice `git cherry-pick` y ahora `git branch -d rama` falla porque la rama no está fusionada.»

<details>
<summary>Ver solución</summary>

1. Es peligroso y además innecesario. En una rama compartida no se reescribe el historial: `git revert HASH` + `git push`.
2. Si los cambios nunca estuvieron en un commit ni en el staging, Git no los conoce y no se pueden recuperar con Git. Si estaban en staging o en un commit anterior, se pueden recuperar con `git restore` o `git reflog` según el caso.
3. `--amend` cambia el hash del commit; el remoto conserva el antiguo y los historiales divergen. En una rama compartida no debe corregirse así; hay que coordinarse con el equipo y, si es imprescindible, `git push --force-with-lease` solo si se acuerda y nadie ha integrado el commit antiguo. La alternativa segura es dejar el mensaje o revertir.
4. Es normal: `cherry-pick` copia el commit a otra rama, pero no fusiona la rama original, así que Git no la considera fusionada. Si ya no la necesitas, `git branch -D rama`; si necesitas el historial completo, fusiónala.

</details>

### Ejercicio 6 · Reto: recupera la rama perdida

Estás en `main` y borras por error una rama llamada `feature-pago` que tenía dos commits sin fusionar:

```bash
git branch -D feature-pago
```

Escribe los pasos para recuperarla con `reflog` y comprobar que los commits vuelven a estar accesibles.

<details>
<summary>Ver solución</summary>

```bash
git reflog
# Localizar la línea que dice "commit: ..." de feature-pago o
# "branch: Deleted branch feature-pago" y anotar el hash anterior.
git switch -c feature-pago HASH_RECUPERADO
git log --oneline --graph --decorate -3
```

La salida de `reflog` suele incluir algo como:

```text
9f8e7d6 HEAD@{3}: commit: feat: primer pago
...
5c4b3a2 HEAD@{5}: branch: Created from HEAD
```

Se elige el hash del último commit de la rama borrada (el más reciente de esa rama). Crear una rama nueva apuntando a ese commit recupera ambos commits y su historia.

</details>

---

## 12. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Descartar cambios de un archivo | `git restore archivo` |
| Sacar del staging sin perder cambios | `git restore --staged archivo` |
| Recuperar archivo de otro commit | `git restore --source=HASH archivo` |
| Cambiar el mensaje del último commit | `git commit --amend -m "nuevo mensaje"` |
| Añadir olvido al último commit | `git add archivo && git commit --amend --no-edit` |
| Deshacer último commit conservando todo preparado | `git reset --soft HEAD~1` |
| Deshacer último commit conservando sin preparar | `git reset HEAD~1` |
| Deshacer último commit descartando cambios | `git reset --hard HEAD~1` |
| Deshacer commit publicado | `git revert HASH` / `git revert --no-edit HEAD` |
| Continuar / abortar revert | `git revert --continue` / `git revert --abort` |
| Revertir merge | `git revert -m 1 HASH_MERGE` |
| Ver movimientos de HEAD | `git reflog` |
| Recuperar rama en un commit | `git switch -c rama HASH` |
| Copiar un commit de otra rama | `git switch rama-destino && git cherry-pick HASH` |
| Continuar / abortar cherry-pick | `git cherry-pick --continue` / `git cherry-pick --abort` |
| Crear etiqueta anotada | `git tag -a v1.0 -m "Versión 1.0"` |
| Ver etiquetas | `git tag -n` / `git show v1.0` |
| Subir etiqueta | `git push origin v1.0` / `git push --tags` |
| Borrar etiqueta local y remota | `git tag -d v1.0` / `git push origin --delete v1.0` |
| Mirar una versión sin modificarla | `git switch --detach v1.0` y volver con `git switch main` |
| Mermaid commit normal / resaltado | `commit id: "..."` / `commit id: "..." type: HIGHLIGHT` |
| Mermaid commit revertido | `commit id: "..." type: REVERSE` |
| Mermaid copia de un commit | `cherry-pick id: "..."` |
| Mermaid etiqueta | `tag: "v1.0"` en `commit` o `merge` |

> Siguiente bloque: unir todo en un flujo de trabajo de equipo y aprender a documentarlo con `gitGraph` de forma clara y honesta.
