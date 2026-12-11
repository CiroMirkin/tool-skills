---
name: code:implement
description: Implementa un spec o un plan en pareja con el usuario, en etapas que se detienen para revisar y se commitean solo con su aprobación. También envuelve /matt:implement-spec.
disable-model-invocation: true
---

# Implement

Implementar un spec o un plan como **pair programming** de XP: el agente es el **driver**, que escribe el código, y el usuario es el **navigator**, que revisa, corrige el rumbo y aprueba. El trabajo avanza en **etapas**; cada una termina en un **checkpoint** donde el driver se detiene, y se commitea cuando el navigator la aprueba.

Al empezar, invocar `code:dev-work` con la Skill tool: sus principios rigen todo el trabajo.

## Qué es una etapa

La unidad que el navigator revisa de una sentada y que deja el repo verde y commiteable:

- resuelve una sola cosa del plan (un ticket, un paso o una parte de uno) y se describe en una oración;
- termina con el typecheck y los tests involucrados en verde;
- su diff se lee completo en pocos minutos; si no, se parte en dos.

## Pasos

1. **Encontrar el plan**, en lo que el usuario pase con el comando o en la conversación:
   - **Spec con tickets** (salida de `/matt:to-spec` y `/matt:to-tickets`): leer `~/.claude/skills/matt:implement-spec/SKILL.md` y tomar de ahí cómo leer el spec, el issue tracker y el **task graph**. Cada ticket es una etapa, o varias si no cumple la definición de etapa. El orden sale de la **frontier**: una etapa a la vez, siempre de un ticket sin bloqueos.
   - **Plan, spec sin tickets o pedido suelto**: partirlo en etapas.
   - **Nada**: pedir el spec o el plan y esperar a tenerlo.

   Hecho cuando cada parte del plan está cubierta por alguna etapa.

2. **Acordar las etapas.** Mostrar la lista numerada: una oración por etapa, los archivos que probablemente toque y cómo se va a verificar. Es el primer checkpoint: esperar a que el usuario la apruebe o la ajuste.

3. **Preparar la rama** con la regla de rama propia de `code:dev-work`; con un spec de tickets, es la rama de integración de `matt:implement-spec`. Si hay cambios sin commitear ajenos al plan, preguntar qué hacer con ellos antes de editar.

4. **Por cada etapa, en orden:**
   1. Anunciar la etapa en una línea.
   2. Implementarla con `matt:tdd` (test en rojo primero) y verificarla con el typecheck y los **tests involucrados**: los que la etapa escribió o cambió y los que ejercitan el código que tocó. La suite completa queda para el cierre.
   3. **Checkpoint.** Detenerse y explicar el diff de la etapa invocando `tools:tell-me` con la Skill tool. Mostrar:
      - `git diff --stat`;
      - la explicación de `tools:tell-me`, que destaque lo que pide criterio: decisiones de diseño, nombres, desvíos del plan;
      - la evidencia de la verificación (comando y resultado de los tests involucrados);
      - el mensaje de commit propuesto;
      - y, en un párrafo aparte al final, la pregunta de si se aprueba la etapa.
   4. Según la respuesta:
      - **Aprobación explícita** ("ok", "dale", "commit", "aprobado"): commitear solo los archivos de la etapa, con los cambios que el usuario haya hecho a mano en ellos, siguiendo **Commits y push** de `code:dev-work`. Cada etapa aprobada es un commit chico y ordenado; sin aprobación no hay commit. Si la etapa completa un ticket, cerrarlo como lo cierra el tracker. Recién entonces pasar a la siguiente etapa.
      - **Ajustes**, comentados o hechos a mano por el usuario: releer el diff para incorporar sus ediciones, aplicar los cambios, volver a correr los tests involucrados y repetir el checkpoint.
      - **Rehacer o descartar**: decir qué archivos se pierden y esperar la confirmación antes de restaurarlos.
      - **Cambio de plan**: actualizar las etapas pendientes y mostrarlas antes de seguir.
      - **Una pregunta o un comentario**: contestarlo con el checkpoint abierto; el commit espera la aprobación.

5. **Cerrar.** Con todas las etapas del spec o plan commiteadas, correr la suite completa una sola vez; si algo falla, el arreglo es una etapa más, con su checkpoint. Después invocar `matt:code-review` sobre la rama y presentar los hallazgos. Los arreglos que el usuario elija son una etapa más, con su checkpoint. Terminar con la lista de commits de la sesión y pedir permiso para el push como indica `code:dev-work`; si el tracker cierra trabajo con pull requests, preguntar también si abrir uno.

## El ritmo del pair

- Una etapa a la vez y en el hilo principal, para que el navigator vea cada cambio en el orden en que se escribe. La exploración del código o de la documentación puede ir a un subagente, como en `matt:implement-spec`, que guarda sus notas para las etapas siguientes.
- Pensar en voz alta: cuando una etapa pide una decisión que el plan no previó, detenerse y plantearla antes de escribirla, con la opción que el driver recomienda.
- El navigator puede tomar el teclado: lo que edite durante una etapa es parte de esa etapa.
