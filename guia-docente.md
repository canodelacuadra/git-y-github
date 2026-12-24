# Guía docente · Git y GitHub con Mermaid gitGraph

> Documento de apoyo para el profesorado que imparte los apuntes de Git y GitHub en el certificado de profesionalidad **IFCD0210 – Desarrollo de aplicaciones con tecnologías web** (módulo 2, *proceso de desarrollo del software y programación*).

## Índice

1. [Ficha de la acción formativa](#1-ficha-de-la-acción-formativa)
2. [Objetivos](#2-objetivos)
3. [Contenidos y materiales](#3-contenidos-y-materiales)
4. [Planificación en 5 sesiones](#4-planificación-en-5-sesiones)
5. [Metodología](#5-metodología)
6. [Evaluación](#6-evaluación)
7. [Atención a la diversidad y ritmos](#7-atención-a-la-diversidad-y-ritmos)
8. [Materiales y preparación del aula](#8-materiales-y-preparación-del-aula)
9. [Plan B sin conexión o sin GitHub](#9-plan-b-sin-conexión-o-sin-github)
10. [Problemas frecuentes y cómo atajarlos](#10-problemas-frecuentes-y-cómo-atajarlos)
11. [Continuidad y ampliaciones](#11-continuidad-y-ampliaciones)

---

## 1. Ficha de la acción formativa

| Campo | Valor |
|---|---|
| Certificado | IFCD0210 – Desarrollo de aplicaciones con tecnologías web |
| Módulo de referencia | Módulo 2 · Proceso de desarrollo del software y programación |
| Bloque | Control de versiones con Git, publicación en GitHub y documentación con Mermaid `gitGraph` |
| Duración | 10–12 horas presenciales (5 sesiones) + 3–4 horas de trabajo autónomo |
| Destinatarios | Alumnado sin experiencia previa en Git; se recomienda saber usar VS Code y Markdown básico |
| Modalidad | Presencial o semipresencial, con ordenador por alumno |
| Requisitos técnicos | Windows + Git Bash (se mencionan equivalencias para macOS/Linux), VS Code, cuenta de GitHub |
| Evaluación | Prueba teórica (30 %), prueba práctica (40 %) y taller del portafolio (30 %) |
| Licencia | CC BY 4.0 |

---

## 2. Objetivos

### Objetivo general

Aplicar el control de versiones con Git y la colaboración mediante GitHub en el desarrollo de un proyecto web, documentando el flujo de trabajo con diagramas Mermaid `gitGraph`.

### Objetivos específicos

Al terminar el bloque, el alumnado será capaz de:

1. Explicar qué es el control de versiones y distinguir Git de GitHub.
2. Instalar y configurar Git, y utilizar la terminal y VS Code para trabajar con repositorios.
3. Crear repositorios, preparar cambios y realizar commits atómicos con mensajes claros.
4. Gestionar el área de trabajo, el staging y el historial con `status`, `add`, `commit`, `log` y `diff`.
5. Configurar `.gitignore` y evitar subir secretos y archivos innecesarios.
6. Crear ramas, cambiar entre ellas, fusionarlas con criterio y resolver conflictos.
7. Conectar un repositorio local con GitHub, sincronizar cambios y colaborar mediante Pull Requests.
8. Deshacer cambios locales y publicados con la herramienta adecuada (`restore`, `amend`, `reset`, `revert`, `reflog`, `cherry-pick`).
9. Etiquetar versiones y publicar un sitio estático con GitHub Pages.
10. Leer e interpretar un diagrama `gitGraph`, dibujar el historial real de un proyecto y documentar las decisiones del equipo con rigor.

---

## 3. Contenidos y materiales

| Bloque | Contenidos clave | Material del alumno | Evidencia de aprendizaje |
|---|---|---|---|
| 00 | Git vs GitHub, tres zonas, estados, commit, ramas | `00-control-de-versiones-git.md` | Ejercicios 1–5 y chuleta |
| 01 | Instalación, configuración, terminal, VS Code | `01-instalacion-configuracion.md` | Configuración comprobada y primer `gitGraph` renderizado |
| 02 | `init`, `status`, `add`, `commit`, `log`, `diff`, `.gitignore` | `02-primer-repositorio-commits.md` | Repositorio local con 3 commits y `.gitignore` |
| 03 | Ramas, `switch`, fast-forward, `--no-ff`, conflictos | `03-ramas-y-fusiones.md` | Laboratorio `lab-ramas` con conflicto resuelto y tag |
| 04 | Remotos, `clone`, `fetch`, `pull`, `push`, PR, Pages | `04-repositorios-remotos-github.md` | Repositorio publicado y primera PR fusionada |
| 05 | `restore`, `amend`, `reset`, `revert`, `reflog`, `cherry-pick`, tags | `05-deshacer-y-recuperar.md` | Laboratorio `lab-deshacer` y ejercicios |
| 06 | GitHub Flow, Git Flow, trunk-based, documentación con `gitGraph` | `06-flujos-trabajo-documentacion.md` | `docs/historial.md` con diagramas y decisiones |
| 07–08 | Chuletas de Git y `gitGraph` | `07-chuleta-git.md`, `08-chuleta-gitgraph.md` | Uso como referencia en pruebas |
| 09 | Taller integrador | `09-taller-portafolio.md` | Portafolio publicado + documentación |
| Evaluación | Prueba teórica, prueba práctica y rúbrica | Carpeta `evaluacion/` | Notas y rúbricas |

Los archivos de `plantillas/` sirven para que el alumnado copie esqueletos `.mmd` y los adapte; también son útiles para proyectar ejemplos rápidos.

---

## 4. Planificación en 5 sesiones

La temporada puede ajustarse a 5 sesiones de 2–2,5 h (10–12 h). El trabajo autónomo (ejercicios y taller) se indica como deberes.

### Sesión 1 · Fundamentos, instalación y primeros commits (2,5 h)

| Tiempo | Actividad |
|---|---|
| 15 min | Presentación del bloque, diagnóstico inicial («¿qué es Git?»), contexto profesional |
| 30 min | Bloque 00: control de versiones, Git vs GitHub, tres zonas, commit, ramas; interpretar un `gitGraph` |
| 40 min | Bloque 01: instalar Git, configurar identidad y editor, Git Bash, VS Code, extensiones; primer `gitGraph` en preview |
| 50 min | Bloque 02: `init`, `add`, `commit`, `status`, `log`, `diff`; práctica guiada `landing` con 3 commits |
| 15 min | Cierre: `git status` limpio, diagrama lineal del historial, preguntas de salida |

**Deberes:** ejercicios 1–4 del bloque 02 y terminar la configuración si no dio tiempo.

### Sesión 2 · Ramas, merges y conflictos (2,5 h)

| Tiempo | Actividad |
|---|---|
| 20 min | Repaso con preguntas y corrección rápida de deberes |
| 30 min | Bloque 03: ramas, `branch`/`switch`, fast-forward frente a `--no-ff`; comparar con `gitGraph` |
| 40 min | Práctica guiada: crear rama, commits, volver a `main`, merge con `--no-ff` y etiqueta |
| 45 min | Laboratorio `lab-ramas`: provocar y resolver un conflicto paso a paso; `gitGraph` del resultado |
| 15 min | Puesta en común de errores típicos; quiz de interpretación de diagramas |

**Deberes:** ejercicios 5–6 del bloque 03; iniciar en casa las fases 0–2 del taller si no se han hecho en clase.

### Sesión 3 · GitHub, Pull Requests y publicación (2,5 h)

| Tiempo | Actividad |
|---|---|
| 20 min | Repaso de ramas y conflictos con un `gitGraph` proyectado |
| 45 min | Bloque 04: remotos, `clone`/`fetch`/`pull`/`push`, autenticación con GitHub, ramas remotas |
| 30 min | Demostración del flujo completo de una PR y de GitHub Pages |
| 45 min | Taller fases 3–4: publicar el portafolio en GitHub, subir etiqueta `v1.0.0` y activar Pages |
| 10 min | Comprobar URLs y estados `git status` |

**Deberes:** terminar de publicar el portafolio y traer la URL de Pages funcionando.

### Sesión 4 · Deshacer, flujos de trabajo y documentación (2 h)

| Tiempo | Actividad |
|---|---|
| 30 min | Bloque 05: mapa de deshacer, `restore`, `amend`, `reset`, `revert`, `reflog`, `cherry-pick`, etiquetas |
| 15 min | Laboratorio exprés `lab-deshacer`: `restore`, `revert`, `cherry-pick` |
| 30 min | Bloque 06: comparar GitHub Flow, Git Flow y trunk-based; elegir flujo y justificarlo |
| 25 min | Documentar con `gitGraph`: límites, buenas prácticas, de `git log` al diagrama; iniciar `docs/historial.md` |
| 10 min | Cierre: cada alumno identifica el estado de su taller y qué le falta |

**Deberes:** taller fases 5–6 completas (README con URL, PR, etiqueta `v1.1.0`, `docs/historial.md`). Traer el repositorio preparado para la prueba práctica.

### Sesión 5 · Taller, evaluación y cierre (2,5 h)

| Tiempo | Actividad |
|---|---|
| 15 min | Revisión rápida del taller y dudas frecuentes |
| 45 min | **Prueba teórica** (60 min si se amplía; ver archivo de evaluación) |
| 75 min | **Prueba práctica** (90 min si se amplía; se puede usar la sesión siguiente) |
| 15 min | Entrega de URLs, cierre y feedback |

**Deberes:** ninguno obligatorio. Alumnado que no termine la prueba práctica puede acordar entrega o recuperación.

> Si el grupo va más lento, las sesiones 3 y 4 pueden alargarse o dividirse en dos: el material está diseñado para autoconsumo y la guía no exige ir al mismo ritmo en todos los bloques.

---

## 5. Metodología

- **Aprender haciendo:** cada concepto va seguido de comandos reales en un repositorio de laboratorio. El alumnado no solo lee `gitGraph`: lo dibuja y lo compara con `git log`.
- **Patrón de cada bloque:** objetivo → teoría breve → ejemplo → «cópialo tú» → errores típicos → ejercicios con solución plegable → chuleta.
- **Soluciones plegadas:** en clase se recomienda proyectar el ejercicio sin abrir el `<details>` y abrirlo solo después del intento.
- **Doble dirección con `gitGraph`:** leer un diagrama y deducir comandos; escribir el diagrama de una secuencia de comandos. Es la competencia que más ayuda a consolidar ramas y merges.
- **Trabajo por parejas:** en la sesión 3 o 4, una persona crea la rama y la otra revisa la PR; después intercambian roles.
- **Aula invertida opcional:** los bloques 00 y 06 se pueden leer antes de clase para dedicar el tiempo presencial a la práctica.
- **Actualización constante:** los apuntes son repositorio vivo; invita al alumnado a detectar mejoras y proponerlas como PR.

---

## 6. Evaluación

### Instrumentos y peso

| Instrumento | Peso | Nota mínima orientativa | Evidencia |
|---|---:|---:|---|
| [Prueba teórica](evaluacion/prueba-teorica.md) | 30 % | 4/10 | Test, preguntas cortas, diagramas y caso escrito |
| [Prueba práctica](evaluacion/prueba-practica.md) | 40 % | 4/10 | Repositorio con ramas, conflicto, revert, cherry-pick, remoto, tag y documentación |
| [Taller del portafolio](09-taller-portafolio.md) | 30 % | 5/10 | Repositorio publicado, URL de Pages y `docs/historial.md` |
| **Total** | **100 %** | **5/10** | Nota final = 0,30·teoría + 0,40·práctica + 0,30·taller |

Criterios de superación:

- Nota final ponderada **≥ 5 puntos sobre 10**.
- Prueba práctica **≥ 4** y taller **≥ 5**; si no, se debe recuperar el instrumento correspondiente aunque la media salga alta.
- La prueba teórica con **< 4** también se recupera.

La descripción operativa de niveles y criterios está en [`evaluacion/rubrica.md`](evaluacion/rubrica.md). Las respuestas de la prueba teórica y la solución orientativa de la prueba práctica están en `evaluacion/soluciones/` y no deben distribuirse al alumnado antes de la prueba.

### Evaluación formativa (no calificativa)

- **Preguntas de salida** al final de cada sesión: `git status`, un diagrama dibujado a mano o una pregunta conceptual.
- **Revisión entre pares** de una PR o de un diagrama `gitGraph`: dos elogios y una mejora.
- **Ejercicios autocorregibles** de cada bloque: el alumnado compara su solución con el `<details>`.

### Recuperación

- **Prueba teórica:** examen de recuperación con la misma estructura u oral breve sobre los fallos.
- **Prueba práctica:** entrega corregida del repositorio resolviendo los criterios no alcanzados (ramas, conflicto, remoto, documentación).
- **Taller:** completar las fases pendientes y volver a entregar la URL y `docs/historial.md`.

---

## 7. Atención a la diversidad y ritmos

- **Alumnado que se atasca con la terminal:** permite editor + panel Source Control de VS Code como apoyo, pero exige que sepa explicar el comando equivalente. Los laboratorios tienen pasos muy guiados y se pueden repetir.
- **Alumnado que no tiene cuenta de GitHub:** facilitar la creación en clase; alternativa con remoto bare local (sección 9).
- **Alumnado avanzado:** proponer extensiones: configurar SSH con GitHub, usar `git rebase -i` en una rama local, `git bisect`, diseñar un Git Flow completo para un producto con dos versiones, o añadir una GitHub Action que valide enlaces.
- **Ritmo lento:** priorizar los bloques 00–04 y el taller hasta `v1.0.0`; los bloques 05–06 y la documentación completa pueden quedar como trabajo guiado o ampliación.
- **Errores como oportunidad:** los laboratorios están diseñados para equivocarse con red (`lab-ramas`, `lab-deshacer`, `reflog`); normaliza el error y muestra cómo diagnosticarlo con `git status` y `git log`.
- **Accesibilidad:** los diagramas se acompañan siempre de texto y tablas; evita depender solo del color para explicar ramas. Usa etiquetas cortas y letra grande al proyectar.

---

## 8. Materiales y preparación del aula

### Antes de la primera sesión

- [ ] Comprobar que Git está instalado en los equipos (o que el alumnado puede instalarlo).
- [ ] Instalar VS Code y las extensiones recomendadas: Git Graph, GitHub Pull Requests, Markdown Preview Mermaid Support, Mermaid Chart.
- [ ] Probar que la vista previa de Markdown renderiza Mermaid (o usar [mermaid.live](https://mermaid.live) como alternativa).
- [ ] Crear una cuenta de GitHub de demostración para el profesorado o usar la propia.
- [ ] Abrir una carpeta de trabajo limpia (por ejemplo `~/Desktop/IFCD0210-Git`) para los laboratorios.
- [ ] Decidir si se permite la chuleta de Git y `gitGraph` en la prueba práctica (recomendado: sí).
- [ ] Si el aula no tiene Internet fiable, preparar el plan B de la sección 9.

### Materiales por sesión

| Sesión | Material |
|---|---|
| 1 | Proyector, apuntes 00–02, terminal Git Bash, VS Code |
| 2 | Apuntes 03, pizarra o editor para dibujar `gitGraph`, mermaid.live |
| 3 | Cuenta de GitHub, apuntes 04, navegador |
| 4 | Apuntes 05–06, taller 09, `git log --graph` de ejemplo |
| 5 | Enunciados de evaluación, rúbricas, acceso a GitHub o remoto local |

---

## 9. Plan B sin conexión o sin GitHub

Si falla Internet, GitHub no está disponible o algún alumno no puede crear cuenta:

### Remoto local con repositorio bare

Desde la carpeta del proyecto `portafolio`:

```bash
# Crear un remoto «falso» en una carpeta hermana
git init --bare ../portafolio-remoto.git
git remote add origin ../portafolio-remoto.git
git push -u origin main
git push origin v1.0.0
git ls-remote --tags origin
```

- `git clone ../portafolio-remoto.git` funciona igual que con GitHub.
- Se pueden simular ramas, push, pull y rechazos por non-fast-forward.
- Las Pull Requests no existen como interfaz: se sustituyen por una revisión entre pares y un merge local con `--no-ff`.
- GitHub Pages no está disponible: se abre `index.html` en el navegador o se sirve con `python -m http.server 8000` si hay Python instalado.

### Si GitHub está disponible pero falla la autenticación

- Comprobar que el remoto es HTTPS (`git remote -v`).
- Volver a ejecutar `git push` y completar el inicio de sesión en el navegador.
- Si el equipo no abre navegador, usar un token de acceso personal (PAT) como contraseña, sin guardarlo en archivos del repositorio.

---

## 10. Problemas frecuentes y cómo atajarlos

| Síntoma | Causa habitual | Actuación rápida |
|---|---|---|
| `git: command not found` | PATH no actualizado o Git no instalado | Reabrir terminal/VS Code; reinstalar marcando opción de PATH |
| `Author identity unknown` | Falta `user.name` o `user.email` | `git config --global user.name` y `user.email` |
| El preview no dibuja Mermaid | Extensión o versión de VS Code | Instalar *Markdown Preview Mermaid Support*; probar en mermaid.live |
| `fatal: not a git repository` | Terminal en carpeta equivocada | `pwd`, `ls`, `cd` a la carpeta del repo |
| `Updates were rejected ... fetch first` | Remoto con commits nuevos | `git pull`, resolver y `git push`; nunca `--force` en `main` |
| `remote origin already exists` | Remoto duplicado o URL mal | `git remote -v`; `git remote set-url origin URL` |
| Conflicto en `index.html` | Dos ramas modificaron la misma línea | Abrir archivo, borrar marcadores, `git add`, `git commit`; o `git merge --abort` |
| `git branch -d` falla | Rama no fusionada o `main` local no actualizado | `git switch main`, `git pull --prune`; si de verdad se descarta, `-D` |
| Pages da 404 | Repo privado, Pages sin activar, falta `index.html` o despliegue en curso | Revisar Settings → Pages, esperar unos minutos y comprobar la URL |
| Etiqueta no aparece en GitHub | No se subió la etiqueta | `git push origin v1.0.0` o `git push --tags` |
| Alumno bloqueado con `reset --hard` | Miedo a perder trabajo | `git reflog`, crear rama de recuperación; enseñar el mapa de deshacer del bloque 05 |

---

## 11. Continuidad y ampliaciones

- **Relación con los apuntes de Mermaid:** este repositorio usa `gitGraph`, `flowchart` y `sequenceDiagram` como apoyo; se recomienda haber visto antes [Fundamentos Mermaid](../documentacion-tecnica-markdown-mermaid/01-fundamentos-mermaid.md) o al menos la sintaxis básica de `flowchart` y `sequenceDiagram`.
- **Siguientes pasos profesionales:** GitHub Actions (CI), firma de commits, SSH, `rebase` interactivo, `git bisect`, Git LFS, estrategias de ramas en equipos reales, seguridad de dependencias.
- **Conexión con el módulo de programación:** usar el repositorio del proyecto web del alumno como banco de pruebas para ramas y PR; documentar en `docs/historial.md` cada entrega evaluable.
- **Evaluación continua:** pedir al alumnado que añada una entrada al `docs/historial.md` en cada hito del proyecto, con un diagrama `gitGraph` y la decisión tomada. Así el control de versiones se convierte en parte de la documentación del producto.
