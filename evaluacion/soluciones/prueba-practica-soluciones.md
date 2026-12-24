# Solución de referencia · Prueba práctica

> **Uso docente.** Repositorio de referencia y criterios de corrección. No entregar al alumnado antes de la prueba. Los hashes reales variarán en cada ejecución.

## 1. Secuencia completa de referencia (con remoto local)

Esta secuencia usa el **modo local** (remoto bare) para poder reproducirse sin conexión. Para la opción de GitHub, sustituye la creación del remoto bare por:

```bash
git remote add origin https://github.com/TU-USUARIO/practica-git.git
```

y activa GitHub Pages desde la web.

```bash
# Preparación
cd ~/Desktop
mkdir practica-git
cd practica-git
git init -b main

# Tarea 1 · archivos iniciales
cat > .gitignore <<'EOF'
*.log
.env
EOF

cat > README.md <<'EOF'
# Práctica de Git

Repositorio de práctica del módulo IFCD0210.
EOF

cat > index.html <<'EOF'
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
EOF

git add .gitignore README.md index.html
git commit -m "feat: crea estructura inicial"

cat > estilos.css <<'EOF'
body {
  font-family: system-ui, sans-serif;
  margin: 2rem;
  color: #1f2933;
}

h1 {
  color: #0b5fff;
}
EOF

cat > index.html <<'EOF'
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Práctica de Git</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <h1>Mi práctica</h1>
  <p>Práctica de control de versiones.</p>
</body>
</html>
EOF

git add index.html estilos.css
git commit -m "feat: añade estilos"

echo "temporal" > debug.log
echo "SECRETO=no" > .env
git status -s
# No deben aparecer debug.log ni .env

# Tarea 2 · rama y conflicto
git switch -c feature-contacto

cat > index.html <<'EOF'
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Práctica de Git</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <h1>Práctica de Git</h1>
  <p>Práctica de control de versiones.</p>
</body>
</html>
EOF

cat > contacto.html <<'EOF'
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
EOF

git add index.html contacto.html
git commit -m "feat: añade página de contacto"

git switch main

cat > index.html <<'EOF'
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Práctica de Git</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <h1>Práctica personal</h1>
  <p>Práctica de control de versiones.</p>
</body>
</html>
EOF

git add index.html
git commit -m "docs: personaliza la portada"

git merge --no-ff feature-contacto
# CONFLICT (content): Merge conflict in index.html

cat > index.html <<'EOF'
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Práctica de Git</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <h1>Práctica de Git de Ana</h1>
  <p>Práctica de control de versiones.</p>
</body>
</html>
EOF

git add index.html
git commit -m "merge: integra página de contacto"
git branch -d feature-contacto

# Tarea 3.1 · revert
echo "borrador" > error.txt
git add error.txt
git commit -m "docs: añade borrador por error"
git revert --no-edit HEAD
test ! -f error.txt && echo "error.txt eliminado correctamente"

# Tarea 3.2 · cherry-pick y README
git switch -c experimento
echo "Aviso importante" > aviso.txt
git add aviso.txt
git commit -m "feat: añade aviso"
git switch main
HASH_AVISO=$(git log --format=%H -1 experimento)
git cherry-pick "$HASH_AVISO"
test -f aviso.txt && echo "aviso.txt copiado correctamente"
git branch -d experimento || git branch -D experimento

printf '\nPráctica de Git: repositorio de examen.\n' >> README.md
git add README.md
git commit -m "docs: actualiza README"

# Tarea 4 · etiqueta y remoto local
git tag -a v1.0.0 -m "Versión 1.0.0 de la práctica"
git init --bare ../practica-git-remoto.git
git remote add origin ../practica-git-remoto.git
git push -u origin main
git push origin v1.0.0
git ls-remote --tags origin

# Tarea 5 · documentación
git log --oneline --graph --decorate --all > /tmp/log-practica.txt
mkdir -p docs
# crear docs/historial.md (ver contenido más abajo)
git add docs/historial.md
git commit -m "docs: documenta el historial"
git push
git status
```

## 2. Contenido de `docs/historial.md` de referencia

````markdown
# Historial de la práctica de Git

Repositorio de práctica del módulo IFCD0210. Se ha trabajado en `main` con una
rama de funcionalidad (`feature-contacto`), una rama de experimento para probar
`cherry-pick` y una etiqueta de versión `v1.0.0`.

## Diagrama del historial (hasta v1.0.0)

```mermaid
gitGraph
    commit id: "feat: estructura inicial"
    commit id: "feat: añade estilos"
    branch feature-contacto
    commit id: "feat: añade contacto"
    checkout main
    commit id: "docs: personaliza portada"
    merge feature-contacto id: "merge: integra contacto"
    commit id: "docs: borrador por error"
    commit id: "Revert: borrador por error" type: REVERSE
    branch experimento
    commit id: "feat: añade aviso"
    checkout main
    cherry-pick id: "feat: añade aviso"
    commit id: "docs: actualiza README" tag: "v1.0.0"
```

> El commit copiado por `cherry-pick` aparece con el icono y el id automático de
> Mermaid; es una copia del commit `feat: añade aviso` de la rama `experimento`.

## Decisiones

- `feature-contacto` se fusionó con `--no-ff` para conservar el commit de merge
  aunque `main` había avanzado con «docs: personaliza portada».
- El conflicto se produjo en la línea `<h1>` de `index.html`: `main` tenía
  «Práctica personal» y la rama «Práctica de Git». Se resolvió a mano dejando
  «Práctica de Git de Ana» y eliminando los marcadores.
- El commit `error.txt` se deshizo con `git revert`, que crea un commit nuevo
  con el cambio inverso, en lugar de `git reset`, que reescribiría el historial.
- `git cherry-pick` copió el commit `feat: añade aviso` de `experimento` a
  `main` como un commit nuevo. La rama `experimento` no se fusionó; por eso se
  borró con `git branch -D`.
- La etiqueta anotada `v1.0.0` se creó en el commit final de `main` y se subió
  con `git push origin v1.0.0`.

## Salida real de `git log` antes de este documento

```text
PEGA AQUÍ LA SALIDA REAL
```

## Publicación

- Remoto local: `../practica-git-remoto.git` (o la URL de GitHub si se publicó).
- URL de GitHub Pages si se activó: `https://TU-USUARIO.github.io/practica-git/`.
````

> En la salida real de `git log` aparecerá la rama `experimento` junto a su commit original; es normal que la copia de `main` y la rama `experimento` convivan: `cherry-pick` copia, no fusiona. El commit de documentación (`docs: documenta el historial`) es posterior al diagrama y no debe aparecer en él.

## 3. Historial esperado antes de documentar

```text
* [hash] (HEAD -> main, tag: v1.0.0, origin/main) docs: actualiza README
* [hash] feat: añade aviso
| * [hash] (experimento) feat: añade aviso
|/
* [hash] Revert "docs: añade borrador por error"
* [hash] docs: añade borrador por error
*   [hash] merge: integra página de contacto
|\
| * [hash] feat: añade página de contacto
* | [hash] docs: personaliza la portada
|/
* [hash] feat: añade estilos
* [hash] feat: crea estructura inicial
```

Los hashes y el orden exacto de las líneas pueden variar; lo relevante es que se distingan la rama `feature-contacto`, su merge, el commit de revert, la rama `experimento` con su copia en `main` y la etiqueta `v1.0.0`.

## 4. Criterios de corrección detallados

| Tarea | Puntos | Qué se comprueba | Errores que restan |
|---|---:|---|---|
| 1 | 2,0 | `git init -b main`; dos commits con los mensajes pedidos; `.gitignore` versionado con `*.log` y `.env`; `debug.log` y `.env` sin seguimiento | 0,5 si falta un commit o el mensaje es incorrecto; 0,5 si `.gitignore` no funciona o no está versionado; hasta 0,5 por archivos incompletos |
| 2 | 2,0 | Rama `feature-contacto` con su commit; commit en `main`; merge `--no-ff` con conflicto; resolución sin marcadores; commit de merge con dos padres; rama borrada | 0,5 si no se provoca el conflicto (por ejemplo, no se modifica la misma línea); 0,5 si no se usa `--no-ff` o no hay merge commit; 0,5 si quedan marcadores o la resolución es inválida; 0,5 si la rama no se borra o se hace antes de fusionar |
| 3.1 | 1,0 | `revert` del commit de `error.txt`; historial con commit original y commit `Revert`; `error.txt` eliminado | 0,5 si usa `reset` en lugar de `revert`; 0,5 si el archivo permanece o el historial no muestra la reversión |
| 3.2 | 1,0 | Rama `experimento` con commit; `cherry-pick` en `main`; `aviso.txt` presente; rama borrada con `-D` justificada; commit del README | 0,5 si el cherry-pick no se hace o se hace en la rama equivocada; 0,25 si no borra la rama o no justifica `-D`; 0,25 si falta el commit del README |
| 4 | 2,0 | Etiqueta anotada `v1.0.0` (`git tag -n` muestra mensaje); remoto configurado; `main` subida con upstream; etiqueta visible en `git ls-remote --tags origin`; Pages activo o evidencia de modo local | 0,5 si la etiqueta es ligera o falta; 0,5 si no se sube la etiqueta; 0,5 si el remoto no está configurado o `main` no está sincronizada; 0,5 si no hay evidencia de publicación/URL |
| 5 | 2,0 | `docs/historial.md` con diagrama `gitGraph` fiel y válido; rama, merge, revert con `type: REVERSE`, cherry-pick y tag; explicación de conflicto, `--no-ff`, `revert` y `cherry-pick`; log real; commit subido y `git status` limpio | 1,0 si el diagrama no refleja el historial real (faltan ramas, merge, revert o tag) o no renderiza; 0,5 si la explicación es incompleta; 0,5 si falta el log real, el commit no está subido o el árbol no está limpio |

**Puntuación total:** 10 puntos. **Nota mínima para superar la prueba:** 4,0 (con nota final ponderada ≥ 5 según la guía docente).

## 5. Variantes aceptadas

- Sustituir «Ana» por el nombre del alumno o usar otro texto combinado en la resolución del conflicto, siempre que no queden marcadores.
- Usar `git switch` o `git checkout` para cambiar de rama; se valora el resultado.
- Usar el hash completo, el corto o el nombre de la rama en `cherry-pick` (`git cherry-pick experimento`).
- Usar `git branch -D experimento` directamente, justificando que `cherry-pick` no fusiona la rama.
- En la tarea 4, usar `git push --tags` en lugar de `git push origin v1.0.0` (si no hay otras etiquetas) o `--follow-tags`; comprobar que la etiqueta llega al remoto.
- En la tarea 5, usar ids más cortos o con prefijos, siempre que el diagrama sea válido, se lea bien y coincida con los commits reales. Se admite `merge` sin `id` explícito si el resto es coherente.
- En modo GitHub, usar como evidencia la URL de Pages funcionando; en modo local, la salida de `git ls-remote --tags origin` y la ruta del remoto bare.

## 6. Errores frecuentes que el profesorado puede encontrar

| Error | Cómo detectarlo | Cómo orientar la corrección |
|---|---|---|
| No se provoca el conflicto | El merge termina sin `CONFLICT` | Falta modificar la misma línea `<h1>` en ambas ramas; no se han seguido los pasos 2 y 5 |
| Quedan marcadores en `index.html` | `grep -R "<<<<<<<" .` | Revisar archivo y pedir corrección antes de puntuar la tarea 2 |
| Merge sin `--no-ff` | `git log --merges` no muestra merge commit de contacto | Aplicar la penalización de 0,5 de la tarea 2 |
| `git branch -d experimento` falla y no se resuelve | La rama sigue existiendo | Es normal que falle: el cherry-pick no fusiona; debe usarse `-D` o justificarlo |
| Etiqueta no subida | `git ls-remote --tags origin` no muestra `v1.0.0` | Recordar `git push origin v1.0.0` |
| Diagrama con `branch feature-contacto` antes de los commits correctos | El diagrama no coincide con `git log --graph` | Comparar con el log real; pedir que dibuje solo los hitos reales |
| Commit de documentación incluido en su propio diagrama | Aparece un commit que no existía al crear el diagrama | Aclarar que el diagrama documenta el historial hasta `v1.0.0`; el commit de docs es posterior |
| Se usó `reset` en vez de `revert` | `git log` no muestra commit `Revert` | Tarea 3.1 no superada; explicar la diferencia entre reescribir y revertir |
| Se subió `.env` o `debug.log` | Aparecen en `git ls-files` | Restar en tarea 1 y recordar `.gitignore` y `git rm --cached` |

## 7. Script de verificación para el profesorado

Ejecutar en el repositorio del alumno (adaptar si es remoto local):

```bash
echo "== Estado =="; git status
echo "== Commits =="; git log --oneline --graph --decorate --all
echo "== Ramas =="; git branch -a
echo "== Etiquetas =="; git tag -n
echo "== Remotos =="; git remote -v
echo "== Archivos rastreados =="; git ls-files
echo "== Marcadores de conflicto =="; grep -R -n "<<<<<<<\|=======\|>>>>>>>" --exclude-dir=.git . || echo "Ninguno"
echo "== Etiquetas en remoto =="; git ls-remote --tags origin
```

> En Windows Git Bash, `grep` está disponible. Si se usa PowerShell, sustituir por `Select-String -Path * -Pattern '<<<<<<<','=======','>>>>>>>' -Recurse` excluyendo `.git`.
