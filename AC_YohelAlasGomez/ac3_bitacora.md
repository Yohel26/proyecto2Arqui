# AC3 — Bitácora de aprendizaje

**Estudiante:** Yohel Alas Gómez · **Proyecto:** gem5 GEMM (EL4314)

Cada entrada registra **acción**, **necesidad**, **estrategia**, **tiempo**, **resultado**
y **evidencia**. Las brechas se refieren a la matriz de AC1.

**Estrategias usadas (AC1):** lectura de código existente (COD) · IA generativa (IA) ·
tutoriales o videos (VID).

---

## Entorno gem5 (brecha 1)

### Entrada 1 · 23/11/26 · Construir la imagen Docker con gem5
- **Acción:** Escribí el Dockerfile que compila gem5 v26.0.0.0 para ARM con los
  protocolos Ruby MESI_Two_Level y MOESI_CMP_directory, y armé la estructura del
  repositorio (`src/`, `configs/`, `scripts/`, `results/`, `report/`).
- **Necesidad:** Brecha 1 (competencias 1 y 2). El grupo necesitaba un entorno
  reproducible y yo nunca había compilado gem5.
- **Estrategia:** VID (tutoriales de Docker y de instalación de gem5) + COD (Dockerfiles y
  opciones de SCons de gem5).
- **Tiempo:** 6 horas (3 de construcción, 3 de compilación)
- **Resultado:** Builds `ARM_MESI` y `ARM_MOESI` funcionando. La compilación completa
  de gem5 tarda mucho, por lo que cada error en el Dockerfile costaba una recompilación.
- **Evidencia:** commit «Dockerfile con gem5 v26.0.0.0 (MESI_Two_Level y MOESI_CMP_directory)».

### Entrada 2 · 24/11/26 · Imagen liviana publicada en Docker Hub
- **Acción:** Generé una imagen «slim» solo con lo necesario para simular y la publiqué
  como `yohel0926/gem5-gemm:v26-slim`; documenté el entorno en el README y bajé
  `JOBS=2` para que corra en computadoras con menos núcleos.
- **Necesidad:** La imagen completa era muy pesada para que los compañeros la descargaran.
- **Estrategia:** VID + IA (opciones para reducir el tamaño de la imagen).
- **Tiempo:** 1 hora
- **Resultado:** Brecha 1 cumplida. Julio y Alejandro corrieron E1, E2, E4 y E5 con
  la misma imagen y la misma versión de gem5.
- **Evidencia:** commit «Entorno listo: imagen slim en Docker Hub, JOBS=2 y README de
  entorno»; digest de la imagen en el README.

---

## E3 vectorial (brecha 2)

### Entrada 3 · 25/11/26 · Entender cómo se fija la longitud vectorial en gem5
- **Acción:** Busqué cómo cambiar la VL de SVE en modo SE. No existe una opción de
  `se.py`; se fija con `--param system.cpu[:].isa[:].sve_vl_se=VL/128`.
- **Necesidad:** Sin poder variar la VL no se podía hacer E3.
- **Estrategia:** COD (parámetros del ISA de ARM en el código de gem5) + IA.
- **Tiempo:** 3 horas
- **Resultado:** Barrido de E3 automatizado en `scripts/run_e3.sh` con VL 128–1024 y
  N = 64 y 128.
- **Evidencia:** `sve_vl_param` en `scripts/lib.sh`.

### Entrada 4 · 25/11/26 · Bucle SVE verificado
- **Acción:** Partí del GEMM SVE de Julio y verifiqué en el desensamblado que el
  compilador genera `whilelo`, `ld1w`, `fmla` y `st1w`. El script falla si faltan.
- **Necesidad:** Brecha 2 (competencia 6): un speedup sin comprobar el ensamblador podía
  deberse a otra cosa.
- **Estrategia:** COD (código de Julio y ensamblador generado) + IA.
- **Tiempo:** 2 horas
- **Resultado:** Brecha 2 cumplida. Las 10 corridas pasan la verificación contra la
  referencia. Speedup con N = 128: 8.3× (VL 128), 15.2× (256), 19.6× (512),
  33.5× (1024).
- **Evidencia:** `results/e3/e3.csv`, `gemm_sve.dis`, `report/e3_vectorial.md`.

### Entrada 5 · 27/11/26 · Por qué SVE deja de escalar con N = 128
- **Acción:** Comparé estadísticas de N = 64 y N = 128. Los ciclos bloqueados por
  falta de MSHR pasan de ~36 k a ~155 k y la LSQ se llena con VL 1024.
- **Necesidad:** Brecha 3 (competencia 4): la tabla mostraba el «qué» pero no el «por qué».
- **Estrategia:** IA (significado de cada estadística) + COD (nombres de las
  estadísticas en `stats.txt`).
- **Tiempo:** 1 hora
- **Resultado:** Con N = 128 las matrices no caben en la L1D y el núcleo queda limitado
  por memoria: más VL reduce instrucciones, pero no reduce la espera por datos.
- **Evidencia:** sección de análisis en `report/e3_vectorial.md`;
  figura `report/figures/e3_instructions_ipc.png`.

---

## E6 integración (brecha 3)

### Entrada 6 · 27/11/26 · Reutilizar el código de los compañeros
- **Acción:** Leí los benchmarks de Julio y la jerarquía Ruby de E5 para no duplicar
  código. Extraje la parte común a `src/gemm_common.h` y `src/gemm_kernels.h` y
  escribí el GEMM paralelo + SVE (`src/gemm_omp_sve.c`).
- **Necesidad:** E6 combina OpenMP (E4) con SVE (E3) y la misma memoria de E5.
- **Estrategia:** COD + IA.
- **Tiempo:** 2 horas
- **Resultado:** Los núcleos de Julio no cambiaron: el desensamblado coincide
  (salvo un `nop` de relleno) y los mensajes que usa `run_e5.sh` siguen iguales.
- **Evidencia:** commits `cbb4a93` y `def0b9c`; pruebas en `tests/test_benchmarks.py`.

### Entrada 7 · 27/11/26 · Modelo de costo y plan de diseños
- **Acción:** Implementé `scripts/cost.py` (Costo = N × (W/2 + VL/128) ≤ 32) y un plan
  de 13 diseños en `configs/e6.csv`, cada uno con una justificación.
- **Necesidad:** Elegir diseños con criterio (Hill y Marty, Amdahl) y que el presupuesto
  se valide solo.
- **Estrategia:** IA + VID (repaso de la ley de Amdahl).
- **Tiempo:** 1 hora 30 mins
- **Resultado:** Plan validado por pruebas automáticas (`tests/test_cost.py`,
  `tests/test_e6_plan.py`).
- **Evidencia:** commit `d4b58d5`.

### Entrada 8 · 27/11/26 · Corridas de E6 y problemas encontrados
- **Acción:** Corrí los 13 diseños con N = 128 y 5 diseños con N = 256 usando Ruby.
- **Necesidad:** Obtener los datos para la propuesta.
- **Estrategia:** IA + COD.
- **Tiempo:** 1 hora
- **Problemas y soluciones:**
  - `simSeconds` solo tiene 6 decimales → el tiempo se calcula con `simTicks`.
  - Con Ruby las fallas de L2 de las estadísticas clásicas salen en 0 → se quitó esa columna.
  - Los resultados pesaban 50 MB → se ignoraron `fs/` y `citations.bib` (≈ 39 MB).
- **Resultado:** Brecha 3 cumplida. Propuesta: 4 núcleos · ancho 4 · VL 512 · MESI
  (costo 24, 134 µs), a 2.9 % del mejor tiempo con 25 % menos costo. Con N = 256 todos
  los diseños multinúcleo convergen a ≈ 2390 µs por el cuello de botella de la L2.
- **Evidencia:** `results/e6/e6.csv`, `report/e6_integracion.md`, `report/figures/e6_designs.png`.

---

## Cierre

### Entrada 9 · 28/11/26 · Plan de aprendizaje y reflexión
- **Acción:** Completé la matriz de competencias (AC1), la ficha de vigilancia (AC2),
  esta bitácora y la reflexión (AC4).
- **Necesidad:** Comparar mi nivel inicial con el final y evaluar mis estrategias.
- **Estrategia:** IA (estructura de los documentos); los niveles y los juicios son míos.
- **Tiempo:** 30 mins
- **Resultado:** Nivel promedio de 0.4 a 1.6 en las 12 competencias; las 3 brechas
  prioritarias se cumplieron.
- **Evidencia:** `AC_YohelAlasGomez/ac1_matriz_competencias.md`,
  `AC_YohelAlasGomez/ac4_reflexion.md`.

### Entrada 10 · 28/11/26–29/11/26 · Informe IEEE y video
- **Acción:** Redacté las secciones de E3 y E6 del informe IEEE del grupo, preparé las
  diapositivas de mi parte y el guion, y grabé mis bloques del video (E3, E6 y mi aporte
  al aprendizaje continuo).
- **Necesidad:** Entregables finales del grupo.
- **Estrategia:** IA (borrador en LaTeX de las secciones, las diapositivas y el guion) +
  COD (comparar cada número del texto contra `results/e3/e3.csv`,
  `results/e1/e1.csv` y `results/e6/e6_summary.md`).
- **Tiempo:** 2 horas
- **Resultado:** Secciones E3 y E6 con 3 figuras y 3 tablas. Problemas y soluciones:
  - Una diapositiva comparaba 16 909 200 con 16 909 201 instrucciones, que son dos
    conteos distintos; al revisar `e1.csv` se corrigió: la corrida escalar de E3 y la
    de O3 en E1 ejecutan exactamente 16 909 200 instrucciones.
  - El micrófono del audífono grababa un zumbido de fondo porque tenía la ganancia al
    máximo (Mic Boost 3/3); se bajó la ganancia y se agregó supresión de ruido en OBS.
- **Evidencia:** informe IEEE del grupo (editor LaTeX compartido) y video del grupo
  (enlace en el informe).

---

## Declaración de uso de IA generativa

Según el enunciado, la IA se permite si el resultado se verifica con una simulación propia
y se declara aquí.

- **Herramienta:** Claude Code (asistente de programación de Anthropic).
- **Para qué se usó:** escribir los scripts de E3 y E6, el modelo de costo, la
  refactorización de los benchmarks y sus pruebas, el primer borrador de los análisis
  de E3 y E6, el borrador en LaTeX de mis secciones del informe, las diapositivas y el
  guion del video, y la estructura de estos documentos de aprendizaje.
- **Cómo se verificó:**
  - Cada corrida de gem5 compara C contra una referencia en doble precisión; si no
    coincide, el programa termina con error y el script lo detecta.
  - 47 pruebas automáticas (`python3 -m unittest`) y corridas SMOKE=1 en gem5 pasan
    en ambas ramas.
  - La corrida escalar de E3 reproduce exactamente el número de instrucciones del O3
    de E1 (16 909 200), lo que confirma que la configuración es la misma.
  - El desensamblado de los núcleos después de la refactorización coincide con el
    original (salvo un `nop` de relleno).
  - Cada número del informe, las diapositivas y el guion se comparó contra los CSV de
    `results/`.
- **Qué decidí yo:** la división del trabajo, refactorizar el código común en lugar de
  duplicarlo y defender como recomendación
  el diseño de costo 24 (4 núcleos, ancho 4, VL 512) en lugar del más rápido, porque
  cuesta 25 % menos y solo es 2.9 % más lento.
