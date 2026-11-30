# AC1 — Autoevaluación de competencias y plan de aprendizaje

**Estudiante:** Julio Quesada Hernández · **Proyecto:** gem5 GEMM (EL4314)

**Escala:** 0 = no lo conozco; 1 = conocimiento básico o teórico; 2 = aplicación con apoyo o documentación; 3 = aplicación autónoma y capacidad de explicarlo a otra persona.

Diagnóstico retrospectivo y niveles propuestos para autoevaluación personal (29/11/2026). Las fechas de cumplimiento se contrastan con los commits; no corresponden a un plan registrado antes de iniciar.

| # | Competencia | Inicial | Justificación inicial | Final | Evidencia final |
|---|---|---:|---|---:|---|
| 1 | Linux y terminal | 1 | Conocía comandos básicos, no el flujo de simulación. | 2 | Navegación, compilación y extracción de estadísticas con comandos. |
| 2 | Docker | 0 | No dominaba imágenes, contenedores y volúmenes. | 2 | Ejecución de la imagen compartida y montaje del repositorio en `/work`. |
| 3 | Git y GitHub | 1 | Conocía el control de versiones, no el flujo completo de PR. | 2 | Rama `julio-benchmarks`, PR #1 y #2, sincronización con `main`. |
| 4 | gem5 en modo SE | 0 | No sabía configurar modelos ni ejecutar simulaciones. | 2 | Seis corridas E1 y 24 corridas E5 con gem5 26. |
| 5 | Programación en C | 2 | Podía comprender programas, arreglos y ciclos con apoyo. | 2 | Cuatro benchmarks originales y comprobación de resultados. |
| 6 | Compilación cruzada ARM | 0 | No dominaba la generación de binarios AArch64. | 2 | GCC cruzado, enlace con `libm5.a` y revisión del ejecutable. |
| 7 | Microarquitectura e ILP | 2 | Había estudiado dependencias y ejecución fuera de orden. | 2 | Interpretación de IPC, CPI y ciclos en E1. |
| 8 | Jerarquía de caché | 2 | Conocía aciertos, fallos y niveles de caché en teoría. | 2 | Análisis de L1D, L2 y MSHR en E1. |
| 9 | SVE e intrínsecos | 0 | No había implementado un bucle con SVE. | 1 | GEMM SVE y revisión de `whilelo`, `ld1w`, `fmla`, `st1w`. |
| 10 | OpenMP | 0 | No dominaba la distribución de filas entre hilos. | 2 | GEMM paralelo y falso compartido; pruebas de 2, 4 y 8 hilos en E5. |
| 11 | Coherencia MESI/MOESI | 1 | Conocimiento teórico, sin experiencia en Ruby. | 2 | Comparación con y sin padding y análisis de eventos de coherencia. |
| 12 | Automatización y métricas | 1 | Conocía métricas, no su extracción desde gem5. | 2 | ROI, `run_e5.sh`, `parse_e5.py`, `plot_e5.py` y CSV. |

## Tres brechas prioritarias

| Brecha | Competencias | Meta medible | Fecha objetivo retrospectiva | Cumplimiento y evidencia |
|---|---|---|---|---|
| 1. Entorno y simulación | 1, 2, 4, 6 | Ejecutar un binario ARM en gem5 y obtener las seis corridas de E1. | 26/11/26 | Cumplida: `results/e1/e1.csv`, commit `99cc170`. |
| 2. Implementación del paralelismo | 5, 9, 10 | Validar GEMM escalar, SVE y OpenMP con un cálculo de referencia; identificar instrucciones SVE. | 27/11/26 | Cumplida: commits `c11e035`, `dc659e8`, `3c78a57` y pruebas de ejecución. |
| 3. Análisis de coherencia | 8, 11, 12 | Ejecutar 24 configuraciones E5 y comparar tiempos, eventos, mensajes y latencias. | 27/11/26 | Cumplida: commit `bc19a78`, `results/e5/e5.csv` y gráficas. |

## Estrategias de aprendizaje

- Lectura e interpretación del código, de los scripts y de las estadísticas originales (COD).
- Experimentación con pruebas pequeñas, comparación con referencias y repetición después de cambios (EXP).
- IA generativa para explicaciones, asistencia en programación, diagnóstico y análisis; verificación en mi equipo (IA).
- Revisión de documentación técnica como estrategia de profundización; fuentes de AC2 consultadas en la preparación de la ficha.

Los niveles finales reflejan aplicación con apoyo, no dominio autónomo. El plan debe entenderse como una reconstrucción de necesidades y metas, no como evidencia de una planificación previa que no quedó registrada.
