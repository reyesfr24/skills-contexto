<p align="center">
  <img src=".github/cabecera.svg" alt="Una conversación con el contexto al 96 % se guarda en mi-tarea.md, y una conversación nueva lo carga con el contexto al 4 %" width="100%">
</p>

<h1 align="center">guardar-contexto y cargar-contexto</h1>

<p align="center">
  Guarda el estado de una tarea, abre una conversación nueva con tu agente de IA
  y sigue por donde ibas.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-2f7d62" alt="Licencia MIT"></a>
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/formato-Agent_Skills-b0762a" alt="Formato Agent Skills"></a>
  <img src="https://img.shields.io/badge/idioma-español-35524b" alt="En español">
</p>

<p align="center">
  <a href="#instalación">Instalación</a> ·
  <a href="#cómo-se-usa">Cómo se usa</a> ·
  <a href="#varias-tareas-a-la-vez">Varias tareas</a> ·
  <a href="#qué-se-guarda">Qué se guarda</a> ·
  <a href="#preguntas-frecuentes">Preguntas</a>
</p>

---

Cuando una conversación se alarga, el contexto se llena. Si empiezas otra, el agente ya no sabe qué decidisteis, qué falló ni qué queda por hacer.

Estas dos skills pasan esa información de una conversación a otra en un documento Markdown que puedes leer y corregir. Siguen el formato abierto [Agent Skills](https://agentskills.io), así que no están atadas a un agente concreto: sirven en Claude Code, Codex y otros que lo admitan.

| Skill | Qué hace |
| :-- | :-- |
| **`guardar-contexto`** | Escribe el estado de la tarea en un documento, o actualiza el que ya tenía |
| **`cargar-contexto`** | Lo lee en la conversación nueva, lo compara con el código y te dice cuál es el siguiente paso |

## Instalación

Con [`skills`](https://github.com/vercel-labs/skills), que pregunta en qué agentes instalarlas (necesita Node.js):

```bash
npx skills add reyesfr24/skills-contexto -g
```

Con `-g` las tienes en todos tus proyectos; sin él, solo en el actual.

<details>
<summary><b>Instalación manual</b></summary>
<br>

Clona el repositorio:

```bash
git clone https://github.com/reyesfr24/skills-contexto.git
```

Copia las carpetas `guardar-contexto` y `cargar-contexto` donde tu agente busque las skills:

| Agente | Para todos tus proyectos | Solo para uno |
| :-- | :-- | :-- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Otros | Consulta su documentación | Consulta su documentación |

</details>

## Cómo se usa

**1. Guarda.** En la conversación que quieres dejar, invoca `guardar-contexto`.

**2. Abre una conversación nueva** en la misma carpeta del proyecto.

**3. Carga.** Invoca `cargar-contexto` con el nombre de la tarea.

| Agente | Guardar | Cargar |
| :-- | :-- | :-- |
| Claude Code | `/guardar-contexto` | `/cargar-contexto pagos` |
| Codex | `$guardar-contexto` | `$cargar-contexto pagos` |
| Cualquiera | «Guarda el contexto de esta tarea» | «Carga el contexto de pagos» |

El agente te resume dónde estabais y espera tu confirmación antes de empezar. Cuando esa conversación también se llene, repite: se actualiza el mismo documento y se conserva lo que siga siendo válido.

> [!TIP]
> Al guardar puedes elegir el nombre de la tarea y añadir instrucciones:
> `guardar-contexto pagos incluye los comandos de prueba`

> [!NOTE]
> Los documentos no dependen del agente: puedes guardar la tarea en uno y cargarla en otro.

## Varias tareas a la vez

Cada tarea tiene su propio documento, y guardar una no toca las demás:

```text
tu-proyecto/
└── .contextos/
    ├── pagos.md
    ├── migracion-bd.md
    └── rediseno-panel.md
```

```mermaid
flowchart LR
    A1[Conversación 1] -->|guardar| P[(pagos.md)]
    P -->|cargar| A2[Conversación 2]
    A2 -->|guardar| P
    B1[Conversación 3] -->|guardar| M[(migracion-bd.md)]
    M -->|cargar| B2[Conversación 4]
```

Si invocas `cargar-contexto` sin nombre y hay varias, te enseña la lista para que elijas.

## Qué se guarda

| Apartado | Contenido |
| :-- | :-- |
| **Objetivo** | Qué se quiere conseguir y cuándo se da por terminado |
| **Decisiones tomadas** | Qué se decidió, por qué y qué se descartó |
| **Hecho** | Lo completado, con las rutas de los archivos |
| **Estado actual** | Qué funciona, qué no y cómo están los tests |
| **Pendiente** | Los siguientes pasos, en orden |
| **Trampas** | Errores ya encontrados y lo que no se ve en el código |
| **Archivos clave** | Lo primero que hay que leer para seguir |

## Preguntas frecuentes

<details>
<summary><b>¿En qué se diferencia de compactar la conversación?</b></summary>
<br>

Compactar, como hace `/compact` en Claude Code, resume la conversación y sigue en ella. Aquí el resumen es un archivo de tu proyecto: puedes leerlo, corregirlo, usarlo días después y tener uno por tarea.

</details>

<details>
<summary><b>¿Se suben los documentos a mi repositorio?</b></summary>
<br>

Solo si tú los añades. Para evitarlo, pon esta línea en el `.gitignore` de tu proyecto:

```gitignore
.contextos/
```

Revísalos antes de compartirlos: pueden recoger detalles internos de lo que se habló.

</details>

<details>
<summary><b>¿Qué pasa al terminar la tarea?</b></summary>
<br>

El agente comprueba que no queda nada pendiente y te pregunta si la das por terminada. Solo borra el documento cuando se lo confirmas.

</details>

<details>
<summary><b>¿Puedo adaptarlas?</b></summary>
<br>

Sí. Cada skill es un único archivo de texto, [`guardar-contexto/SKILL.md`](guardar-contexto/SKILL.md) y [`cargar-contexto/SKILL.md`](cargar-contexto/SKILL.md). Cambia los apartados o las reglas a tu gusto.

</details>

## Contribuir

Si algo no funciona o tienes una idea, abre una [incidencia](https://github.com/reyesfr24/skills-contexto/issues) o un *pull request*.

## Licencia

[MIT](LICENSE) © Francisco Reyes. Proyecto independiente, sin relación con los fabricantes de los agentes que se mencionan.
