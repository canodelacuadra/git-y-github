# Plantillas de gitGraph

Esqueletos en formato `.mmd` (solo el código del diagrama, sin bloque Markdown) para copiar y adaptar. Son un recurso opcional: no son necesarios para usar Git.

| Archivo | Qué representa |
|---|---|
| [`01-historial-lineal.mmd`](01-historial-lineal.mmd) | Historial sin ramas, con varios commits en `main` |
| [`02-rama-feature.mmd`](02-rama-feature.mmd) | Rama de funcionalidad fusionada en `main` con etiqueta de versión |
| [`03-release-etiquetas.mmd`](03-release-etiquetas.mmd) | Rama de release y versiones etiquetadas |
| [`04-cherry-pick.mmd`](04-cherry-pick.mmd) | Commit de una rama copiado a `main` con `cherry-pick` |

## Cómo usarlas

1. Copia el archivo y renómbralo (por ejemplo `mi-proyecto.mmd`).
2. Ábrelo con la extensión **Mermaid Chart** de VS Code o pega su contenido en [mermaid.live](https://mermaid.live).
3. Para incrustarlo en un `.md`, envuélvelo en un bloque `mermaid`:

````markdown
```mermaid
gitGraph
    commit id: "Inicio"
    commit id: "Fin"
```
````

4. Cambia los textos y compara el resultado con `git log --oneline --graph --all --decorate`.

Consulta la sintaxis y los límites de `gitGraph` en [`../gitgraph-para-documentar.md`](../gitgraph-para-documentar.md).
