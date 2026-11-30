---
name: verificar-nivel
description: Valida un mapa, la progresión y los recursos integrados de Search and Run.
disable-model-invocation: true
argument-hint: 'ruta del mapa, p. ej. tiled/mapas/catacumbas.json'
---

Nivel o mapa: $ARGUMENTS

1. Resuelve el mapa en `tiled/mapas/` y consulta `docs/08_niveles/GUIA_CREACION_NIVELES.md`. Para nivel 1, contrasta también `docs/02_diseno/MAPA_NIVEL_1_APROBADO.txt` y `docs/02_diseno/ESPECIFICACION_NIVEL_1.md`. Si el mapa tiene cambios de diseño, repórtalos contra la referencia aprobada.
2. Ejecuta `npm run level:check -- <ruta-del-mapa>` con la ruta real. Si el cambio afecta varios mapas, aplica el mismo recorrido que CI a todos los afectados.
3. Selecciona pruebas existentes en `tests/world/`, `tests/systems/` y `tests/ui/`. Comprueba según el nivel la recolección de gemas, la apertura de la salida, las transiciones y el reinicio. Ejecuta `npm test` cuando el alcance abarque varios sistemas.
4. Si cambia la presentación, revisa `docs/03_recursos/manifest.json`, `docs/03_recursos/CONTRATO_TECNICO_RECURSOS_v0.2.md` y las pruebas en `tests/presentation/`. Verifica claves y rutas de spritesheets, animaciones o audio según el cambio.
5. Reporta los resultados del validador, las pruebas y, si fue posible, la comprobación en navegador. Registra los casos manuales pendientes.
