# kukul-tools

Marketplace de plugins de Claude Code del equipo Kukul.

## Plugins

| Plugin | Qué incluye |
|---|---|
| `kukul-tools` | `/kukul-tools:build`, `/kukul-tools:pr-prep` y `/kukul-tools:pr-review` |

## Instalación

Desde la terminal:

```bash
claude plugin marketplace add valentinKukulSoft/kukul-tools
claude plugin install kukul-tools@kukul-tools
```

O desde una sesión de Claude Code:

```
/plugin marketplace add valentinKukulSoft/kukul-tools
/plugin install kukul-tools@kukul-tools
```

Para recibir cambios nuevos (reinicia Claude Code para aplicarlos):

```bash
claude plugin marketplace update kukul-tools
claude plugin update kukul-tools@kukul-tools
```

En sesión: `/plugin marketplace update kukul-tools`.

## Comandos

### `build`: del contexto al MR, sin pendientes

```
/kukul-tools:build <historia, iteración, ticket, ruta o idea> [rama-base]
```

Investiga en las fuentes del proyecto, el código y la documentación; pregunta en rondas cortas, con recomendación; escribe un diseño corto, implementa con pruebas y corre `pr-prep`. En cambios medianos y grandes, agentes sin contexto previo revisan en tres momentos: cuestionan la idea antes de las preguntas, revisan el diseño (lógica, plan y comprensión) y comparan el diseño con el código terminado. Sigue la idea de [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model), sin depender de su plugin. Si hay pantallas en Figma y su servidor MCP está conectado (`claude plugin install figma@claude-plugins-official`), las usa como referencia; la historia y los casos de uso son la fuente de verdad. No entrega pendientes: lo que queda abierto lo cierra en la misma sesión, con otra ronda de preguntas o en un MR aparte. Publica los MR si el usuario lo autorizó y nunca los integra. Las reglas del proyecto (`CLAUDE.md` y demás) mandan sobre las del comando.

### `pr-prep` y `pr-review`

Ambos comparan la rama actual contra una rama base y hacen un code-review que, además de buscar bugs, comprueba el diff contra las reglas escritas del proyecto (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `.claude/rules/*.md` y los `.md` que estos citen).

```
/kukul-tools:pr-prep   [rama-base] [nivel]
/kukul-tools:pr-review [rama-base] [nivel]
```

- `pr-prep`: tras la revisión, genera la descripción del PR en Markdown lista para pegar en GitHub.
- `pr-review`: tras la revisión, lista los archivos cambiados y la función de cada cambio. No genera descripción de PR.

**Parámetros** (opcionales, en cualquier orden):

- `rama-base`: default `develop`. Si no se indica, se pregunta.
- `nivel` del code-review: `low`, `medium`, `high` (default), `xhigh` o `max`. Si no se indica, se pregunta explicando las diferencias. Cuanto más alto, más cobertura y más hallazgos (algunos con menos certeza), a cambio de más tiempo y costo.

El nivel `ultra` (revisión multiagente en la nube) no se puede lanzar desde estos comandos; se ejecuta a mano con `/code-review ultra`.

## Estructura

```
.claude-plugin/marketplace.json
plugins/kukul-tools/
├── .claude-plugin/plugin.json
├── agents/
│   ├── design-critic.md
│   ├── design-reader.md
│   ├── drift-checker.md
│   ├── idea-challenger.md
│   └── plan-checker.md
├── commands/
│   ├── pr-prep.md
│   └── pr-review.md
└── skills/build/
    ├── SKILL.md
    └── design.md
```

Este repositorio es público: no subas secretos, rutas locales ni datos internos de proyectos.
