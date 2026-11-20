---
name: pr-descr
description: Genera la descripción de la PR de la rama actual (contra dev u otra base) como un bloque markdown copiable con las secciones Description, Jira Ticket, Test Steps y los títulos vacíos de Before/After Screenshot(s). Usar cuando el usuario pide "la descripción de la PR", "armame la PR" o similar.
argument-hint: "[rama-base (default: dev)] [links de Figma]"
---

# Descripción de PR

Argumentos: `$ARGUMENTS`. El primero, opcional, es la rama base (default `dev`).
Los links de `figma.com` que vengan en los argumentos son links de Figma, no
la rama base.
Todo en castellano, salvo los títulos de la plantilla.

## Pasos

1. Calculá el merge-base: `git merge-base HEAD <base>`. Usá **solo** lo que
   introduce esta rama: `git log --no-merges <merge-base>..HEAD` y
   `git diff <merge-base>...HEAD`. Ignorá lo que vino de merges de la base.
2. Leé los archivos modificados lo necesario para entender el cambio en
   términos funcionales, no solo el diff línea por línea.
3. Sacá el ticket del nombre de la rama (formato `PROYECTO-123`, por ejemplo
   `GROW-206_factory-infra-push` → `GROW-206`). Si no aparece en la rama,
   buscalo en los commits; si tampoco, dejá el link vacío y avisalo.
4. Armá la descripción con la plantilla de abajo y mostrala en **un único
   bloque de código** delimitado con cuatro backticks y `markdown`, para que se
   pueda copiar entera. Fuera del bloque, como mucho una línea con lo que no
   pudiste deducir.

## Contenido de cada sección

- **Description:** qué se cambió y por qué, en 2 a 6 viñetas cortas. Primero el
  problema o el objetivo, después la solución. Nombrá los componentes,
  features o content sources tocados con su ruta corta entre backticks. Sin
  relleno ni detalles de implementación obvios del diff.
- **Jira Ticket:** `- [TICKET](https://artear.atlassian.net/browse/TICKET)`.
- **Test Steps:** lista numerada de pasos manuales concretos para verificarlo
  **en localhost** (no sbx/dev): qué página o tipo de página abrir, qué hacer,
  qué resolución (mobile/desktop) si aplica y qué resultado esperar. Si hay
  content sources, incluí cómo consultarlos (por ejemplo, la URL de la API
  local de Fusion). No inventes URLs de notas: si hace falta una, pedí
  "abrir una nota de tipo X". No incluyas pasos para correr tests unitarios
  ni lint: el CI los corre automáticamente al pushear.
- **Figma (solo si se proveyó):** si hay links de Figma en los argumentos o
  en la conversación, referencialos:
  - En **Description**, una última viñeta `- Diseño: [Figma mobile](link) ·
    [Figma desktop](link)`, con la resolución de cada link. Si no se sabe la
    resolución, deducila del nombre del frame; si no se puede, usá
    `[Figma](link)` sin inventarla.
  - En **Test Steps**, en el paso donde se verifica lo visual, indicá que se
    compare contra el link de esa resolución.
  - Usá los links tal cual se pasaron. Si no se proveyó ninguno, no menciones
    Figma ni lo pidas.
- **Before Screenshot(s) / After Screenshot(s):** van siempre al final y
  **vacíos**, solo con el título, para que el usuario pegue las capturas. No
  pongas texto, placeholders ni links inventados.

## Plantilla

````markdown
## Description

- <qué se cambió y por qué>

## Jira Ticket

- [TICKET](https://artear.atlassian.net/browse/TICKET)

## Test Steps

1. <paso>
2. <resultado esperado>

## Before Screenshot(s)

## After Screenshot(s)
````

## Reglas

- No crees ni edites la PR, no hagas commit ni push: solo generá el texto.
- No agregues secciones que no estén en la plantilla.
