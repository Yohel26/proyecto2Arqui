# AC1 — Autoevaluación de competencias y plan de aprendizaje

**Estudiante:** Yohel Alas Gómez · **Proyecto:** gem5 GEMM (EL4314)

**Escala:** 0 = no lo conozco · 1 = lo conozco de nombre o en teoría · 2 = lo uso con
ayuda o consultando documentación · 3 = lo uso solo y puedo explicárselo a otra persona.

Llene las columnas «Inicial» (cómo estaba al empezar el proyecto) y «Justificación»
con un ejemplo concreto. La columna «Final» se llena al cierre del proyecto para AC4.

| # | Competencia | Inicial (0–3) | Justificación con ejemplo (inicial) | Final (0–3) | Evidencia (final) |
|---|---|---|---|---|---|
| 1 | Docker: construir imágenes, montar volúmenes, publicar en Docker Hub | 1 | En el curso "Diseño de sistemas digitales" se había realizado un proyecto donde se utilizaba la herramienta. | 2 | Imagen `yohel0926/gem5-gemm:v26-slim` publicada; `scripts/docker.sh` |
| 2 | Compilar gem5 desde el código fuente (SCons, protocolos Ruby MESI/MOESI) | 0 | Nunca la he usado | 1 | Builds `ARM_MESI` y `ARM_MOESI` de gem5 v26.0.0.0 en el Dockerfile |
| 3 | Configurar simulaciones gem5 en modo SE (`se.py`, modelos de CPU, `--param`) | 0 | Nunca lo había hecho | 1 | `scripts/run_e3.sh`, `scripts/run_e6.sh`, `o3_width_params` en `scripts/lib.sh` |
| 4 | Interpretar estadísticas de gem5 (`stats.txt`, ROI con m5ops, `simTicks` vs. `simSeconds`) | 0 | Nunca lo había hecho | 2 | `scripts/e3_report.py`, `scripts/e6_report.py` |
| 5 | Extensión vectorial Arm SVE (predicados, longitud vectorial agnóstica) | 0 | Nunca lo había usado | 1 | Análisis de VL 128–1024 en `report/e3_vectorial.md` |
| 6 | Programar con intrínsecos ACLE de SVE (`svwhilelt`, `svld1`, `svmla`, `svst1`) | 0 | Nunca lo había hecho | 2 | `axpy_row_f32` en `src/gemm_kernels.h` |
| 7 | Leer ensamblador AArch64 y verificar vectorización (`objdump`, `-fopt-info`) | 0 | Nunca lo había hecho | 1 | `gemm_sve.dis`, `opt_info_vec.txt` generados por `run_e3.sh` |
| 8 | Microarquitectura superescalar fuera de orden (ancho, ROB, IQ, LSQ, MSHR) | 1 | Las discusiones sobre procesadores superescalares fuera de orden vistas en clase | 2 | Diagnóstico de cuello de botella de memoria en E3 (ciclos bloqueados por MSHR) |
| 9 | Paralelismo con OpenMP en memoria compartida | 0 | Nunca lo había hecho | 1 | `src/gemm_omp_sve.c`, macro `GEMM_DEFINE_PARALLEL_ROWS` |
| 10 | Coherencia de caché (MESI vs. MOESI, jerarquía Ruby) | 0 | No conocía nada de Ruby | 2 | Comparación de protocolos en `report/e6_integracion.md` |
| 11 | Exploración de diseño bajo restricción de costo (Hill y Marty, Amdahl) | 1 | Solo conocía un poco sobre Amdahl | 2 | `scripts/cost.py`, `configs/e6.csv`, propuesta de E6 |
| 12 | Automatización y pruebas (bash, Python, `unittest`, TDD) | 2 | En otros cursos he programado usando métodos SOLID, DRY, TDD | 2 | 47 pruebas en `tests/`, corridas SMOKE=1 |

## Tres brechas prioritarias

Elija las 3 competencias con menor nivel inicial que más afectan su parte (Entorno, E3, E6).
Cada meta debe ser medible y tener fecha.

| Brecha | Competencia (#) | Meta medible | Fecha límite | ¿Se cumplió? (al cierre) |
|---|---|---|---|---|
| 1 | 1 y 2 | Tener una imagen Docker con gem5 ARM (MESI y MOESI) que ejecute un programa en modo SE de manera correcta y que todo el grupo pueda descargar desde Docker Hub | 29/11/26 | Sí: imagen `yohel0926/gem5-gemm:v26-slim` publicada el 24/11/26 y usada por el grupo en E1–E6 |
| 2 | 6 | **(a) Implementación:** partiendo del GEMM SVE original de Julio, escribir el bucle interno con intrínsecos ACLE (`svwhilelt`, `svld1`, `svmla`, `svst1`) como una función reutilizable. **(b) Validación:** que ese bucle pase la verificación contra la referencia en gem5 con VL de 128, 256, 512 y 1024 bits y que el desensamblado contenga instrucciones SVE | 29/11/26 | Sí. (a) Función `axpy_row_f32` en `src/gemm_kernels.h`, usada por E3 y E6 (commit `cbb4a93`, 27/11/26). (b) Las 8 corridas SVE de E3 pasan la verificación y el desensamblado contiene `whilelo`, `ld1w`, `fmla` y `st1w` (27/11/26) |
| 3 | 4 | Explicar con al menos 2 estadísticas de gem5 por qué el speedup de SVE deja de escalar con N = 128, y usarlo para justificar la propuesta de E6 | 29/11/26 | Sí: ciclos bloqueados por falta de MSHR y LSQ llena, en `report/e3_vectorial.md`; propuesta en `report/e6_integracion.md` (27/11/26) |

## Estrategias que planeo usar

Marque al menos 3 tipos distintos (requisito de AC3):

- [ ] Leer documentación oficial (gem5, Arm ACLE, GCC)
- [ ] Experimentar por prueba y error con corridas pequeñas (SMOKE)
- [x] Leer código existente (configuraciones de gem5, código de los compañeros)
- [ ] Consultar a compañeros o al profesor
- [x] Usar IA generativa (declarando el uso y verificando con simulación propia)
- [x] Tutoriales o videos
- [ ] Artículos (Hill y Marty, Goto y van de Geijn, etc.)
