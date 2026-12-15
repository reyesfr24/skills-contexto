---
name: traspaso
description: Genera un documento de traspaso para continuar la tarea actual en una conversación nueva. Úsalo cuando el usuario pida seguir en otra conversación o el contexto esté muy lleno.
---

Vamos a continuar esta tarea en una conversación nueva con el contexto limpio.
Escribe (o sobrescribe) el archivo `.claude/traspaso/TRASPASO.md` con esta estructura:

## Objetivo
Qué queremos conseguir y por qué. Criterios de "terminado".

## Decisiones tomadas
Decisiones de diseño/arquitectura y el motivo de cada una. Alternativas descartadas y por qué.

## Hecho
Lista de lo completado, con rutas de archivos tocados.

## Estado actual
En qué punto exacto estamos. Qué funciona y qué no. Tests que pasan o fallan.

## Pendiente
Lista ordenada de los siguientes pasos, lo más concreta posible.

## Trampas y contexto no obvio
Bugs encontrados, cosas que no funcionaron, peculiaridades del código, comandos útiles.

## Archivos clave
Los archivos que hay que leer primero para retomar, con una línea de por qué.

Reglas:
- Si ya existe `TRASPASO.md`, léelo antes de escribir. Si es de esta misma tarea, conserva las decisiones, las trampas y lo hecho que sigan siendo válidos, y actualiza el resto. Si es de otra tarea, avísame antes de sobrescribirlo.
- Escribe para alguien que NO ha visto esta conversación.
- Sé concreto: rutas, nombres de funciones, comandos. Nada de "lo que hablamos".
- No copies bloques grandes de código: referencia el archivo y la línea.
- Instrucciones adicionales del usuario: $ARGUMENTS
