# skills-traspaso

Dos skills de [Claude Code](https://claude.com/claude-code) para seguir una
tarea en una conversación nueva, con el contexto limpio, sin perder lo que ya se
sabe de ella.

| Skill | Qué hace |
| --- | --- |
| `traspaso` | Escribe el estado de la tarea en `.claude/traspaso/TRASPASO.md`, dentro del proyecto |
| `retomar` | Lee ese documento en la conversación nueva, lo compara con el estado real del código y espera confirmación antes de seguir |

## Uso

1. En la conversación que se quiere dejar, escribe `/traspaso`. Admite
   instrucciones adicionales, como `/traspaso incluye los comandos de prueba`.
2. Abre una conversación nueva en la misma carpeta del proyecto y escribe
   `/retomar`.

Mientras se trabaja, `retomar` mantiene al día la lista de pendientes del
documento. Al terminar la tarea lo borra, siempre con confirmación previa.

Cada proyecto tiene un solo documento de traspaso: si ya existe y es de la misma tarea, `/traspaso` lo actualiza; si es de otra, avisa antes de sobrescribirlo. Para que no acabe en el repositorio del proyecto, añade
`.claude/traspaso/` a su `.gitignore`.

## Instalación

Clona el repositorio:

```bash
git clone https://github.com/reyesfr24/skills-traspaso.git ~/skills-traspaso
```

Copia las dos skills en la carpeta de skills de Claude Code:

```bash
mkdir -p ~/.claude/skills && cp -r ~/skills-traspaso/traspaso ~/skills-traspaso/retomar ~/.claude/skills/
```
