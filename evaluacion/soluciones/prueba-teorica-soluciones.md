# Soluciones · Prueba teórica

> **Uso docente.** Este archivo contiene las respuestas correctas y los criterios de corrección. No debe entregarse al alumnado antes de la prueba.

## Bloque I · Preguntas tipo test (3 puntos)

**20 preguntas × 0,15 puntos.** Sin penalización por error.

| Pregunta | Respuesta | Justificación breve |
|---|---|---|
| 1 | **b** | Git es un sistema de control de versiones distribuido, local y de software libre. |
| 2 | **a** | Git es la herramienta; GitHub es una plataforma que aloja repositorios Git. |
| 3 | **c** | Se edita, se prepara con `git add` y se confirma con `git commit`. |
| 4 | **c** | `git add` mueve los cambios al área de preparación (staging). |
| 5 | **b** | `git init -b main` inicializa el repositorio con la rama inicial `main`. |
| 6 | **c** | `.gitignore` indica rutas que Git no debe seguir; no borra archivos ni oculta commits ya existentes. |
| 7 | **b** | `git diff --staged` compara el staging con el último commit. |
| 8 | **b** | `git switch -c nombre` crea la rama y se cambia a ella. |
| 9 | **a** | En Mermaid, `branch` crea y cambia a la nueva rama; en Git real eso equivale a `git switch -c`. |
| 10 | **b** | En fast-forward, la rama destino simplemente avanza hasta la otra rama; no hay commit de merge. |
| 11 | **b** | `git revert` crea un commit nuevo con el cambio inverso y no reescribe el historial compartido. |
| 12 | **a** | `reset --hard` mueve la rama y descarta los cambios del commit en índice y directorio de trabajo. |
| 13 | **c** | `-u` sube la rama y configura `origin` como upstream de la rama local. |
| 14 | **a** | `fetch` solo descarga y actualiza las referencias remotas; no toca la rama local ni los archivos. |
| 15 | **b** | `cherry-pick` copia el commit indicado a la rama actual como un commit nuevo con otro hash. |
| 16 | **c** | En Mermaid, `merge` fusiona la rama nombrada en la actual y dibuja un commit de merge (doble círculo). |
| 17 | **b** | Primero se integran los commits remotos con `git pull`; después ya se puede trabajar y hacer push. |
| 18 | **a** | Las etiquetas se suben explícitamente: `git push origin v1.0.0` (o `git push --tags`). |
| 19 | **b** | Squash and merge combina todos los commits de la rama en uno solo sobre `main`. |
| 20 | **c** | GitHub Pages es hosting de archivos estáticos; no ejecuta PHP, Node ni otros lenguajes de servidor. |

---

## Bloque II · Preguntas cortas (2 puntos)

**4 preguntas × 0,5 puntos.** Corregir con flexibilidad: se valora la idea correcta aunque la redacción no sea literal.

### 1. Diferencia entre Git y GitHub (0,5)

**Respuesta esperada:**

- **Git** es un programa de control de versiones distribuido que se instala en el ordenador y guarda el historial del proyecto (commits, ramas, etiquetas) en la carpeta `.git`.
- **GitHub** es una plataforma web que aloja repositorios Git y añade servicios de colaboración: pull requests, revisión de código, issues, permisos, GitHub Pages, etc.
- Git funciona sin GitHub; GitHub necesita repositorios Git.

**Criterios:** 0,25 por caracterizar Git como herramienta local de control de versiones y otros 0,25 por caracterizar GitHub como plataforma de alojamiento/colaboración. No se considera correcto decir que son lo mismo.

### 2. Diferencia entre `git fetch` y `git pull` (0,5)

**Respuesta esperada:**

- `git fetch` descarga los commits y objetos nuevos del remoto y actualiza las referencias remotas (por ejemplo `origin/main`), pero **no modifica** la rama local ni el directorio de trabajo.
- `git pull` equivale a `git fetch` seguido de la integración en la rama actual (normalmente `git merge origin/main`; también puede ser `rebase` según configuración). Por tanto, sí modifica los archivos y la rama local, y puede generar conflictos.

**Criterios:** 0,25 por `fetch` sin tocar la rama local; 0,25 por `pull` = fetch + integración (y posible conflicto).

### 3. `reset --hard` en rama compartida y alternativa (0,5)

**Respuesta esperada:**

- `reset --hard` mueve la rama y descarta los cambios del commit en el índice y en el directorio de trabajo, y **reescribe el historial** visible de la rama. Si la rama ya está publicada o compartida, los commits nuevos de otros quedarían fuera y habría que hacer `push --force`, con riesgo de borrar trabajo ajeno y de desincronizar a los demás.
- Para un commit ya publicado se usa **`git revert HASH`**, que crea un commit nuevo con el cambio inverso y se sube con `git push` normal, sin reescribir el historial.

**Criterios:** 0,25 por explicar el riesgo de reescribir/forzar en rama compartida; 0,25 por proponer `revert` como alternativa segura.

### 4. Dos cosas que `gitGraph` no puede representar (0,5)

**Respuesta esperada (cualquier par válido):**

| No representable | Cómo documentarlo |
|---|---|
| Directorio de trabajo, staging, `git status` | `flowchart` de zonas o tabla |
| Conflictos y su resolución | `flowchart` + explicación en texto |
| Autores, fechas reales, hashes reales | Tabla aparte o `id` con hash corto; enlazar a commits |
| Estado remoto (`origin/main`, ramas remotas) | `sequenceDiagram` de fetch/pull/push o tabla |
| `rebase`, `reset`, `reflog`, historia reescrita | Texto explicativo; dibujar solo el resultado final |
| Revisión de PR, comentarios, checks | `sequenceDiagram` o lista de pasos |
| Fast-forward real | Dibujar la línea recta resultante o usar `--no-ff` en Git |
| Merges de más de dos ramas (*octopus*) | Resumir o evitar en el diagrama |

**Criterios:** 0,25 por cada limitación correcta (máximo 0,5). Se exige mencionar también, al menos de forma implícita, cómo se complementaría la documentación; si solo enumera dos límites sin alternativa, se puede dar 0,25 si la explicación es clara.

---

## Bloque III · Diagramas gitGraph (3 puntos)

### Ejercicio 1 · Interpreta el diagrama (1,5 puntos; 0,3 por apartado)

**a) Total de commits, incluidos merges.**

**7 commits:** «feat: inicio», «feat: formulario», «fix: validación», «docs: README», el merge de la PR 2, «fix: precio» y el merge de la PR 3.

**b) Ramas de cada commit.**

- «feat: formulario» y «fix: validación» están en **`feature-contacto`**.
- «docs: README» está en **`main`**, hecha después de crear la rama y antes del merge.

**c) ¿Por qué el merge de `feature-contacto` no puede ser fast-forward?**

Porque **`main` avanzó** con el commit «docs: README» mientras existía `feature-contacto`, y la rama también tiene commits propios. Las dos ramas han divergido desde «feat: inicio»; ya no basta con adelantar `main`, hace falta un merge de tres vías que cree un commit de merge. (Además, el diagrama muestra explícitamente el commit de merge.)

**d) Etiquetas y commit al que apuntan.**

| Etiqueta | Commit |
|---|---|
| `v0.1.0` | «feat: inicio» |
| `v0.2.0` | commit de merge de la PR 2 (`merge: PR 2`) |
| `v0.2.1` | commit de merge de la PR 3 (`merge: PR 3`) |

**e) Secuencia de comandos aproximada.**

Partiendo de `main` con los commits «feat: inicio» ya hechos:

```bash
git tag -a v0.1.0 -m "Versión 0.1.0"
git switch -c feature-contacto
git add .
git commit -m "feat: formulario"
git add .
git commit -m "fix: validación"
git switch main
git add .
git commit -m "docs: README"
git merge --no-ff feature-contacto -m "merge: PR 2"
git tag -a v0.2.0 -m "Versión 0.2.0"
```

**Criterios:** se aceptan variantes razonables (`git switch`/`git checkout`, `git add archivo` concreto, `git tag` ligero si se indica, `--no-ff` puede omitirse porque el merge ya sería de tres vías, aunque conviene incluirlo). Debe aparecer la creación de la rama, los dos commits, el cambio a `main`, el commit en `main`, el merge y la etiqueta. Si falta la etiqueta o el `switch main`, restar 0,1–0,15 según gravedad.

### Ejercicio 2 · Dibuja el diagrama (1,5 puntos)

**a) Diagrama (1 punto):**

```mermaid
gitGraph
    commit id: "feat: inicio"
    branch feature-login
    commit id: "feat: login"
    commit id: "fix: login"
    checkout main
    commit id: "docs: README"
    merge feature-login id: "merge: integra login" tag: "v1.0.0"
    branch fix-error
    commit id: "fix: error"
    checkout main
    merge fix-error id: "merge: corrige error" tag: "v1.0.1"
```

**b) Total de commits:** **7** (inicio, feat login, fix login, docs README, merge de login, fix error y merge de fix-error).

**c) Etiquetas:**

- `v1.0.0` → commit de merge «merge: integra login».
- `v1.0.1` → commit de merge «merge: corrige error».

**Criterios de corrección del dibujo (1 punto):**

| Elemento | Puntos |
|---|---|
| Rama `feature-login` creada tras «feat: inicio» y con sus dos commits | 0,25 |
| `checkout main` antes de «docs: README» y merge de `feature-login` en `main` | 0,25 |
| Etiqueta `v1.0.0` en el merge de login y rama `fix-error` creada después desde `main` | 0,25 |
| Commit de `fix-error`, vuelta a `main`, merge con etiqueta `v1.0.1` | 0,25 |

Se penaliza levemente (hasta 0,1) un error de sintaxis Mermaid que no impida entender el diagrama; si el diagrama no es válido o no refleja la secuencia, aplicar los criterios anteriores y restar lo que corresponda. Los apartados b) y c) valen 0,25 cada uno.

---

## Bloque IV · Caso práctico escrito (2 puntos)

### a) ¿Por qué fue rechazado el primer `push`? (0,5)

Porque el repositorio remoto creado en GitHub con **Add a README file** tiene un commit inicial que el repositorio local no tiene. Los dos historiales **no comparten ancestro común** (unrelated histories) y el push no es un fast-forward, por lo que Git lo rechaza para no sobrescribir el commit remoto.

### b) ¿Por qué es peligroso `--force` y qué debería haber hecho? (0,5)

- `--force` reescribe la rama remota y puede **borrar el commit del README** y cualquier otro commit que otros hayan subido; en un equipo puede destruir trabajo ajeno y desincronizar sus repositorios.
- Desde el principio debería haber creado el repositorio remoto **vacío** (sin README, sin `.gitignore` y sin licencia) o haber **clonado** el repositorio remoto y copiado dentro los archivos locales antes de empezar. También podría haber integrado el historial remoto antes del primer push.

**Criterios:** 0,25 por el riesgo de pérdida de commits ajenos; 0,25 por la alternativa correcta (remoto vacío o clonar primero).

### c) Secuencia para integrar el README remoto y publicar (0,5)

Una solución válida:

```bash
git fetch origin
git merge origin/main --allow-unrelated-histories
# si hay conflicto en README.md, resolverlo, borrar marcadores y:
git add README.md
git commit -m "merge: integra README del remoto"
git push -u origin main
```

También se acepta:

```bash
git pull origin main --allow-unrelated-histories
# resolver posible conflicto
git add README.md
git commit -m "merge: integra README del remoto"
git push -u origin main
```

**Criterios:** 0,25 por usar `--allow-unrelated-histories` (o clonar el remoto y copiar los archivos, solución alternativa); 0,25 por resolver el posible conflicto con `git add` + commit y hacer `push` sin `--force`. Si propone `git push --force`, este apartado y el b) se valoran como incorrectos.

### d) Pasos ante un conflicto en `index.html` (0,5)

1. Abrir `index.html` y localizar los marcadores `<<<<<<<`, `=======`, `>>>>>>>`.
2. Decidir el contenido final (quedarse con una versión, con la otra o combinar ambas) y **borrar los tres marcadores**.
3. Comprobar que la página funciona.
4. `git add index.html`.
5. Completar el merge con `git commit -m "merge: integra feature-ofertas"` o `git merge --continue`.

Para abortar antes de confirmar: **`git merge --abort`**.

**Criterios:** 0,25 por editar/borrar marcadores y preparar con `git add`; 0,25 por completar con commit/`merge --continue` e indicar `git merge --abort`. Si escribe `git commit` sin `git add`, no se considera completado el proceso.

---

## Plantilla de corrección rápida

| Bloque | Puntuación máxima | Nota |
|---|---:|---|
| I · Test (20 × 0,15) | 3,0 | |
| II · Preguntas cortas (4 × 0,5) | 2,0 | |
| III · Diagramas (2 × 1,5) | 3,0 | |
| IV · Caso práctico (4 × 0,5) | 2,0 | |
| **Total** | **10,0** | |

- **Excelente:** 9,0–10,0
- **Competente:** 7,0–8,9
- **En proceso:** 5,0–6,9
- **Insuficiente:** menos de 5,0
- Nota mínima para superar la prueba: **4,0** (ver criterios de recuperación en la guía docente).
