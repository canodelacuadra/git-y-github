# Plantillas reutilizables de gitGraph

Esqueletos en formato `.mmd` (solo el código del diagrama, sin bloque Markdown) listos para copiar, renombrar y adaptar en clase.

| Archivo | Qué representa | Qué cambiar |
|---|---|---|
| `01-historial-lineal.mmd` | Historial sin ramas | Los mensajes de los commits y su número |
| `02-rama-feature.mmd` | Rama de funcionalidad con merge y etiqueta | Nombre de rama, commits, id del merge y versión |
| `03-gitflow.mmd` | Flujo Git Flow completo con release y hotfix | Ramas, versiones y commits; adapta si tu flujo es más simple |
| `04-release-hotfix.mmd` | Release en preparación y hotfix urgente en `main` | Ramas, commits y tags |
| `05-conflicto-merge.mmd` | Merge de una rama que chocó con cambios en `main` | Nombres, commits y mensaje del merge |
| `06-cherry-pick.mmd` | Commit de `hotfix` copiado a `main` con `cherry-pick` | `id` del commit original; recuerda que debe estar definido |
| `07-etiquetas-versiones.mmd` | Versiones con etiquetas anotadas y release | Etiquetas y commits |

## Cómo usarlas

1. **Copia** el archivo y renómbralo (por ejemplo `mi-proyecto.mmd`).
2. Ábrelo con la extensión **Mermaid Chart** de VS Code, o pega su contenido en [mermaid.live](https://mermaid.live).
3. Para incrustarlo en un `.md`, envuélvelo en un bloque con la palabra `mermaid`:

````markdown
```mermaid
gitGraph
    commit id: "Inicio"
    commit id: "Fin"
```
````

4. Sustituye los textos de ejemplo por los de tu caso real. Antes de publicar, compara el diagrama con `git log --oneline --graph --all --decorate`.

## Reglas para adaptarlas

- `branch nombre` **crea la rama y se cambia a ella**; no pongas un `checkout` inmediatamente después.
- Antes de un `merge` en `main`, asegúrate de haber hecho `checkout main`.
- Cada `id` de commit debe ser único; usa mensajes cortos y claros (`feat:`, `fix:`, `docs:`…).
- En Mermaid, `merge` **siempre** dibuja un commit de merge. Si en Git fue fast-forward o squash, dibuja el resultado lineal o usa `--no-ff` en Git.
- `cherry-pick id: "..."` exige que el commit referenciado tenga un `id` definido y pertenezca a otra rama.
- Los `tag` se escriben entre comillas (`tag: "v1.0.0"`). En Git real, súbelos con `git push origin v1.0.0`.

## Plantilla adicional

Puedes consultar más ejemplos y explicación de cada opción en [`../08-chuleta-gitgraph.md`](../08-chuleta-gitgraph.md) y [`../06-flujos-trabajo-documentacion.md`](../06-flujos-trabajo-documentacion.md).
