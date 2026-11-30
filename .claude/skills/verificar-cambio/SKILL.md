---
name: verificar-cambio
description: Revisa un diff y ejecuta las comprobaciones pertinentes del repositorio.
disable-model-invocation: true
argument-hint: 'criterio de aceptación o alcance'
---

Alcance o criterio de aceptación: $ARGUMENTS

1. Delimita el diff. Para cambios locales, considera índice, árbol de trabajo y archivos nuevos pertinentes. Para un PR, declara la base revisada.
2. Lee las instrucciones del repositorio y el criterio de aceptación. Ejecuta las verificaciones aplicables de abajo. Usa la versión de Node y el entorno de CI del proyecto.
3. Solicita al agente `revisor-de-cambios` una revisión independiente. Pásale el diff o los fragmentos relevantes, los archivos nuevos pertinentes, la base, el criterio de aceptación y las referencias. Si el agente no está disponible, realiza la revisión directamente e indícalo.
4. Reporta hallazgos ordenados por impacto con archivo y línea, comandos y resultados observados, y lo que quedó pendiente con su motivo.

## Comprobaciones del repositorio

Ejecuta `npm run typecheck` y `npm test`. Para mapas, progresión o recursos, aplica el procedimiento de `../verificar-nivel/SKILL.md`, relativo a esta skill. Para cambios que afecten la entrega web, ejecuta `npm run build` y usa el checklist de publicación aplicable en `docs/07_publicacion/`. Registra las comprobaciones en navegador por separado.
