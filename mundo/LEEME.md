# Mundo Emergencia

- `index.html` — capítulos, misiones, XP, exámenes y Turno de noche.
- `escena.js` — dibujo del mapa (edificios, luces, vehículos, cielo según la hora) e iconos SVG.
- `datos.js` — **edita aquí** capítulos, misiones y preguntas (sin tocar el resto).
- `modulos/` — PHTLS, ATLS, RCP, AmbulancePad (libro + simulador; capturas en `modulos/img-ambulancepad/`) CAD/EHH (`cad-taller.html` + `cad-simulador.html`, que guarda cada caso en `cadehh_hist`) hiperpotasemia (`hk-taller.html` + `hk-simulador.html`, que guarda cada caso en `hiperk_hist`) y la demo de TurnoValor (las láminas de anatomía están en `modulos/img/`; OpenStax CC BY 4.0 y Gray's Anatomy 1918, dominio público).
- `modulos/atls11/` — libro interactivo ATLS 11.ª ed. (resúmenes propios, animaciones, casos, examen, fichas, calculadoras, claves para aprobar y modo podcast con audios en `audio/`). Sin figuras del manual, que tiene copyright del ACS.
- Los módulos de VMNI se cargan desde la raíz del repositorio (`../`).

Añadir un capítulo nuevo: copia un bloque en `CAPITULOS`, añade su posición en `POS` (index.html) y su icono en `ICONOS` (escena.js) y sus preguntas en `PREGUNTAS` con el mismo `id`.

El progreso se guarda en `localStorage` del navegador; se puede exportar e importar desde ⚙️.
