---
name: guardar-contexto
description: Guarda en un documento el contexto de la tarea actual (objetivo, decisiones, estado y pendientes) para continuarla en una conversación nueva con cargar-contexto. Cada tarea tiene el suyo, así que puede haber varias a la vez. Úsalo cuando el usuario pida seguir en otra conversación o el contexto esté muy lleno.
license: MIT
---

Vamos a continuar esta tarea en una conversación nueva con el contexto limpio.

Al invocar esta skill, el usuario puede haber añadido el nombre de la tarea, instrucciones adicionales, las dos cosas o nada. Tenlo en cuenta en lo que sigue.

## 1. Elegir el documento

Cada tarea tiene su propio documento, `.contextos/<tarea>.md`, en la raíz del proyecto (la carpeta en la que se abrió la sesión, aunque ahora estés en otra). `<tarea>` es un nombre corto en minúsculas, sin tildes y con guiones, como `entregables` o `pruebas-de-carga`.

Mira qué documentos hay (`.contextos/*.md`) y decide cuál es el de esta tarea, en este orden:

1. Si el usuario ha dado un nombre, el de ese nombre. Si no existe, se crea, salvo que otro documento parezca ser de esta misma tarea: entonces, pregunta.
2. Si en esta conversación ya se ha usado un documento, con `cargar-contexto` o con un `guardar-contexto` anterior, ese mismo, salvo que la conversación haya pasado después a otra tarea.
3. Si no, lee el título y el objetivo de los que haya. Si uno es claramente de esta tarea, ese. Si ninguno lo es, crea uno nuevo con un nombre que la distinga de las demás, sin preguntar.
4. Si dudas entre actualizar uno que existe o crear otro, pregúntame antes de escribir.

Que haya documentos de otras tareas es lo normal: no hace falta avisar. No los modifiques ni los borres.

## 2. Escribirlo

Si el documento ya existe, léelo entero justo antes de escribir, aunque lo leyeras al principio de la conversación. Conserva las decisiones, lo hecho y las trampas que sigan siendo válidos, también lo que no se haya tocado en esta conversación. Añade lo nuevo, corrige lo que haya cambiado y quita de «Pendiente» lo que ya esté hecho.

Estructura:

# Contexto: <tarea, en una línea>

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
- Escribe para alguien que NO ha visto esta conversación.
- Sé concreto: rutas, nombres de funciones, comandos. Nada de "lo que hablamos".
- No copies bloques grandes de código: referencia el archivo y la línea.
- Trata solo de esta tarea. Si en la conversación se ha hablado de otra, no la mezcles.

## 3. Al terminar

Dime qué documento has creado o actualizado y cómo seguir en la conversación nueva: invocando la skill `cargar-contexto` con el nombre de la tarea. Escribe la orden exacta con la sintaxis del agente en el que estás (por ejemplo, `/cargar-contexto <tarea>` en Claude Code o `$cargar-contexto <tarea>` en Codex).
