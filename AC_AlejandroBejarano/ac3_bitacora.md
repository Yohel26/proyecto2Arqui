# AC3 — Bitácora de aprendizaje

**Estudiante:** Alejandro Bejarano Rodríguez · **Proyecto:** gem5 GEMM (EL4314)

Cada entrada registra **acción**, **necesidad**, **estrategia**, **tiempo**, **resultado**
y **evidencia**. Las brechas se refieren a la matriz de AC1.

**Estrategias usadas:** lectura de código existente (COD) · IA generativa (IA) ·
consulta a compañeros (COMP) · documentación oficial (DOC) · prueba y error (EXP).

---

## Semana 1 — Entorno y primeras corridas (brecha 1)

### Entrada 1 · 23/11/26 · Primer contacto con gem5 y el entorno Docker

- **Acción:** Descargué la imagen `yohel0926/gem5-gemm:v26-slim` y seguí los pasos del
  README para correr el programa `hola` en modo SE. Luego intenté lanzar `gemm_scalar`
  con `se.py` y fui ajustando los parámetros hasta que gem5 generó un `stats.txt`.
- **Necesidad:** Brecha 1 (competencias 1 y 3). Nunca había usado gem5 y necesitaba
  entender cómo funciona el flujo antes de automatizarlo.
- **Estrategia:** COMP (Yohel publicó la imagen Docker y las instrucciones del README) + EXP (prueba y error
  con las opciones de `se.py`).
- **Tiempo:** 2 horas
- **Resultado:** Pude ejecutar una corrida manual con `ArmTimingSimpleCPU` y ver el
  `stats.txt`. Todavía no entendía qué métricas buscar ni cómo delimitar la ROI.
- **Evidencia:** Primera corrida en `results/e1/` (corrida compartida del grupo).

### Entrada 2 · 23/11/26 · Entender la estructura de `stats.txt` y la ROI

- **Acción:** Leí la documentación de gem5 sobre estadísticas y diseñé
  `scripts/parse_stats.py` para extraer el bloque de la ROI del `stats.txt`.
- **Necesidad:** Brecha 2 (competencia 2). Sin saber qué significa cada métrica, los
  scripts de E2 y E4 serían copias a ciegas.
- **Estrategia:** DOC (gem5.org/documentation/stats) + IA
  (pregunté qué diferencia hay entre `simTicks` y `simSeconds`) + EXP (prueba y error
  con distintas expresiones regulares para delimitar los bloques del stats.txt).
- **Tiempo:** 1.5 horas
- **Resultado:** Identifiqué las métricas que necesitaba para E2 (`ipc_avg`, `iq_full_events`,
  `rename_rob_full`, `lsq_full_events`, `bp_mispred_rate`) y para E4 (`simSeconds`,
  `ipc_total`, `l2_miss_rate`). La diferencia clave: `simTicks` tiene más precisión que
  `simSeconds` (6 decimales), lo que importa en corridas cortas.
- **Evidencia:** Columnas en `results/e2/e2.csv` y `results/e4/e4.csv`.

---

## Semana 2 — E2: arquitectura superescalar (brecha 1 y 2)

### Entrada 3 · 24/11/26 · Escribir el script de E2 y entender los parámetros de O3CPU

- **Acción:** Escribí `scripts/run_e2.sh` para barrer ancho de emisión (1, 2, 4, 8) y
  tamaño del ROB (32, 64, 192), lanzando las 12 corridas en paralelo con `&` y `wait`.
  El primer intento fallaba porque no sabía que todos los anchos deben ajustarse juntos
  (`fetchWidth`, `decodeWidth`, `renameWidth`, `issueWidth`, `commitWidth`).
- **Necesidad:** Brecha 1 (competencia 1): automatizar el barrido. Brecha 2 (competencia 4):
  entender qué parámetros controlan el ancho superescalar.
- **Estrategia:** DOC (parámetros de O3CPU en la documentación de gem5) + COD (benchmarks
  de Julio en `src/` como referencia) + IA (cómo pasar múltiples `--param` en gem5) + EXP.
- **Tiempo:** 3 horas
- **Resultado:** Script funcional. Las 12 corridas se lanzan con un solo comando y cada
  una queda en su propia subcarpeta. Validé que `issueWidth` solo no basta: si no se
  ajustan todos los anchos, gem5 advierte y los resultados son incoherentes.
- **Evidencia:** `scripts/run_e2.sh`, commit «E2: barrido de ancho y ROB».

### Entrada 4 · 25/11/26 · Analizar los resultados de E2

- **Acción:** Generé el CSV con `parse_stats.py` y grafiqué IPC vs. ancho para los tres
  tamaños de ROB. Me sorprendió que el IPC apenas sube al pasar de ancho 2 a 4 u 8.
- **Necesidad:** Brecha 2 (competencias 4 y 5): identificar el recurso que satura el IPC.
- **Estrategia:** IA (me explicó qué significa que `rename_rob_full` sea alto) + COMP
  (pregunté a Yohel si el comportamiento era esperado dado lo que vio en E3).
- **Tiempo:** 1.5 horas
- **Resultado:** Con ancho ≥ 2, el IPC se estabiliza en ≈ 0.89. Los contadores muestran
  que `rename_rob_full` crece con el ancho (el ROB de 32 se llena con w = 4 y w = 8),
  pero incluso con ROB 192 el IPC no sube: el cuello de botella pasa a ser la caché L1D
  (miss rate de dcache ≈ 6 %) que detiene al procesador esperando datos.
- **Evidencia:** `results/e2/e2.csv`, figura `report/figures/e2_ipc_superscalar.png`,
  figura `report/figures/e2_bottlenecks.png`.

---

## Semana 3 — E4: multiprocesador y análisis de Amdahl (brecha 3)

### Entrada 5 · 25/11/26 · Paralelizar GEMM con OpenMP y adaptar el script de E4

- **Acción:** Revisé `src/gemm_omp.c` (escrito por Julio) y entendí cómo la macro
  `GEMM_DEFINE_PARALLEL_ROWS` reparte filas de C entre hilos. Luego escribí
  `scripts/run_e4.sh` para correr con 1, 2, 4 y 8 núcleos O3 de ancho 2.
- **Necesidad:** Brecha 3 (competencias 6 y 7). Nunca había visto código OpenMP en acción
  y necesitaba entender qué hacía el benchmark antes de lanzar las corridas.
- **Estrategia:** COD (gemm_omp.c y gemm_common.h) + COMP (Julio me explicó por qué
  el reparto es estático) + IA (cómo corresponde `-n` en `se.py` con los hilos de OpenMP).
- **Tiempo:** 2 horas
- **Resultado:** Script funcional para 4 corridas. Aprendí que en modo SE, el número de
  núcleos (`-n`) debe coincidir con el número de hilos del benchmark; de lo contrario,
  gem5 simula núcleos que nunca reciben trabajo y el tiempo de simulación aumenta sin
  sentido.
- **Evidencia:** `scripts/run_e4.sh`, `results/e4/e4.csv`.

### Entrada 6 · 26/11/26 · Calcular speedup, eficiencia y fracción serial (Amdahl)

- **Acción:** A partir de los `simSeconds` de E4 calculé el speedup (S = T₁ / Tₙ),
  la eficiencia (E = S / n) y usé la fórmula de Amdahl para estimar la fracción serial.
- **Necesidad:** Brecha 3 (competencia 7): el CSV solo tiene tiempos; la interpretación
  requería la ley de Amdahl.
- **Estrategia:** IA (me recordó la fórmula S = 1 / (f + (1−f)/n) y cómo despejar f) +
  DOC (Hennessy y Patterson cap. 5 para verificar que el razonamiento era correcto).
- **Tiempo:** 1 hora
- **Resultado:** Speedup empírico: 1.000 / 1.991 / 3.962 / 7.823 con 1, 2, 4 y 8 núcleos.
  La eficiencia se mantiene entre 97,78 % y 100 %, lo que indica una fracción
  serial muy pequeña (≈ 0,36 %). El reparto estático de filas funciona bien para N = 128
  porque cada hilo tiene exactamente N/n filas sin overhead de sincronización.
- **Evidencia:** `results/e4/e4.csv`, figura `report/figures/e4_speedup_efficiency.png`.

### Entrada 7 · 26/11/26 · Integrar resultados y aprender de los experimentos de los compañeros

- **Acción:** Revisé los resultados de E3 (Yohel) y E5 (Julio) para entender cómo se
  relacionan con E2 y E4 en la propuesta de E6.
- **Necesidad:** E6 requiere integrar todos los experimentos; sin entender los de los
  compañeros no podría contribuir al análisis final.
- **Estrategia:** COD (report/e3_vectorial.md y results/e5/e5.csv) + COMP (reunión del
  grupo para revisar los resultados antes de E6).
- **Tiempo:** 1.5 horas
- **Resultado:** Entendí por qué los diseños de E6 con VL alta y pocos núcleos no siempre
  superan a los de VL media con más núcleos: el límite de memoria de E3 y el tráfico de
  coherencia de E5 interactúan. Esto me permitió seguir el razonamiento del análisis de E6.
- **Evidencia:** Contribución al análisis de `report/e6_integracion.md`.

---

## Semana 4 — Cierre y reflexión

### Entrada 8 · 27/11/26 · Documentación, scripts de gráficos y README

- **Acción:** Revisé que `plot_results.py` generara correctamente las figuras de E2 y E4,
  verifiqué que el README describiera los comandos de reproducción y completé los
  documentos de aprendizaje continuo.
- **Necesidad:** Reproducibilidad (criterio de la rúbrica) y entregables individuales AC.
- **Estrategia:** EXP (corridas de prueba) + IA (estructura de los documentos AC; los
  niveles y juicios son míos).
- **Tiempo:** 2 horas
- **Resultado:** Un solo comando reproduce el CSV y la figura de cada experimento;
  los documentos AC reflejan con exactitud lo que aprendí y cómo.
- **Evidencia:** Commits de semana 4; carpeta `AC_AlejandroBejarano/`.

---

## Declaración de uso de IA generativa

Según el enunciado, la IA se permite si el resultado se verifica con una simulación propia
y se declara aquí.

- **Herramienta:** Gemini / Antigravity (asistente de Google DeepMind), usado como consultor en línea.
- **Para qué se usó:** entender la sintaxis de `--param` en gem5, el significado de
  contadores como `rename_rob_full` e `iq_full_events`, la fórmula de Amdahl para despejar
  la fracción serial, y la estructura de los documentos de aprendizaje continuo AC1–AC4.
- **Cómo se verificó:**
  - Cada corrida de gem5 compara C contra la referencia en doble precisión; si el
    resultado no coincide, el script termina con error.
  - Los CSV de E2 y E4 se obtuvieron de simulaciones reales con gem5 v26.0.0.0,
    no de valores generados por la IA.
  - Los niveles de competencia, los juicios y las descripciones de la experiencia en
    AC1 y AC4 son míos; la IA solo sugirió la estructura de los documentos.
