---
name: verificar-cambio
description: Revisa un diff y ejecuta las comprobaciones pertinentes del repositorio.
disable-model-invocation: true
argument-hint: 'criterio de aceptación o alcance'
allowed-tools: Read, Glob, Grep, Agent, Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git show:*), Bash(node --version), Bash(npm run typecheck), Bash(npm test), Bash(npm run build), Bash(npm run level:check:*), Bash(npm run -s level:check:*)
---

Alcance o criterio de aceptación: $ARGUMENTS

1. Delimita el diff. Para cambios locales, considera el índice, el árbol de trabajo y los archivos nuevos pertinentes. Para un PR, declara la base revisada.
2. Lee las instrucciones del repositorio y el criterio de aceptación. Usa Node `>=22.18`, como indica `engines` en `package.json` (la CI usa Node 22 con `npm ci`). Compruébalo con `node --version`. Con una versión menor, `level:check` no puede ejecutar los `.ts` directamente, y ese fallo no indica un mapa inválido. Ejecuta las comprobaciones de abajo.
3. Solicita al agente `revisor-de-cambios` una revisión independiente. El agente no tiene Bash, así que pásale el diff completo (o guárdalo en un archivo y dale la ruta), el contenido de los archivos nuevos sin seguimiento, la base, el criterio de aceptación y las referencias. Si el agente no está disponible, haz la revisión tú e indícalo.
4. Comprueba los hallazgos del agente antes de reportarlos. Reporta los hallazgos ordenados por impacto, con archivo y línea, los comandos y resultados observados, y lo que quedó pendiente con su motivo.

## Comprobaciones del repositorio

Ejecuta siempre lo mismo que la CI (`.github/workflows/ci.yml`): `npm run typecheck`, `npm test` y `npm run build`. Así una fase no se da por cerrada en local para luego fallar en la CI.

Si el cambio toca `tiled/`, `src/data/`, `src/world/` o `tools/levels/`, valida también todos los mapas, como la CI. En Windows, ejecuta este bucle con la herramienta Bash, no con PowerShell:

```bash
for mapa in tiled/mapas/*.json; do npm run -s level:check -- "$mapa"; done
```

Para mapas, progresión o recursos, aplica también el procedimiento de `../verificar-nivel/SKILL.md` (ruta relativa a esta skill). Si el cambio afecta a la entrega web, usa el checklist de publicación aplicable de `docs/07_publicacion/`. Registra aparte las comprobaciones en el navegador.
