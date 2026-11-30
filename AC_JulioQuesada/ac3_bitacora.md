# AC3 — Bitácora de aprendizaje

**Estudiante:** Julio Quesada Hernández · **Proyecto:** gem5 GEMM (EL4314)

Bitácora reconstruida a partir de las pruebas, la conversación de trabajo y los commits. El desarrollo experimental individual se concentró entre el 26 y el 27 de noviembre de 2026. Los cuatro bloques corresponden a las etapas del cronograma del proyecto y no a cuatro semanas calendario efectivamente trabajadas. No dispongo de un registro de duración por actividad; se indican horas de commits cuando existen, sin confundirlas con horas de trabajo.

**Estrategias:** COD = lectura e interpretación de código y estadísticas; EXP = experimentación; IA = asistencia de IA generativa; DOC = documentación técnica.

## Etapa 1 — Entorno y línea base (semana 1 prevista)

### Entrada 1 · 26/11/26 · Configuración del entorno
- **Acción:** Descargué y ejecuté la imagen Docker compartida por Yohel, monté el repositorio y verifiqué las herramientas de compilación y los dos binarios gem5 ARM.
- **Necesidad:** Brecha 1; disponer del mismo entorno que el grupo y comprender la diferencia entre anfitrión y arquitectura simulada.
- **Estrategia:** IA + EXP + COD.
- **Tiempo:** No registrado; actividad anterior al commit de GEMM escalar de las 22:42.
- **Resultado:** Entorno funcional con gem5 26 y GCC AArch64; aprendí a trabajar desde Ubuntu y dentro del contenedor.
- **Evidencia:** Imagen `yohel0926/gem5-gemm:v26-slim`, README y primeras ejecuciones.

### Entrada 2 · 26/11/26 · GEMM escalar y ROI
- **Acción:** Incorporé el benchmark escalar asistido por IA, compilé en nativo y para ARM, comprobé los resultados y distinguí los dos bloques de estadísticas.
- **Necesidad:** Brechas 1 y 2; disponer de una línea base sin vectorización del núcleo de cálculo.
- **Estrategia:** COD + EXP + IA.
- **Tiempo:** No registrado; commit 22:42.
- **Resultado:** Validación de la multiplicación contra la referencia y comprensión de `m5_reset_stats` y `m5_dump_stats`.
- **Evidencia:** `src/gemm_scalar.c`, commit `c11e035`.

### Entrada 3 · 26/11/26 · Experimento E1
- **Acción:** Ejecuté seis simulaciones con TimingSimple, Minor y O3, para N=64 y N=128; generé el CSV y las gráficas con los scripts del grupo.
- **Necesidad:** Brecha 1; pasar de la teoría de microarquitecturas a la comparación cuantitativa.
- **Estrategia:** EXP + COD + IA.
- **Tiempo:** No registrado; commit 23:33.
- **Resultado:** O3 presentó el menor tiempo; para N=128, 9,506 ms frente a 24,869 ms de TimingSimple.
- **Evidencia:** `results/e1/e1.csv`, `report/figures/e1_ipc.png`, commit `99cc170`.

## Etapa 2 — Paralelismo (semana 2 prevista)

### Entrada 4 · 26/11/26 · GEMM SVE
- **Acción:** Incorporé y probé el código asistido de GEMM con intrínsecos SVE; revisé el desensamblado y ejecuté pruebas con distintas longitudes de vector.
- **Necesidad:** Brecha 2; asegurar que la versión vectorial realmente ejecutara instrucciones SVE.
- **Estrategia:** COD + EXP + IA.
- **Tiempo:** No registrado; commit 23:48.
- **Resultado:** Identifiqué instrucciones `whilelo`, `ld1w`, `fmla` y `st1w`; comprendí el procesamiento por vectores y la función de los predicados. Yohel realizó el barrido definitivo E3.
- **Evidencia:** `src/gemm_sve.c`, commit `dc659e8`.

### Entrada 5 · 27/11/26 · GEMM paralelo y Git
- **Acción:** Probé GEMM con OpenMP, distribución estática de filas y distintos números de hilos; subí los benchmarks y E1 a mi rama e integré el PR #1.
- **Necesidad:** Brecha 2 y coordinación con el equipo, para que E4 y E5 utilizaran programas comparables.
- **Estrategia:** COD + EXP + IA.
- **Tiempo:** No registrado; commit 00:08, integración 00:16.
- **Resultado:** Programa funcional con verificación de resultados; aprendí a integrar cambios y sincronizar ramas.
- **Evidencia:** `src/gemm_omp.c`, commits `3c78a57` y `752266c`.

## Etapa 3 — Coherencia e integración (semana 3 prevista)

### Entrada 6 · 27/11/26 · Falso compartido y diagnóstico de gem5
- **Acción:** Incorporé el benchmark de contadores con y sin padding. Las seis pruebas nativas con 2, 4 y 8 hilos pasaron. La primera corrida Ruby con cuatro hilos imprimió `OK`, pero gem5 abortó en `TimingSimpleCPU::suspendContext` durante `exitGroupFunc`.
- **Necesidad:** Brecha 3; diferenciar un fallo del cálculo de un fallo al finalizar el simulador.
- **Estrategia:** EXP + COD + IA.
- **Tiempo:** No registrado; primera simulación alrededor de las 00:31, según el registro UTC de gem5 convertido a hora local.
- **Resultado:** Agregué la finalización explícita `m5_exit(0)` fuera de la ROI, con `m5_fail` si fallaba la verificación. Repetí las pruebas y comprobé que ambos protocolos terminaban correctamente.
- **Evidencia:** `src/false_sharing.c`, dos bloques de estadísticas en las cuatro validaciones y salida `m5_exit instruction encountered`.

### Entrada 7 · 27/11/26 · Automatización y pruebas SMOKE
- **Acción:** Incorporé los scripts de E5 preparados con asistencia de IA. Probé la extracción de la ROI y ejecuté seis corridas reducidas, incluyendo GEMM paralelo con ambos protocolos. La finalización explícita en GEMM quedó condicionada por una macro para no cambiar E4.
- **Necesidad:** Brecha 3; automatizar el barrido sin ocultar errores ni alterar el trabajo de los compañeros.
- **Estrategia:** COD + EXP + IA.
- **Tiempo:** No registrado; las últimas corridas SMOKE fueron alrededor de las 00:41, según los registros del simulador.
- **Resultado:** Seis pruebas completadas, con validación funcional y generación de CSV.
- **Evidencia:** `scripts/run_e5.sh`, `scripts/parse_e5.py`, `scripts/plot_e5.py`, `src/gemm_omp.c`.

### Entrada 8 · 27/11/26 · E5 definitivo e integración
- **Acción:** Ejecuté las 24 simulaciones definitivas y generé los CSV y las gráficas. Comparé tiempos, eventos `Inv` y `Fwd_GETX`, mensajes y latencias. Subí los cambios e integré el PR #2.
- **Necesidad:** Brecha 3; cuantificar el efecto del falso compartido y comparar ambos protocolos con GEMM.
- **Estrategia:** EXP + COD + IA.
- **Tiempo:** No registrado; commit e integración aproximadamente a la 01:03.
- **Resultado:** El padding redujo alrededor del 91 % del tiempo en MESI con ocho núcleos. MOESI fue más rápido con falso compartido; MESI obtuvo mejores tiempos en GEMM N=128 bajo la configuración E5.
- **Evidencia:** `results/e5/e5.csv`, `results/e5/e5_states.csv`, gráficas E5, commits `bc19a78` y `5f336a8`.

## Etapa 4 — Análisis y cierre (semana 4 prevista)

### Entrada 9 · 27–29/11/26 · Comprobación, informe y vigilancia
- **Acción:** Contrasté los fallos y accesos de caché de E1 con las estadísticas originales. Revisé MSHR en O3, preparé un aporte de informe IEEE asistido por IA y revisé el avance grupal. Para AC2 se recopilaron fuentes técnicas de SVE2 y CHI.
- **Necesidad:** Cerrar las brechas de interpretación y comunicar los resultados sin atribuir causas no comprobadas.
- **Estrategia:** COD + IA + DOC, con contraste de datos de EXP previos.
- **Tiempo:** No registrado.
- **Resultado:** En O3, 261 007 de 393 374 fallos L1D encontraron un MSHR pendiente. El análisis de E5 distinguió eventos del protocolo y mensajes contabilizados por la red. Identifiqué líneas de estudio futuro en AC2.
- **Evidencia:** `results/e1/ArmO3CPU_N128/stats.txt`, CSV de E5, borrador IEEE y referencias de AC2.

## Declaración de uso de inteligencia artificial

Utilicé ChatGPT durante el proyecto para orientar el uso de Linux, Docker y Git; generar y revisar código de los benchmarks y los scripts de E5; interpretar errores y estadísticas; preparar tablas, discusiones, documentación y el guion. La asistencia incluyó generación sustancial de código y texto, no solamente corrección de estilo.

Ejecuté las compilaciones y simulaciones en mi equipo, revisé los mensajes de verificación y contrasté métricas con los archivos originales de gem5. La IA no sustituyó la obtención de los resultados experimentales. La corrección de `m5_exit` se comprobó mediante nuevas simulaciones. Los resultados de los experimentos liderados por mis compañeros se distinguen de mis aportes. La ficha AC2 y esta bitácora se prepararon retrospectivamente; no se atribuyen actividades ni tiempos que no estén respaldados por el registro.
