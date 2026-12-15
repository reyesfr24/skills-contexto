---
name: retomar
description: Retoma una tarea a partir del documento de traspaso de una sesión anterior.
---

Lee `.claude/traspaso/TRASPASO.md` y los archivos de "Archivos clave".
Comprueba el estado real del código (git status/diff) contra lo que dice el documento.
Resúmeme en pocas líneas dónde estamos y cuál es el siguiente paso, y espera mi confirmación antes de empezar.

Si no existe `.claude/traspaso/TRASPASO.md`, dímelo y no hagas nada más.

Durante el trabajo:
- Ve actualizando la sección "Pendiente" de `TRASPASO.md` según completes pasos, para que siempre refleje el estado real.

Al terminar:
- Cuando todos los puntos de "Pendiente" estén hechos, comprueba que el proyecto compila y que los tests pasan.
- Hazme un resumen breve de lo implementado y pregúntame si damos la tarea por terminada.
- Solo cuando te lo confirme, borra `.claude/traspaso/TRASPASO.md`. Si la carpeta `.claude/traspaso/` queda vacía, bórrala también.
- Si la tarea no está terminada (quedan pendientes o algo falla), NO borres el archivo.