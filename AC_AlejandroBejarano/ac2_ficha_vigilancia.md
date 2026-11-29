# AC2 — Ficha de vigilancia tecnológica

**Estudiante:** Alejandro Bejarano Rodríguez · **Proyecto:** gem5 GEMM (EL4314)

Fuentes consultadas el 28/11/26.

---

## Tecnología 1: gem5 en modo FS y simulación de hardware moderno (NPUs / aceleradores de borde)

**Qué es.** gem5 ofrece dos modos de simulación: SE (*Syscall Emulation*), que es el
que usamos en el proyecto, y FS (*Full System*), que arranca un sistema operativo completo
(Linux) y permite simular dispositivos, interrupciones y DMA. Desde la versión 23.0, gem5
incorpora soporte para aceleradores de aprendizaje automático a través de modelos de
*Network Processing Units* (NPU) basados en ARM Ethos, así como la extensión SME que
agrega registros matriciales al hardware [1], [2].

**Por qué importa.** El proyecto se enmarca en inferencia en el borde (*edge inference*),
exactamente el dominio al que apuntan procesadores como el ARM Cortex-M85 con Helium o
los chips de Google Coral y Apple Neural Engine. Mientras que nuestros experimentos miden
el rendimiento de GEMM en núcleos de propósito general, en la práctica esos mismos
cómputos se ejecutan en unidades dedicadas (NPU) que el sistema operativo maneja como
dispositivos. Entender la diferencia entre el modo SE y el modo FS —y en qué momento
se necesita pasar de uno al otro— es el siguiente paso natural para quien quiera extender
el trabajo del proyecto a un sistema real de borde [3].

**Cómo contribuye a mi aprendizaje.** En E2 y E4 aprendí a configurar núcleos O3 y a
medir su rendimiento en modo SE. La vigilancia sobre FS y los modelos de NPU me deja
claro qué suposiciones estamos haciendo al simplificar (sin SO, sin DMA, sin competencia
por bus) y cuándo dejarían de ser válidas si el problema creciera hacia un sistema
completo. Además, la automatización de scripts que desarrollé en el proyecto es
directamente reutilizable en modo FS: el patrón `for config; do gem5 -d $out ...; done`
no cambia.

---

## Tecnología 2: OpenMP offloading y paralelismo heterogéneo (CPU + GPU en el mismo chip)

**Qué es.** OpenMP 5.0 (2018) y su revisión 5.2 (2021) extendieron el estándar para
incluir directivas de *target offloading*: con `#pragma omp target teams distribute`
se puede delegar un bucle a un acelerador (GPU, FPGA, NPU) sin cambiar el lenguaje.
El compilador LLVM/Clang soporta estas directivas para GPUs NVIDIA (vía PTX) y AMD
(vía ROCm), y la iniciativa OpenMP en RISC-V explora soporte para aceleradores de
código abierto [4], [5].

**Por qué importa.** La versión que usamos en el proyecto (`#pragma omp parallel for`)
es OpenMP 3.0 puro: reparte filas entre núcleos homogéneos. Con *target offloading* se
podría expresar el mismo GEMM de forma que el compilador lo mapee a un acelerador
vectorial o matricial, manteniendo la portabilidad del código C. Esto es relevante
para el mercado de procesadores de borde, donde los chips son heterogéneos
(ARM big.LITTLE, Cortex-M + DSP, etc.) y el software debe aprovechar cada tipo de
núcleo [6].

**Cómo contribuye a mi aprendizaje.** En E4 medí el speedup de OpenMP con núcleos
homogéneos y estimé la fracción serial con la ley de Amdahl. El *offloading* introduce
una fuente nueva de fracción serial (el coste de transferencia host ↔ dispositivo),
lo que convierte el modelo de Amdahl en el modelo de Gustafson-Barsis o en el análisis
de Roofline. Conocer estas extensiones me sitúa un paso adelante para cuando tenga que
paralizar en hardware heterogéneo en lugar de en un multiprocesador homogéneo.

---

## Recursos de aprendizaje

| Recurso | Tipo | Para qué lo uso |
|---|---|---|
| gem5 Bootcamp 2022 (vídeos y ejercicios en GitHub) [7] | Tutorial guiado | Repasa modo SE, modo FS y la jerarquía de caché clásica; los ejercicios usan los mismos modelos de CPU que configuré en E2 y E4. |
| OpenMP 5.2 Reference Guide (OpenMP Architecture Review Board) [8] | Referencia oficial | Muestra la sintaxis de *target offloading* al lado de las directivas de E4; útil para entender qué hay más allá de `parallel for`. |
| Hill y Marty (2008), «Amdahl's Law in the Multicore Era» [9] | Artículo | Formaliza el modelo que usé para E6: cuántos núcleos simples vs. complejos caben bajo un presupuesto de silicio. Es la base cuantitativa de la propuesta del grupo. |

---

## Referencias

[1] gem5 Project, «gem5 Release Notes», versión 23.0 (ARM ISA: FEAT_SME, NPU models).
https://gem5.googlesource.com/public/gem5/+/refs/heads/develop/RELEASE-NOTES.md

[2] Arm, «Arm Scalable Matrix Extension (SME) Introduction», Arm Community Blogs, 2022.
https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/arm-scalable-matrix-extension-introduction

[3] gem5 Project, «Full System Simulation», gem5 documentation.
https://www.gem5.org/documentation/general_docs/full_system/

[4] OpenMP Architecture Review Board, «OpenMP Application Programming Interface, Version 5.2», 2021.
https://www.openmp.org/specifications/

[5] LLVM Project, «OpenMP Support in Clang: GPU Offloading».
https://clang.llvm.org/docs/OpenMPSupport.html

[6] M. Huzaifa et al., «EPOCHS: A Platform for Evaluating and Developing Multi-modal AI for Robotics at the Edge», arXiv:2202.05890, 2022.
https://arxiv.org/abs/2202.05890

[7] gem5 Bootcamp 2022, materiales del tutorial (vídeos y cuadernos Jupyter).
https://gem5bootcamp.github.io/gem5-bootcamp-env/

[8] OpenMP Architecture Review Board, «OpenMP 5.2 API Reference Guide».
https://www.openmp.org/wp-content/uploads/OpenMP-5.2-Reference-Guide.pdf

[9] M. D. Hill y M. R. Marty, «Amdahl's Law in the Multicore Era», *IEEE Computer*, vol. 41, n.º 7, pp. 33–38, 2008.
https://doi.org/10.1109/MC.2008.209
