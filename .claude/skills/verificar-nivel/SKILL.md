---
name: verificar-nivel
description: Valida un mapa, la progresión y los recursos integrados de Search and Run.
disable-model-invocation: true
argument-hint: 'ruta del mapa, p. ej. tiled/mapas/catacumbas.json'
allowed-tools: Read, Glob, Grep, Agent, Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git show:*), Bash(node --version), Bash(npm test), Bash(npm test:*), Bash(npm run level:check:*), Bash(npm run -s level:check:*)
---

Nivel o mapa: $ARGUMENTS

1. **Localiza el mapa.** Los niveles de la campaña viven en `tiled/mapas/`. Si el mapa está en otra carpeta, indícalo. Comprueba si está registrado en `LEVELS` (`src/data/levels/index.ts`) y en qué posición. Un mapa válido que no esté registrado pasa `level:check`, pero nunca se juega. Consulta `docs/08_niveles/GUIA_CREACION_NIVELES.md`.
2. **Compáralo con la referencia correcta:**
   - Para los niveles de la campaña (`comienzo_mazmorras`, `catacumbas`, `sala_del_guardian`), la referencia es la versión del mapa en la base (`git diff`/`git show` contra la base) y las gemas de `CLAUDE.md`: en cada nivel deben sobrar entre 5 y 8.
   - El Blueprint v0.1 (`docs/02_diseno/MAPA_NIVEL_1_APROBADO.txt` y `ESPECIFICACION_NIVEL_1.md`) es solo referencia histórica. Contrástalo únicamente con `src/data/levels/level1.json` y con `tiled/mapas/nivel1_referencia.json`.
   - Reporta los cambios de diseño frente a la referencia. No los corrijas sin aprobación.
3. **Valida el mapa.** Ejecuta `npm run level:check -- <ruta-del-mapa>` con la ruta real. Usa Node `>=22.18` (compruébalo con `node --version`). Si el cambio afecta a varios mapas, valídalos todos como la CI. En Windows, ejecuta este bucle con la herramienta Bash:

   ```bash
   for mapa in tiled/mapas/*.json; do npm run -s level:check -- "$mapa"; done
   ```

4. **Ejecuta las pruebas.** Ejecuta `npm test` completo siempre que cambie un mapa. Es rápido, y los enemigos (`tests/enemies/`: Hunter, Patrol, GridWalker) dependen de cómo es el laberinto. Revisa en `tests/world/`, `tests/systems/`, `tests/enemies/` y `tests/ui/` que haya cobertura de la recolección de gemas, la apertura de la salida, las transiciones entre niveles y el reinicio de la run.
5. **Revisa los recursos si cambia la presentación.** Consulta `docs/03_recursos/manifest.json`, `docs/03_recursos/CONTRATO_TECNICO_RECURSOS_v0.2.md` y las pruebas de `tests/presentation/`. Verifica las claves y rutas de spritesheets, animaciones o audio según el cambio. Si cambia un estado en el manifest, verifica que se actualizó a mano la matriz (`MATRIZ_RECURSOS.csv` y `.xlsx`).
6. **Pide una revisión independiente** al agente `revisor-de-cambios`. Pásale la ruta del mapa, la base, el diff del mapa (o un resumen de los cambios si el JSON es muy largo), la salida de `level:check`, las pruebas ejecutadas y las referencias de los pasos 1, 2 y 5. Si el agente no está disponible, haz la revisión tú e indícalo. Comprueba sus hallazgos antes de reportarlos.
7. **Reporta** los resultados del validador, las pruebas, la revisión y, si fue posible, la comprobación en el navegador (`npm run dev` con `?nivel=<id>`). Registra los casos manuales pendientes.
