---
name: cargar-contexto
description: Carga el contexto de una tarea guardado con guardar-contexto en una conversación anterior, para seguir con ella. Si hay varias tareas guardadas, se elige cuál.
license: MIT
---

Al invocar esta skill, el usuario puede haber añadido el nombre de la tarea.

## 1. Elegir el documento

Cada tarea tiene su documento, `.contextos/<tarea>.md`, en la raíz del proyecto (la carpeta en la que se abrió la sesión).

- Si no hay ninguno, dímelo y no hagas nada más.
- Si el usuario ha indicado una tarea, usa el documento que corresponda por su nombre o, si no, por su título. Si no encaja ninguno o encajan varios, enséñame la lista y pregunta.
- Si no ha indicado ninguna y solo hay un documento, usa ese.
- Si no ha indicado ninguna y hay varios, enséñame la lista (nombre, título, fecha de modificación y en qué punto está, en una línea cada uno) y pregúntame cuál. No elijas por tu cuenta, ni siquiera el más reciente.

A partir de aquí, «el documento» es solo el elegido. No modifiques ni borres los de otras tareas.

## 2. Seguir con la tarea

Lee el documento entero y los archivos de "Archivos clave".
Comprueba el estado real del código (git status/diff) contra lo que dice el documento.
Resúmeme en pocas líneas qué tarea es, dónde estamos y cuál es el siguiente paso, y espera mi confirmación antes de empezar.

Durante el trabajo:
- Ve actualizando la sección "Pendiente" del documento según completes pasos, para que siempre refleje el estado real.
- Si más adelante se ejecuta `guardar-contexto` para esta tarea, se actualiza este mismo documento.

Al terminar:
- Cuando todos los puntos de "Pendiente" estén hechos, comprueba que el proyecto compila y que los tests pasan, si los tiene.
- Hazme un resumen breve de lo implementado y pregúntame si damos la tarea por terminada.
- Solo cuando te lo confirme, borra el documento de esta tarea. Si su carpeta queda vacía, bórrala también.
- Si la tarea no está terminada (quedan pendientes o algo falla), NO borres el documento.
