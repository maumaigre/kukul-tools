---
description: Revisa los cambios de la rama actual contra una rama base (con code-review según las reglas .md del proyecto) y genera la descripción del PR en formato Markdown
argument-hint: "[rama-base] [nivel: low|medium|high|xhigh|max]"
---

Vas a preparar un Pull Request de la rama actual de este repositorio. Sigue estos pasos en orden, sin saltarte ninguno.

## 1. Determinar la rama base y el nivel de revisión

`$ARGUMENTS` admite hasta dos valores, en cualquier orden. Un valor que sea exactamente `low`, `medium`, `high`, `xhigh` o `max` es el **nivel**; el otro es la **rama base**.

- **Rama base**: si se indicó, úsala. Si no, el default es `develop`, pero **antes de continuar** confírmalo con el usuario (AskUserQuestion): `develop` (Recommended) u otra rama.
- **Nivel de code-review**: si se indicó, úsalo. Si no, el default es `high`, pero **antes de continuar** confírmalo con el usuario (AskUserQuestion) explicando la diferencia entre niveles:
  - `low`: pocos hallazgos, solo los de alta confianza. El más rápido y barato; sirve como chequeo veloz.
  - `medium`: algo más de cobertura que `low`, sigue priorizando hallazgos confiables.
  - `high` (default): buen balance entre cobertura y ruido; recomendado para un PR normal.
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

Antes de generar el PR, lista TODOS los hallazgos de 3.2 y 3.3 ordenados por severidad (de Crítica a Baja), cada uno con este formato:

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

### 3.5 Qué corregir antes del PR

Si hubo hallazgos, **antes de generar la descripción** pregunta al usuario cuáles quiere solucionar:

- Usa AskUserQuestion con `multiSelect: true`, una opción por hallazgo (`H<n> [Severidad] título`). Admite 4 opciones por pregunta y 4 preguntas por llamada: reparte los hallazgos por severidad en preguntas de hasta 4 opciones; si hay más de 16, pregunta en rondas. Si a una pregunta le queda una sola opción, añade «Ninguno». No marcar ninguno equivale a continuar sin corregir.
- Aplica solo los hallazgos elegidos, con el cambio mínimo de su «Solución propuesta» y sin refactors extra. No hagas commit ni push: avisa qué archivos tocaste para que el usuario los revise y los commitee.
- Si corregiste algo, ejecuta las verificaciones que indiquen las reglas del proyecto (formato, analyze, tests, etc.) y vuelve a leer el diff (paso 2, sumando `git diff` de los cambios sin commitear) antes de generar la descripción.
- Los hallazgos no elegidos quedan como pendientes.

## 4. Generar la descripción del PR

Con base en el diff/log del paso 2 y los hallazgos del paso 3, completa este template exacto (headers en inglés, fijos):

```
## Module

## Description

## Screenshots:

## Types of changes
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Change request (fix or feature that would cause existing functionality to change)
## Checklist of functionalities:
```

Reglas de llenado:

- **Module**: infiere la(s) carpeta(s)/módulo(s)/feature(s) principales tocadas a partir de las rutas de archivos que aparecen en el diff (ej. `src/routes/<recurso>`, `src/services/<x>`, `lib/features/<feature>`, según la estructura real del repositorio). Si toca varias, sepáralas por coma.
- **Description**: resumen conciso en español del qué y el porqué del cambio, basado en los commits y el diff real (no genérico).
- **Screenshots**: deja el placeholder `_Agregar capturas si aplica_` (no se generan imágenes).
- **Types of changes**: marca con `[X]` la casilla que mejor aplique según los commits/diff. Normalmente solo una; si aplica más de una, márcalas todas.
- **Checklist of functionalities**: lista en español, en formato checkbox (`- [ ] ...`), con comportamientos concretos y verificables que introduce o modifica el cambio (no descripciones vagas).

## 5. Entregar el resultado

Imprime el PR description final dentro de un bloque \`\`\`markdown en el chat, listo para copiar y pegar tal cual en GitHub. No guardes ningún archivo. Debajo del bloque, lista como pendientes (título y severidad) los hallazgos que el usuario decidió no corregir.
