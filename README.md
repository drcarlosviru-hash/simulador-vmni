# 🚨 Mundo Emergencia — aprende jugando

**Entrar al mundo:** https://drcarlosviru-hash.github.io/simulador-vmni/mundo/

Mundo virtual de la emergencia por capítulos, con misiones, XP, rangos, insignias, exámenes con estrellas y un modo arcade (*Turno de noche*):

1. **La calle** · PHTLS (trauma prehospitalario)
2. **El parte** · AmbulancePad SUC (libro interactivo y simulador de parte asistencial)
3. **Box de trauma** · ATLS
4. **Laboratorio** · Gasometría y medio interno (diagrama de Davenport vivo, 4 vídeos narrados, simulador de casos en 4 niveles y analizador)
5. **Monitores** · Simulador de ECG y corazón (25 escenarios: síndromes coronarios, arritmias y bloqueos, con corazón animado, ECG de 12 derivaciones, ecocardiograma y casos clínicos)
6. **Parada** · Simulador PCR, algoritmo SVA ERC 2025
7. **Respira** · VMNI (repaso, guía visual, ventiladores, simulador y resúmenes de dos libros)
8. **Box vital** · Hiperpotasemia aguda (taller interactivo con ECG en vivo + simulador con monitor)
9. **Box de agudos** · CAD/EHH (taller interactivo + simulador hora a hora de 0 a 24 h)
10. **Fin de guardia** · TurnoValor (demo con datos ficticios)

**🩺 Paciente virtual (fase 1):** motor común de escenarios (`mundo/motor/`) con paciente 2,5D que respira y cambia según tus decisiones, monitor multiparamétrico (ECG, pletismografía, capnografía, PANI), auscultación sintetizada, ventilador de VMNI ajustable, modo tutor/examen y debriefing por competencias con línea temporal y repetición. Escenarios: insuficiencia respiratoria aguda (EAP hipertensivo o EPOC hipercápnico) El paciente virtual de parada cardiorrespiratoria se basa en el Simulador PCR · SVA ERC 2025 (`mundo/modulos/rcp.html?sim=1`), con paciente animado y repetición minuto a minuto en la evaluación.

Todos los capítulos están abiertos desde el inicio; el número es solo un orden sugerido. Formato de escenario documentado en `mundo/motor/FORMATO.md`.

El mapa cambia de cielo según la hora real (noche, amanecer, día, atardecer); se puede fijar tocando el reloj.

Las misiones se marcan solas leyendo el progreso que guarda cada módulo en el navegador. Preguntas y capítulos editables en `mundo/datos.js`.

---

# Simulador de VMNI

Simulador docente de ventilación mecánica no invasiva (VMNI) para urgencias y emergencias.

**Abrir el simulador:** https://drcarlosviru-hash.github.io/simulador-vmni/

Otros módulos:
- **Ventiladores en VMNI** (pantalla de cada equipo: bellavista, Servo-u, Hamilton T1, Monnal T60, Medumat): https://drcarlosviru-hash.github.io/simulador-vmni/ventiladores.html
- **Repaso de VMNI y fisiología** (10 lecciones): https://drcarlosviru-hash.github.io/simulador-vmni/repaso.html
- **Guía visual de VMNI** (flujogramas, casos, glosario): https://drcarlosviru-hash.github.io/simulador-vmni/guia.html
- **VMNI desde cero · bellavista** (guía explicada desde lo básico y simulador del bellavista 1000 con 10 casos de muy sencillos a muy complejos, montaje de tubuladura y mascarilla, trigger de flujo o de presión, asincronías, fuga y alto flujo con índice ROX; revisado por Javier Navarro, neumólogo de UCRI): https://drcarlosviru-hash.github.io/simulador-vmni/vmni-desde-cero.html

Resúmenes interactivos de los dos libros de referencia (redacción y esquemas propios; no sustituyen a los originales):
- **ERS Practical Handbook of Noninvasive Ventilation**, 2.ª ed., 2026 (49 fichas, 29 flujogramas, parámetros, asincronías, HACOR y casos): https://drcarlosviru-hash.github.io/simulador-vmni/libro-ers.html
- **Manual de Ventilación no Invasiva en la Insuficiencia Respiratoria Aguda**, coord. J. M. Carratalá Perales, 2017 (11 capítulos, 12 resúmenes visuales en láminas, figuras interactivas, test y lectura crítica): https://drcarlosviru-hash.github.io/simulador-vmni/manual-vni.html

## Qué incluye

- **Aprende:** conceptos básicos (disparo, empuje y ciclado; lectura de curvas; parámetros; equivalencias entre equipos; asincronías) y una autoevaluación.
- **Simula:** pulmón virtual con curvas de presión, flujo y volumen en tiempo real, programable al estilo bellavista, Servo o Weinmann.
- 29 casos clínicos por niveles (EPOC, edema agudo de pulmón, ICC + EPOC, obesidad-hipoventilación, neumonía hipoxémica y ELA), fármacos con efecto en el tiempo y eventos del paciente.
- **Presión control** (P-A/C y PCV), **Exp Trig automático**, alarma de presión inspiratoria máxima, fuga y lucha por exceso de presión.
- **Alto flujo**, interfase (oronasal, facial total, casco), humidificación (activa o HME) y compatibilidad de circuito y mascarilla.
- **HACOR en directo** (tablas de Duan 2017 para hipoxemia y 2019 para EPOC), **hoja de control** a 0, 1, 2 y 4 h y **decisión razonada**: seguir, alto flujo, retirar o intubar.
- **Tus ajustes frente a los libros:** la cifra de cada libro con su página. Donde no coinciden se muestran las dos; en la SpO₂ del hipercápnico se usa 88–92 %.
- Asincronías revisadas con una neumóloga: ante esfuerzos ineficaces, por orden, fuga → trigger → ciclado/soporte → auto-PEEP visible → agotamiento. Trigger del bellavista 0,5–2 L/min.

## Aviso

Herramienta con fines docentes. Modelo fisiológico simplificado; dosis y valores orientativos. Los nombres de los parámetros de cada equipo son aproximados y no reproducen su software. No sustituye al manual del equipo, a los protocolos del servicio ni al juicio clínico.

**Visitas:** contador GoatCounter sin cookies en todas las páginas (panel en `mundoemergencia.goatcounter.com`), con eventos «caso terminado».
