# AC4 — Reflexión crítica individual

**Estudiante:** Alejandro Bejarano Rodríguez · **Proyecto:** gem5 GEMM (EL4314)

*Estructura según el ciclo reflexivo de Gibbs (1988).*

**Descripción.** Mi parte del proyecto fue la automatización de scripts (run_e2.sh,
run_e4.sh), el experimento E2 (arquitectura superescalar: barrido de ancho de emisión y
ROB) y el experimento E4 (multiprocesador: speedup y eficiencia con 1 a 8 núcleos O3).
Empecé sin haber usado gem5, sin conocer los parámetros internos del modelo O3CPU y
sin haber escrito código OpenMP. De las 12 competencias de mi matriz, 7 estaban en 0 o 1.

**Sentimientos.** Al comenzar el proyecto tuve preocupaciones reales sobre el tiempo:
gran parte del trabajo quedó concentrado en la última semana y no conocía ninguna de
las herramientas principales. Sin embargo, lo que más me sorprendió fue la capacidad
de organización del grupo: cada integrante se enfocó en su parte y avanzó con suficiente
rapidez para que las dependencias entre experimentos no se convirtieran en bloqueos.
Yohel levantó el entorno Docker antes de que lo necesitáramos, Julio entregó los
benchmarks a tiempo, y eso me permitió escribir los scripts de E2 y E4 sobre una base
que ya funcionaba. Las preocupaciones por el tiempo desaparecieron a medida que los
resultados iban confirmando los patrones teóricos (IPC que se estanca con ancho ≥ 2,
eficiencia ≈ 98 % con 8 núcleos): ver que los datos tenían sentido fue la mejor señal
de que el trabajo estaba bien hecho. Lo último en cerrarse fue la parte escrita
(informe, documentos AC y video), que también se elaboró con prisa; el resultado fue
adecuado, pero habría sido mejor distribuir esa carga a lo largo del proyecto.

**Evaluación.** Las tres brechas prioritarias se cumplieron:
- El script de E2 lanza 12 corridas con un solo comando y el grupo lo usó sin modificaciones.
- Identifiqué con estadísticas de gem5 (`rename_rob_full`, `lsq_full_events`, miss rate de dcache)
  el recurso que satura el IPC en ancho ≥ 2: la caché L1D, no el ancho de emisión.
- Corrí E4 con 1, 2, 4 y 8 núcleos; el speedup empírico (7.823 con 8 núcleos) y la
  eficiencia de 97,78 % a 100 % permiten estimar una fracción serial de ≈ 0,36 %.

| Competencia | Inicial | Final |
|---|---|---|
| Scripts Bash y paralelismo (1) | 1 | 2 |
| Extracción de métricas gem5, ROI (2) | 0 | 2 |
| Configuración gem5 modo SE (3) | 0 | 1 |
| Microarquitectura superescalar (4) | 1 | 2 |
| IPC / CPI y cuello de botella (5) | 1 | 2 |
| OpenMP, paralelismo (6) | 0 | 1 |
| Ley de Amdahl aplicada (7) | 0 | 1 |
| Git en equipo (8) | 2 | 2 |
| Docker (9) | 1 | 2 |
| Compilación cruzada AArch64 (10) | 0 | 1 |
| Visualización con Matplotlib (11) | 1 | 2 |
| Trabajo bajo presión (12) | 1 | 2 |

Mi nivel promedio subió de ≈ 0.9 a ≈ 1.75. Ninguna competencia llegó a 3; en varias
(configurar gem5 desde cero, OpenMP avanzado, compilación cruzada) llegué a nivel 1
porque el trabajo lo realicé con ayuda de los compañeros o de la IA, y aunque entiendo
el resultado no podría reproducirlo completamente solo.

**Análisis de las estrategias.**

- *Consulta a compañeros: la estrategia más eficaz para desbloquear.* Las preguntas
  directas a Yohel (entorno Docker, parámetros de gem5) y a Julio (benchmarks y ROI)
  me permitieron avanzar en horas lo que habría tardado días solo. El repositorio como
  punto de verdad fue indispensable: podía leer el código de los compañeros y construir
  sobre él sin esperar explicaciones. Diseñé `parse_stats.py` y los scripts de
  automatización (`run_e1.sh`, `run_e2.sh`, `run_e4.sh`, `plot_results.py`), consultando
  los benchmarks de Julio en `src/` y el entorno Docker de Yohel como base.
- *IA generativa: eficaz para comprender, menos eficaz para producir código sin errores.*
  La usé para que me explicara el significado de `rename_rob_full`, la fórmula de Amdahl
  y la estructura de los documentos AC. Cuando le pedí código Bash, el primer borrador
  del script fallaba porque la IA no conocía la versión exacta de gem5 ni los nombres de
  parámetros correctos. Corregirlo me costó más tiempo que haberlo escrito yo desde la
  plantilla de Julio. La IA funcionó mejor como explicador que como generador de código
  específico para gem5.
- *Lectura de código existente: eficaz y subestimada al inicio.* Leer
  `run_e1.sh` y `parse_stats.py` antes de escribir mis propios scripts habría sido lo
  primero que debí hacer. Sin embargo, al principio intenté buscar documentación externa
  de gem5 en vez de mirar lo que ya estaba en el repositorio. Cambié de estrategia en
  la entrada 3 de la bitácora y desde entonces fue el camino más rápido.
- *Prueba y error: costosa en tiempo, pero necesaria.* Probar opciones de `se.py` sin
  entender su efecto generaba corridas inválidas que descartaba al leer el stats.txt.
  Habría sido más eficiente primero leer la plantilla (COD) y luego experimentar con
  variaciones pequeñas.

**Conclusión.** Aprendo mejor cuando parto de algo que ya funciona y lo modifico de
forma controlada. El repositorio compartido convirtió el trabajo de los compañeros en
el mejor recurso de aprendizaje del proyecto. La IA es un apoyo valioso para explicar
conceptos y sugerir enfoques, pero necesita ser verificada con simulaciones reales,
especialmente cuando el contexto es muy específico (versión exacta de gem5, nombres de
parámetros).

**Plan de acción.** Ante la próxima tecnología nueva: (1) iniciar el trabajo práctico
tan pronto como el enunciado esté disponible; concentrar todo el esfuerzo en la última
semana aumenta el riesgo de errores y deja poco tiempo para revisar los resultados;
(2) leer primero el código existente y la documentación oficial antes de preguntar a la
IA; (3) usar la IA para explicar, no para escribir, cuando el contexto es muy específico;
(4) distribuir la carga de los entregables escritos (informe, documentos AC, video) a
lo largo de todo el proyecto y no dejarlos para el final, porque también requieren tiempo
y concentración.

**Aporte al video (2 min de aprendizaje continuo).** Lo que necesitábamos: entender cómo
funciona un núcleo superescalar fuera de orden bajo distintas configuraciones y cómo
escala el paralelismo entre núcleos. Lo que hicimos: scripts automatizados que barren
los parámetros clave y extraen las métricas directamente de gem5, apoyándonos en el
código del grupo como base. Lo que funcionó: el repositorio como punto de verdad
compartido, que permitió construir sobre el trabajo de los compañeros sin duplicar
esfuerzo, y verificar cada resultado con simulación real antes de sacar conclusiones.
