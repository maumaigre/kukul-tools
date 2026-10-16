---
description: Revisa los cambios de la rama actual contra una rama base (con code-review según las reglas .md del proyecto) y lista los cambios realizados junto con su función
argument-hint: "[rama-base] [nivel: low|medium|high|xhigh|max]"
---

Vas a revisar los cambios de la rama actual de este repositorio, sin generar la descripción de PR. Sigue estos pasos en orden, sin saltarte ninguno.

## 1. Determinar la rama base y el nivel de revisión

`$ARGUMENTS` admite hasta dos valores, en cualquier orden. Un valor que sea exactamente `low`, `medium`, `high`, `xhigh` o `max` es el **nivel**; el otro es la **rama base**.

- **Rama base**: si se indicó, úsala. Si no, el default es `develop`, pero **antes de continuar** confírmalo con el usuario (AskUserQuestion): `develop` (Recommended) u otra rama.
- **Nivel de code-review**: si se indicó, úsalo. Si no, el default es `high`, pero **antes de continuar** confírmalo con el usuario (AskUserQuestion) explicando la diferencia entre niveles:
  - `low`: pocos hallazgos, solo los de alta confianza. El más rápido y barato; sirve como chequeo veloz.
  - `medium`: algo más de cobertura que `low`, sigue priorizando hallazgos confiables.
  - `high` (default): buen balance entre cobertura y ruido; recomendado para una revisión normal.
  - `xhigh`: revisión más profunda; más hallazgos, algunos con menos certeza. Más lento y costoso.
  - `max`: máxima cobertura; muchos hallazgos, varios inciertos que hay que triar. El más lento y costoso.
  - AskUserQuestion admite 4 opciones: ofrece `high` (Recommended), `medium`, `xhigh` y `max`; `low` queda disponible escribiéndolo en «Other». Pon en la descripción de cada opción su diferencia.
- Si faltan ambos valores, hazlos en una sola llamada de AskUserQuestion (dos preguntas).
- Si el usuario pide `ultra`, explícale que es una revisión multiagente en la nube que solo él puede lanzar con `/code-review ultra`, y pídele elegir otro nivel.
- Corre `git branch --show-current` para saber la rama actual y `git status` para verificar que no haya cambios sin commitear que puedan alterar el diff (si los hay, avisa al usuario antes de seguir).
- Valida que la rama base exista localmente o en el remoto (`git show-ref <rama-base>` / `git ls-remote --heads origin <rama-base>`).

## 2. Sincronizar y obtener el diff

- Corre `git fetch origin <rama-base>` (solo lectura) si existe remoto, para comparar contra la versión más actualizada de la rama base.
- Obtén el rango de cambios con:
  - `git log <rama-base>...HEAD --oneline`
  - `git diff <rama-base>...HEAD`
- Usa esta información como base de datos para los pasos 3 y 4. No inventes cambios que no estén en el diff.

## 3. Revisión de código completa

### 3.1 Reglas del proyecto

- Busca y lee las reglas escritas del proyecto actual en archivos `.md`: `CLAUDE.md` (raíz y subcarpetas tocadas por el diff), `AGENTS.md`, `CONTRIBUTING.md`, `.claude/rules/*.md` del repo y cualquier `.md` que esos archivos citen como norma (ej. `docs/...`).
- Extrae las reglas que se puedan verificar contra un diff (arquitectura y capas, nombrado, imports, estilos y tokens, i18n, manejo de errores, tests, comentarios, etc.). Usa solo lo que esté escrito en esos archivos; no apliques reglas de memoria ni de otro proyecto.
- Si no existe ningún archivo de reglas, avísalo y continúa solo con 3.2.

### 3.2 Code-review

- Invoca el skill `code-review` (herramienta Skill) apuntando al rango de cambios entre la rama actual y `<rama-base>`, con el nivel elegido en el paso 1, para detectar bugs de correctitud y oportunidades de simplificación/reuso.

### 3.3 Cumplimiento de reglas

- Revisa el diff contra las reglas de 3.1, solo sobre líneas añadidas o modificadas (no marques deuda preexistente). Esta comprobación es siempre completa, sin importar el nivel.
- Cada violación debe indicar `archivo:línea`, la regla incumplida y el `.md` (y sección) de donde sale.
- Omite las reglas que no se puedan comprobar con el diff.

### 3.4 Resultado

Lista TODOS los hallazgos de 3.2 y 3.3 ordenados por severidad (de Crítica a Baja), cada uno con este formato:

```
### H<n> [Severidad] <título corto>
- **Origen**: code-review | regla del proyecto (<archivo.md> §<sección>)
- **Ubicación**: `archivo:línea`
- **Cómo se replica**: <pasos, entrada o estado concretos que lo provocan>
- **Solución propuesta**: <cambio concreto, con fragmento de código si es breve>
```

- **Severidad**: `Crítica` (rompe funcionalidad, datos o seguridad; bloquea el merge), `Alta` (bug probable o regla importante incumplida), `Media` (riesgo moderado o deuda que conviene corregir ya), `Baja` (estilo, simplificación u observación menor).
- **Cómo se replica**: sale del código real del diff. Si es una violación de regla o no se puede reproducir en ejecución, indica qué comprobar y dónde (comando o lectura de `archivo:línea`) y aclara «no verificado en ejecución»; no inventes escenarios.
- **Solución propuesta**: el cambio concreto, no un consejo genérico.
- Si no hay hallazgos, dilo explícitamente y sigue al paso 4.

### 3.5 Comentarios en el PR/MR

Si hubo hallazgos, pregunta al usuario (AskUserQuestion) si quiere agregarlos como comentarios al PR/MR abierto de esta rama. Este comando no corrige código.

- Detecta el PR/MR abierto de la rama actual según el host de `git remote get-url origin`: GitHub → `gh pr view --json number,url,title`; GitLab → `glab mr view`. Si no hay PR/MR abierto o la CLI no está disponible o autenticada, avísalo y sáltate este paso.
- Opciones: «Sí, todos», «Elegir cuáles» y «No». Con «Elegir cuáles», pregunta con `multiSelect: true`, una opción por hallazgo (`H<n> [Severidad] título`). Admite 4 opciones por pregunta y 4 preguntas por llamada: reparte los hallazgos por severidad en preguntas de hasta 4 opciones; si hay más de 16, pregunta en rondas. Si a una pregunta le queda una sola opción, añade «Ninguno».
- Publica solo lo elegido y nada sin esa confirmación: los comentarios los ven el autor y el equipo.
- Un comentario por hallazgo, en español y tono constructivo, con severidad, descripción, cómo se replica y solución propuesta. Si la línea está en el diff, comenta en línea sobre `archivo:línea`: en GitHub, una sola review con `event: COMMENT` vía `gh api repos/<owner>/<repo>/pulls/<n>/reviews` (nunca `APPROVE` ni `REQUEST_CHANGES`); en GitLab, una discusión en línea vía `glab api` con los `diff_refs` de la MR. Si no se puede en línea, usa un comentario general (`gh pr comment` / `glab mr note`).
- Al terminar, indica cuántos comentarios se publicaron y el enlace al PR/MR.

## 4. Listar los cambios y su función

Con base en el diff/log del paso 2, arma un listado (NO el template de PR) con esta estructura:

```
## Archivos modificados

- <ruta/archivo>: <qué cambió y para qué sirve ese cambio, en 1-2 líneas, en español>
- <ruta/archivo>: ...
```

Reglas de llenado:

- Agrupa por archivo (o por módulo/feature si hay muchos archivos relacionados en la misma carpeta y el detalle por archivo sería redundante).
- Para cada entrada explica la **función** del cambio (qué comportamiento nuevo, corregido o modificado introduce), no solo una paráfrasis del diff línea por línea (evita cosas como "se agregó una línea").
- Si un cambio es puramente de estilo/formato/renombrado sin impacto funcional, indícalo explícitamente como tal (ej. "solo formato, sin cambio funcional").
- Basa todo en el diff/log real del paso 2; no inventes cambios ni funcionalidad que no esté en el código.
- Si hay hallazgos del paso 3 relacionados a una entrada específica, menciónalos ahí entre paréntesis (ej. "(⚠️ ver hallazgo de code-review: ...)" o "(⚠️ incumple regla de CLAUDE.md: ...)").

## 5. Entregar el resultado

Imprime el listado final en el chat. No generes descripción de PR, no guardes ningún archivo.
