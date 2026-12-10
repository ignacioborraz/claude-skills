# claude-skills

Skills personales de Claude Code para revisar y documentar PRs de pagebuilder.

## Instalación

```bash
git clone https://github.com/ignacioborraz/claude-skills.git ~/.claude/skills
```

## Skills

### `/crvw [rama-base] [nivel]`

Hace el code review de la rama actual contra `dev` y recorre los hallazgos de a uno.

- Antes de empezar, junta el contexto: ticket de Jira, Figma y comentarios de la PR (usa `gh`).
- Resume qué hace la rama y para cada hallazgo estima qué tan probable es que le pase a un usuario real.
- Por cada hallazgo da los pasos para reproducirlo en localhost y, si se pide, aplica el fix.
- Con `0. revisar actualizaciones` (después de un pull manual) chequea qué se corrigió y si aparecieron problemas nuevos.
- No hace commit, push ni pull.

### `/pr-descr [rama-base] [links de Figma]`

Genera la descripción de la PR en un bloque markdown listo para copiar, con estas secciones: Description, Jira Ticket, Test Steps y Before/After Screenshot(s).

## Requisitos opcionales

- MCP de Atlassian (Jira) y de Figma
- `gh` autenticado
