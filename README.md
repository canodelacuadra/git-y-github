# Git y GitHub: apuntes para IFCD0210

Apuntes de **Git y GitHub** para el alumnado del certificado de profesionalidad **IFCD0210 – Desarrollo de aplicaciones con tecnologías web**.

No forman un módulo cerrado ni hay que estudiarlos de principio a fin: están pensados como **material de consulta y trabajo progresivo**. Cuando en el curso necesites crear un repositorio, trabajar en una rama, publicar en GitHub o deshacer un cambio, abres el bloque correspondiente y sigues los pasos.

Cada documento combina una explicación breve, ejemplos reales de comandos y pasos guiados tipo **«Cópialo tú»** para practicar en tu propio ordenador.

---

## Índice

| # | Documento | Cuándo te sirve |
|---|---|---|
| 01 | [¿Qué es Git y qué es GitHub?](01-que-es-git-y-github.md) | Antes de empezar: entender qué problema resuelve Git, sus zonas y sus conceptos básicos |
| 02 | [Instalación y configuración](02-instalacion-y-configuracion.md) | Primera vez: instalar Git, Git Bash, configurar tu identidad y VS Code |
| 03 | [Primer repositorio y commits](03-primer-repositorio-commits.md) | Cuando vas a empezar un proyecto y necesitas guardar versiones con commits |
| 04 | [Ramas y fusiones](04-ramas-y-fusiones.md) | Cuando vas a trabajar en una funcionalidad aparte y necesitas fusionarla o resolver un conflicto |
| 05 | [Repositorios remotos y GitHub](05-repositorios-remotos-github.md) | Cuando quieres publicar tu proyecto en GitHub, colaborar con otras personas o usar GitHub Pages |
| 06 | [Deshacer y recuperar](06-deshacer-y-recuperar.md) | Cuando algo sale mal: descartar cambios, corregir commits, revertir, recuperar o etiquetar versiones |
| 07 | [Flujos de trabajo](07-flujos-de-trabajo.md) | Cuando trabajas en equipo o con versiones: GitHub Flow, Git Flow y trunk-based development |
| 08 | [Chuleta de Git](08-chuleta-git.md) | Como referencia rápida de comandos, pensada para imprimir |

### Recursos opcionales

| Recurso | Para qué |
|---|---|
| [`recursos/gitgraph-para-documentar.md`](recursos/gitgraph-para-documentar.md) | Dibujar el historial de ramas y versiones con Mermaid `gitGraph` (para README, apuntes o documentación del proyecto) |
| [`recursos/plantillas/`](recursos/plantillas/) | Cuatro plantillas `.mmd` listas para copiar y adaptar |

Los diagramas `gitGraph` que aparecen en los apuntes son solo una ayuda visual. Si tu visor no los dibuja, puedes leer el texto de la explicación sin problema; en `recursos/gitgraph-para-documentar.md` tienes la referencia de Mermaid.

---

## Empezar en 3 pasos

1. Instala **Git** y configura tu nombre y correo siguiendo el bloque [02](02-instalacion-y-configuracion.md).
2. Lee el bloque [01](01-que-es-git-y-github.md) para entender los conceptos y continúa con [03](03-primer-repositorio-commits.md) cuando vayas a crear tu primer repositorio.
3. Ten a mano la [chuleta de Git](08-chuleta-git.md) e imprime [`recursos/plantillas/`](recursos/plantillas/) solo si necesitas documentar el flujo con diagramas.

---

## Recorrido según lo que necesites

- **Voy a empezar un proyecto** → bloque 01, bloque 02 y bloque 03.
- **Necesito trabajar en una rama o resolver un conflicto** → bloque 04.
- **Quiero subir el proyecto a GitHub o publicar una web** → bloque 05.
- **Me he equivocado y quiero deshacer algo** → bloque 06.
- **Trabajamos en equipo o hay versiones que mantener** → bloque 07.
- **Solo quiero recordar un comando** → bloque 08 (chuleta).

Para el manejo diario te bastarán los bloques 03, 04 y 05; los demás los puedes consultar cuando el proyecto o el equipo lo pidan.

---

## Requisitos

- **Windows** con **Git Bash** (se incluye al instalar Git). Los comandos son válidos también en macOS o Linux; cuando algo cambia en PowerShell se indica en el texto.
- **Git 2.40 o superior** (recomendado; en los apuntes se usan comandos modernos como `git switch` y `git restore`).
- **VS Code** y las extensiones recomendadas: **Git Graph**, **GitHub Pull Requests** y, si quieres ver los diagramas Mermaid de los apuntes, **Markdown Preview Mermaid Support** o **Mermaid Chart**.
- Una cuenta gratuita en **GitHub** a partir del bloque 05.
- Opcional: [mermaid.live](https://mermaid.live) para probar diagramas sin instalar nada.

---

## Cómo usar estos apuntes en clase

- Los pasos **«Cópialo tú»** están pensados para repetirlos en tu ordenador en el mismo momento de la explicación.
- Las tablas de **Problemas frecuentes** al final de cada bloque sirven para resolver dudas sin tener que releer todo.
- El símbolo `>` introduce una idea clave o un consejo práctico.
- Los comandos escritos en bloques `bash` se teclean en **Git Bash**; los bloques `text` o `html` muestran archivos o salidas esperadas.
- En los ejemplos, `TU-USUARIO` representa tu usuario de GitHub y `~/Desktop` tu carpeta de escritorio.

---

## Estructura del repositorio

```text
git-gitgraph/
├── README.md
├── LICENSE
├── 01-que-es-git-y-github.md
├── 02-instalacion-y-configuracion.md
├── 03-primer-repositorio-commits.md
├── 04-ramas-y-fusiones.md
├── 05-repositorios-remotos-github.md
├── 06-deshacer-y-recuperar.md
├── 07-flujos-de-trabajo.md
├── 08-chuleta-git.md
└── recursos/
    ├── gitgraph-para-documentar.md
    └── plantillas/
        ├── README.md
        ├── 01-historial-lineal.mmd
        ├── 02-rama-feature.mmd
        ├── 03-release-etiquetas.mmd
        └── 04-cherry-pick.mmd
```

---

## Convenciones de los apuntes

- Los comandos de terminal se muestran para **Git Bash**; las salidas de ejemplo usan hashes ficticios (los tuyos serán distintos).
- En los diagramas de historial, las etiquetas de los commits son mensajes legibles; en Git real cada commit se identifica por un hash.
- Los diagramas Mermaid (`flowchart`, `sequenceDiagram`, `gitGraph`) son apoyo visual: no son un objetivo de aprendizaje por sí mismos.

---

## Licencia

Este material se distribuye bajo la licencia **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**: puedes usarlo, compartirlo y adaptarlo citando la autoría. Consulta el archivo [LICENSE](LICENSE) para los detalles.
