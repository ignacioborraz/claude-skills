# claude-skills

Skills personales de Claude Code para revisar y documentar PRs de pagebuilder.

## Instalación

```bash
git clone https://github.com/ignacioborraz/claude-skills.git ~/.claude/skills
```

## Skills

### `/crvw [rama-base] [nivel]`

Hace el code review de la rama actual contra `dev` y recorre los hallazgos de a uno.

Los dos parámetros son opcionales:
- `rama-base`: rama contra la que se compara. Por defecto, `dev`.
- `nivel`: profundidad del review (`low`, `medium`, `high`, `xhigh` o `max`). Si no se indica, usa el nivel por defecto de `/code-review`.

```text
/crvw                  # review contra dev
/crvw main             # review contra main
/crvw dev high         # review contra dev, más exhaustivo
```

- Antes de empezar, junta el contexto: ticket de Jira, Figma y comentarios de la PR (usa `gh`).
- Resume qué hace la rama y para cada hallazgo estima qué tan probable es que le pase a un usuario real.
- Por cada hallazgo da los pasos para reproducirlo en localhost y, si se pide, aplica el fix.
- Con `0. revisar actualizaciones` (después de un pull manual) chequea qué se corrigió y si aparecieron problemas nuevos.
- No hace commit, push ni pull.

### `/pr-descr [rama-base] [links de Figma]`

Genera la descripción de la PR en un bloque markdown listo para copiar, con estas secciones: Description, Jira Ticket, Test Steps y Before/After Screenshot(s).

Los dos parámetros son opcionales:
- `rama-base`: rama contra la que se compara. Por defecto, `dev`.
- `links de Figma`: se referencian en Description y en Test Steps. No hace falta pasarlos si ya están en la conversación (por ejemplo, después de `/crvw`).

```text
/pr-descr                                   # descripción contra dev
/pr-descr main                              # descripción contra main
/pr-descr https://figma.com/design/...      # contra dev, con link de Figma
/pr-descr dev <figma-mobile> <figma-desktop>   # links por resolución
```

## Requisitos opcionales

- MCP de Atlassian (Jira) y de Figma
- `gh` autenticado
