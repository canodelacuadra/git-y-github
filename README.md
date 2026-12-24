# Git y GitHub con Mermaid gitGraph

Apuntes de **control de versiones** con **Git**, **GitHub** y diagramas **Mermaid `gitGraph`** para el certificado de profesionalidad **IFCD0210 – Desarrollo de aplicaciones con tecnologías web**.

Complementan a los apuntes [Documentación técnica en el desarrollo del software: Markdown y Mermaid](../documentacion-tecnica-markdown-mermaid/README.md): aquí aprendes a guardar, ramificar, compartir y documentar la evolución de tu código con la misma metodología.

Cada documento es autónomo y sigue siempre la misma estructura:

> **objetivo → teoría breve → ejemplo → «cópialo tú» → errores típicos → ejercicios con soluciones plegables → chuleta del bloque**

La idea: que aprendas a tu ritmo, con la terminal delante, y que puedas reutilizar cada archivo tal cual en tus clases.

---

## Índice

| # | Documento | Contenido |
|---|-----------|-----------|
| 0 | [Control de versiones con Git](00-control-de-versiones-git.md) | Para qué sirve Git, Git frente a GitHub, estados de un archivo y ramas |
| 1 | [Instalación y configuración](01-instalacion-configuracion.md) | Instalar Git en Windows, configuración inicial, VS Code y primer `gitGraph` |
| 2 | [Primer repositorio y commits](02-primer-repositorio-commits.md) | `init`, `status`, `add`, `commit`, `log`, `diff` y `.gitignore` |
| 3 | [Ramas y fusiones](03-ramas-y-fusiones.md) | `branch`, `switch`, `merge`, fast-forward, `--no-ff` y conflictos |
| 4 | [Repositorios remotos y GitHub](04-repositorios-remotos-github.md) | `remote`, `clone`, `fetch`, `pull`, `push`, pull requests y GitHub Pages |
| 5 | [Deshacer y recuperar](05-deshacer-y-recuperar.md) | `restore`, `reset`, `revert`, `amend`, `reflog`, `cherry-pick` y etiquetas |
| 6 | [Flujos de trabajo y documentación](06-flujos-trabajo-documentacion.md) | GitHub Flow, Git Flow, trunk-based y cómo documentar con `gitGraph` |
| 7 | [Chuleta de Git](07-chuleta-git.md) | Comandos esenciales (pensada para imprimir) |
| 8 | [Chuleta de gitGraph](08-chuleta-gitgraph.md) | Sintaxis completa de Mermaid `gitGraph` (pensada para imprimir) |
| 9 | [Taller: portafolio web](09-taller-portafolio.md) | Proyecto guiado: repositorio, ramas, conflicto, etiqueta y publicación |
| — | [Guía docente](guia-docente.md) | Planificación de las 5 sesiones, metodología y evaluación |
| — | [Evaluación](evaluacion/prueba-teorica.md) | [Prueba teórica](evaluacion/prueba-teorica.md), [prueba práctica](evaluacion/prueba-practica.md) y [rúbrica](evaluacion/rubrica.md) |
| — | [Plantillas](plantillas/) | Archivos `.mmd` listos para reutilizar en clase |

---

## Empezar en 3 pasos

1. Instala **Git** (bloque 01) y abre esta carpeta en **VS Code** (`Archivo → Abrir carpeta`).
2. Empieza por [`00-control-de-versiones-git.md`](00-control-de-versiones-git.md).
3. Pulsa **`Ctrl+Shift+V`** para ver el documento renderizado junto al código y los diagramas.

Para los bloques 03 en adelante necesitarás una terminal (Git Bash en Windows) y, a partir del bloque 04, una cuenta gratuita en [GitHub](https://github.com/).

---

## Recorrido recomendado (10–12 horas)

| Sesión | Duración | Bloques | Práctica |
|---|---|---|---|
| 1 | 2,5 h | 00, 01 y 02 | Instalación, configuración y primer repositorio con commits |
| 2 | 2,5 h | 03 | Ramas, merges y resolución de conflictos (`lab-ramas`) |
| 3 | 2,5 h | 04 + taller (fases 3–4) | Publicar en GitHub, pull request, etiqueta y GitHub Pages |
| 4 | 2 h | 05 y 06 | Deshacer errores, flujos de trabajo y `docs/historial.md` (fases 5–6 del taller como deberes) |
| 5 | 2,5 h | Revisión del taller y evaluación | Entrega del portafolio, prueba teórica y prueba práctica |

Las fases 0–2 del taller se pueden adelantar como deberes de las sesiones 1–2; la sesión 3 se dedica a publicar y a las fases 3–4. La planificación detallada está en [`guia-docente.md`](guia-docente.md).

---

## Cómo reutilizar los apuntes en clase

- **Proyecta el preview** del Markdown: los diagramas se ven tal cual se escriben.
- Las soluciones están dentro de bloques `<details>`: aparecen plegadas y solo se despliegan al hacer clic.
- Los archivos de [`plantillas/`](plantillas/) son esqueletos `.mmd` que puedes copiar y repartir.
- Los ejercicios combinan **leer un `gitGraph` y escribir los comandos**, **dibujar el `gitGraph` de una secuencia real**, **corregir errores** y **crear desde cero**.
- Si quieres probar diagramas sin instalar nada: [mermaid.live](https://mermaid.live).

---

## Requisitos

- **Git 2.40 o superior** (recomendado; en estos apuntes se usa Git 2.5x). En Windows incluye **Git Bash**.
- **VS Code** con la vista previa de Markdown; si Mermaid no se renderiza, instala la extensión **Markdown Preview Mermaid Support** (Matt Bierner).
- Extensiones recomendadas de VS Code: **Git Graph** (mhutchie), **GitHub Pull Requests**, **Mermaid Chart**.
- Una cuenta de **GitHub** para los bloques 04, 06 y el taller.
- Opcional: extiende los conocimientos con [Pro Git](https://git-scm.com/book/es/v2), la documentación oficial de [Git](https://git-scm.com/docs) y [Mermaid gitGraph](https://mermaid.js.org/syntax/gitgraph.html).

---

## Estructura del repositorio

```text
git-gitgraph/
├── README.md
├── LICENSE
├── 00-control-de-versiones-git.md
├── ...
├── 09-taller-portafolio.md
├── guia-docente.md
├── evaluacion/
│   ├── prueba-teorica.md
│   ├── prueba-practica.md
│   ├── rubrica.md
│   └── soluciones/
└── plantillas/
    ├── README.md
    └── *.mmd
```

---

## Convenciones

- Los comandos se escriben para **Git Bash** en Windows; cuando cambian en PowerShell se indica expresamente.
- En los ejemplos, `USUARIO` es tu nombre de usuario de GitHub y las rutas usan `/`, válidas en Git Bash.
- En los `gitGraph` de ejemplo, los `id` de los commits son **etiquetas didácticas** (normalmente mensajes de commit); no son los hashes reales del repositorio.
- `gitGraph` es un **modelo didáctico** del historial: no representa el área de trabajo, conflictos, autores, fechas ni operaciones como `rebase`. Cada bloque explica sus límites.

---

## Licencia

Este material se distribuye bajo la licencia **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**: puedes usarlo, compartirlo y adaptarlo citando la autoría. Consulta el archivo [LICENSE](LICENSE) para los detalles.
