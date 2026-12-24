# Rúbrica de evaluación · Git y GitHub con gitGraph

> Instrumento de corrección para el profesorado del bloque de control de versiones (IFCD0210). Se puede entregar al alumnado al inicio del taller para que conozca los criterios.

## 1. Calificación final

| Instrumento | Peso | Máximo | Mínimo orientativo |
|---|---:|---:|---:|
| [Prueba teórica](prueba-teorica.md) | 30 % | 10 | 4 |
| [Prueba práctica](prueba-practica.md) | 40 % | 10 | 4 |
| [Taller del portafolio](../09-taller-portafolio.md) | 30 % | 10 | 5 |
| **Total** | **100 %** | | **Nota final ≥ 5** |

```text
Nota final = 0,30 × teoría + 0,40 × práctica + 0,30 × taller
```

- Se aprueba con nota final **≥ 5,0** y con la prueba práctica **≥ 4,0** y el taller **≥ 5,0**.
- Si un instrumento queda por debajo de su mínimo, se recupera aunque la media ponderada sea superior a 5.
- Las notas se expresan con un decimal.

## 2. Escala de niveles

| Nivel | Rango | Descripción general |
|---|---|---|
| **Excelente** | 9,0–10,0 | Resuelve con autonomía, sin errores relevantes, aplica buenas prácticas y explica sus decisiones. |
| **Competente** | 7,0–8,9 | Resuelve la tarea con pequeños errores no críticos; usa los comandos y diagramas correctos con ayuda puntual. |
| **En proceso** | 5,0–6,9 | Alcanza los objetivos básicos con errores corregibles; necesita apoyo o deja algún requisito incompleto. |
| **Insuficiente** | 0–4,9 | No alcanza los objetivos mínimos: faltan elementos esenciales, el historial no es correcto o el diagrama no representa la realidad. |

Para cada criterio se asigna una puntuación dentro de su peso (por ejemplo, un criterio de 2 puntos puede recibir 2,0 · 1,6 · 1,2 · 0,6 · 0). Los tramos orientativos por nivel son: Excelente 90–100 % del peso, Competente 70–89 %, En proceso 50–69 %, Insuficiente 0–49 %.

---

## 3. Rúbrica del taller del portafolio (10 puntos)

| Criterio | Peso | Excelente (90–100 %) | Competente (70–89 %) | En proceso (50–69 %) | Insuficiente (< 50 %) |
|---|---:|---|---|---|---|
| **1. Repositorio y commits** | 2,0 | Repositorio limpio; `.gitignore` funciona; commits atómicos con mensajes Conventional Commits; no hay archivos temporales ni secretos | Repositorio correcto; mensajes claros con algún fallo menor; `.gitignore` funciona | Existen commits y `.gitignore`, pero hay mensajes pobres, commits demasiado grandes o falta algún archivo | No hay repositorio válido, los commits no reflejan el proceso o se subieron secretos/archivos basura |
| **2. Ramas y fusiones** | 2,0 | `feature-estilos` y `feature-contacto` creadas desde `main`, fusionadas con `--no-ff`, borradas tras el merge; historial coherente | Usa ramas y merges correctamente con algún despiste menor (orden, mensaje, rama sin borrar) | Crea alguna rama pero no todas, o fusiona sin `--no-ff`, o deja ramas sin limpiar | No usa ramas o los merges no se completan; el trabajo se hace todo en `main` |
| **3. Conflicto** | 1,5 | Conflicto realmente provocado en la misma línea, resuelto combinando contenido, sin marcadores, documentado | Conflicto provocado y resuelto correctamente, pero sin combinación de contenido o con justificación floja | Conflicto provocado pero resuelto de forma incompleta, o marcadores en algún archivo | No hay conflicto o quedan marcadores en el proyecto |
| **4. GitHub, PR y Pages** | 2,0 | Repositorio remoto correcto; `main` sincronizada; PR revisada y fusionada con merge commit; URL de Pages funcionando; README actualizado | Remoto y Pages funcionan; PR fusionada con algún detalle mejorable (descripción breve, rama remota sin borrar) | Publica el repositorio o activa Pages, pero falta la PR o la URL no se comprueba | No publica en remoto o Pages no funciona y no hay evidencia |
| **5. Etiquetas y versiones** | 1,0 | `v1.0.0` y `v1.1.0` anotadas, con mensaje y subidas al remoto | Etiquetas creadas pero falta subir una o alguna es ligera | Solo hay una etiqueta o no se corresponde con la versión | No hay etiquetas |
| **6. Documentación `gitGraph`** | 1,5 | `docs/historial.md` con 2+ diagramas válidos y fieles al log real; decisiones explicadas; log real incluido; actualizado | Diagramas correctos con detalles menores (etiqueta poco clara, falta una decisión); log incluido | Diagrama incompleto o con alguna incoherencia con el log; explicación muy breve | No hay documento, el diagrama no renderiza o no se corresponde con el historial |

**Total: 10 puntos.**

Comentarios para el feedback: indicar fortalezas (máximo 2) y aspectos de mejora concretos y accionables (máximo 3), con el comando o sección que debe revisar.

---

## 4. Rúbrica de la prueba práctica (10 puntos)

| Criterio | Peso | Excelente (90–100 %) | Competente (70–89 %) | En proceso (50–69 %) | Insuficiente (< 50 %) |
|---|---:|---|---|---|---|
| **1. Repositorio, commits y `.gitignore`** | 2,0 | Dos commits correctos en `main`; `.gitignore` versionado; `debug.log` y `.env` ignorados; mensajes exactos y estructura limpia | Dos commits con algún archivo o mensaje mejorable; `.gitignore` funcional | Faltan commits o el `.gitignore` no ignora correctamente | No hay repositorio válido o no hay commits |
| **2. Rama, conflicto y merge** | 2,0 | Rama `feature-contacto` con su commit; conflicto en `<h1>` resuelto combinando textos; merge `--no-ff` con dos padres; rama borrada | Conflicto y merge correctos, con resolución simple o un despiste menor (rama sin borrar, mensaje) | Hay rama o merge, pero no se provoca el conflicto o el merge no es `--no-ff` | No hay rama, no hay merge o quedan marcadores |
| **3. Deshacer y copiar commits** | 2,0 | `revert` correcto (commit original + reversión, archivo eliminado); `cherry-pick` correcto con `aviso.txt`; `-D` justificado; commit de README | Ambas operaciones correctas con algún detalle menor (falta justificación, limpieza incompleta) | Solo una de las dos operaciones es correcta o hay errores recuperables | Usa `reset` en lugar de `revert`, no hace cherry-pick o el historial no lo refleja |
| **4. Etiqueta, remoto y publicación** | 2,0 | Etiqueta anotada `v1.0.0` subida y visible en `ls-remote`; remoto configurado; `main` sincronizada; Pages funcionando o remoto local bare correcto | Remoto y etiqueta correctos; falta evidencia de Pages/URL o algún detalle de configuración | Remoto configurado pero etiqueta no subida o `main` sin sincronizar | No hay remoto, no hay push o la etiqueta no existe |
| **5. Documentación con `gitGraph`** | 2,0 | Diagrama válido y fiel: dos commits iniciales, rama y merge de contacto, revert con `type: REVERSE`, rama `experimento`, cherry-pick y tag `v1.0.0`; decisiones completas; log real; commit subido y árbol limpio | Diagrama fiel con uno o dos detalles menores (id poco claro, falta una decisión); log o commit subido | Diagrama incompleto o con incoherencias frente al log; explicación breve; falta subir | No hay diagrama, no renderiza o no representa el historial real |

**Total: 10 puntos.** La nota de la prueba práctica es la suma directa de los cinco criterios. Ver la solución de referencia en [`soluciones/prueba-practica-soluciones.md`](soluciones/prueba-practica-soluciones.md).

---

## 5. Rúbrica de la prueba teórica (10 puntos)

La corrección es objetiva según la clave de [`soluciones/prueba-teorica-soluciones.md`](soluciones/prueba-teorica-soluciones.md):

| Bloque | Puntuación | Criterio |
|---|---:|---|
| I · Test de 20 preguntas | 3,0 | 0,15 por acierto; sin penalización por error |
| II · 4 preguntas cortas | 2,0 | 0,5 por pregunta; se valora la idea clave aunque no sea literal |
| III · 2 ejercicios de diagramas | 3,0 | 1,5 por ejercicio (0,3 cada apartado del ejercicio 1; 1 punto dibujo + 0,25 + 0,25 en el ejercicio 2) |
| IV · Caso práctico escrito | 2,0 | 0,5 por cada apartado a)–d) |
| **Total** | **10,0** | |

Niveles: Excelente 9,0–10,0 · Competente 7,0–8,9 · En proceso 5,0–6,9 · Insuficiente < 5,0. Nota mínima para superar: 4,0.

---

## 6. Autoevaluación del alumnado (antes de entregar)

Marca cada casilla cuando puedas demostrarlo con un comando o con un archivo:

**Taller del portafolio**

- [ ] Puedo enseñar mi repositorio en GitHub y la URL de Pages funcionando.
- [ ] `git status` en `main` está limpio y sincronizado con `origin/main`.
- [ ] En `git log --oneline --graph --decorate --all` veo al menos tres ramas fusionadas y un merge por cada una.
- [ ] Las etiquetas `v1.0.0` y `v1.1.0` aparecen en GitHub.
- [ ] `docs/historial.md` renderiza los diagramas y coincide con mi `git log`.
- [ ] No tengo `.env`, logs ni archivos temporales en el repositorio.

**Prueba práctica**

- [ ] `git log --oneline --graph` muestra el commit de merge de `feature-contacto`, el `Revert` de `error.txt` y la copia de `aviso.txt`.
- [ ] `error.txt` no existe; `aviso.txt` sí existe.
- [ ] `git branch -a` solo muestra `main` y `origin/main`.
- [ ] `git tag -n` muestra `v1.0.0` con mensaje y `git ls-remote --tags origin` también.
- [ ] `docs/historial.md` contiene la rama, el merge, el revert con `type: REVERSE`, el cherry-pick y la etiqueta.
- [ ] Puedo explicar en dos frases por qué usé `revert` en lugar de `reset` y qué hizo `cherry-pick`.

**Riesgos que debo revisar antes de entregar**

- [ ] No he escrito ninguna contraseña ni token en archivos del repositorio.
- [ ] No he usado `git push --force`.
- [ ] No quedan marcadores `<<<<<<<`, `=======` ni `>>>>>>>`.
- [ ] No he inventado commits, etiquetas ni hashes en la documentación.

---

## 7. Devolución de resultados y recuperación

- **Feedback en 48–72 h:** nota desglosada por criterios, dos fortalezas y hasta tres acciones concretas de mejora.
- **Revisión en clase (15 min):** proyectar un error frecuente (sin señalar a la persona) y pedir al grupo cómo diagnosticarlo con `git status` / `git log`.
- **Recuperación:**
  - Teoría: prueba con estructura equivalente u oral sobre los bloques fallados.
  - Práctica: entrega corregida del repositorio resolviendo los criterios no superados.
  - Taller: completar fases pendientes y reenviar URL y `docs/historial.md`.
- **Alumnado con evaluación positiva:** propuesta de ampliación (SSH, GitHub Actions, Git Flow completo, `rebase` interactivo) que puede contar como actividad de excelencia.
