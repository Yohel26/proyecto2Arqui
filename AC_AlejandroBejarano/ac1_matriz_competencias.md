# AC1 — Autoevaluación de competencias y plan de aprendizaje

**Estudiante:** Alejandro Bejarano Rodríguez · **Proyecto:** gem5 GEMM (EL4314)

**Escala:** 0 = no lo conozco · 1 = lo conozco de nombre o en teoría · 2 = lo uso con
ayuda o consultando documentación · 3 = lo uso solo y puedo explicárselo a otra persona.

Las columnas «Inicial» reflejan el estado al inicio del proyecto; «Final» se llena con
el nivel real alcanzado al finalizar.

| # | Competencia | Inicial (0–3) | Justificación con ejemplo (inicial) | Final (0–3) | Evidencia (final) |
|---|---|---|---|---|---|
| 1 | Scripts de automatización en Bash (bucles, variables, paralelismo con `&` y `wait`) | 1 | Había escrito scripts sencillos de una línea en otros cursos, pero nunca había paralelizado corridas ni gestionado directorios de salida automáticamente. | 2 | `scripts/run_e2.sh` y `scripts/run_e4.sh`: barridos de 12 y 4 configuraciones con salida separada por carpeta y ejecución paralela. |
| 2 | Extracción y análisis de métricas de gem5 (`stats.txt`, ROI con m5ops) | 0 | Nunca había visto un archivo `stats.txt`; desconocía el concepto de región de interés (ROI). | 2 | `scripts/parse_stats.py` extrae el bloque de la ROI; `results/e2/e2.csv` y `results/e4/e4.csv` contienen las métricas correctas. |
| 3 | Configurar y ejecutar simulaciones en gem5 modo SE (`se.py`, modelos de CPU, `--param`) | 0 | Nunca había usado gem5 ni conocía los modelos de CPU disponibles. | 1 | `scripts/run_e2.sh` y `scripts/run_e4.sh` con `ArmO3CPU`, `--caches`, `--l2cache` y parámetros de ancho e IQ. |
| 4 | Microarquitectura superescalar fuera de orden (ancho de emisión, ROB, IQ, LSQ, predicción de saltos) | 1 | En clase se habían visto los conceptos de ILP y ejecución fuera de orden, pero sin haberlos configurado en ningún simulador. | 2 | Interpretación del CSV de E2: identificación del recurso que satura el IPC (ROB vs. IQ vs. dependencias de memoria). |
| 5 | Interpretación del IPC y del CPI en función de los recursos del núcleo | 1 | Conocía las definiciones de IPC y CPI de las clases teóricas, pero nunca las había relacionado con eventos internos del pipeline. | 2 | Análisis de E2: IPC prácticamente igual para anchos ≥ 2 porque el cuello de botella pasa a ser la caché L1D, no el ancho de emisión. |
| 6 | Paralelismo de memoria compartida con OpenMP (pragmas, número de hilos) | 0 | Nunca había escrito código con OpenMP; solo sabía que existía para paralelizar en CPU. | 1 | `src/gemm_omp.c` y `src/gemm_omp_sve.c` usan `#pragma omp parallel for`; E4 corre con 1, 2, 4 y 8 hilos. |
| 7 | Ley de Amdahl: fracción serial, speedup ideal vs. medido, eficiencia | 0 | No conocía la fórmula de Amdahl, nunca la había visto aplicada ni sabía que existía una relación formal entre la fracción serial y el speedup máximo alcanzable. | 1 | Fracción serial estimada con los speedups de E4 (n = 1, 2, 4, 8 núcleos O3); puedo aplicar la fórmula con ayuda pero no la derivaría de memoria. |
| 8 | Uso de Git en equipo: ramas, commits descriptivos, resolución de conflictos | 2 | Había trabajado con Git en proyectos de otros cursos, aunque sin un flujo definido de ramas. | 2 | Repositorio `proyecto2Arqui` con commits por experimento y ramas por integrante; `docker run ... -v "$PWD":/work` como punto de entrada común. |
| 9 | Docker: ejecutar contenedores, montar volúmenes, usar imágenes publicadas | 1 | Había ejecutado contenedores básicos en un curso anterior, pero nunca había montado volúmenes ni trabajado con una imagen publicada en Docker Hub. | 2 | Todas las corridas E1–E6 se ejecutan con `docker run --rm -it -v "$PWD":/work yohel0926/gem5-gemm:v26-slim bash`, que monta el repositorio en `/work`. |
| 10 | Compilación cruzada para AArch64 con enlace estático | 0 | No sabía qué era una compilación cruzada ni cómo diferenciaba del compilador nativo. | 1 | Los benchmarks se compilan con `aarch64-linux-gnu-gcc -O2 -static`; el script `run_e2.sh` usa el binario compilado. |
| 11 | Visualización de resultados con Python/Matplotlib (gráficos de barras, curvas de speedup) | 1 | Había hecho gráficos básicos con Matplotlib en cursos de datos, pero nunca para resultados de arquitectura. | 2 | Figuras `e2_ipc_superscalar.png`, `e2_bottlenecks.png` y `e4_speedup_efficiency.png` generadas por `scripts/plot_results.py`. |
| 12 | Trabajo colaborativo bajo presión de tiempo: organización, delegación, comunicación | 1 | Tenía experiencia de proyectos grupales, pero no con un cronograma tan comprimido ni con tantas dependencias entre partes. | 2 | El grupo entregó E1–E6 con datos, scripts y gráficos completos en la semana 4, apoyándose en el repositorio como único punto de verdad. |

## Tres brechas prioritarias

Las brechas se eligen por su impacto directo en mis responsabilidades (scripts, E2, E4).

| Brecha | Competencia (#) | Meta medible | Fecha límite | ¿Se cumplió? (semana 4) |
|---|---|---|---|---|
| 1 | 1 y 3 | Escribir un script Bash que lance las 12 configuraciones de E2 en paralelo, cada una en su propia carpeta, y que el grupo lo pueda reproducir con un solo comando. | 26/11/26 | Sí: `bash scripts/docker.sh bash scripts/run_e2.sh` genera `results/e2/e2.csv` con 12 filas (27/11/26). |
| 2 | 4 y 5 | Identificar con al menos una estadística de gem5 cuál recurso satura el IPC cuando el ancho de emisión pasa de 2 a 4 u 8 en el barrido de E2. | 26/11/26 | Sí: `rename_rob_full` y `lsq_full_events` en el CSV muestran que el ROB se llena con anchos grandes pero el IPC apenas sube porque el cuello es la L1D. |
| 3 | 6 y 7 | Correr GEMM con 1, 2, 4 y 8 núcleos O3 en modo SE, calcular speedup y eficiencia y estimar la fracción serial con la ley de Amdahl. | 26/11/26 | Sí: `results/e4/e4.csv` con speedup 1.000 / 1.991 / 3.962 / 7.823 y eficiencia de 97,78 % a 100 %; fracción serial estimada ≈ 0,36 %. |

## Estrategias que planeo usar

Marque al menos 3 tipos distintos (requisito de AC3):

- [x] Leer documentación oficial (gem5, Bash, OpenMP)
- [x] Experimentar por prueba y error con corridas pequeñas (`SMOKE=1`)
- [x] Leer código existente (benchmarks de Julio como referencia para los scripts)
- [x] Consultar a compañeros (Yohel para entorno Docker, Julio para benchmarks)
- [x] Usar IA generativa (declarando el uso y verificando con simulación propia)
- [ ] Tutoriales o videos
- [ ] Artículos (Hill y Marty, Goto y van de Geijn, etc.)
