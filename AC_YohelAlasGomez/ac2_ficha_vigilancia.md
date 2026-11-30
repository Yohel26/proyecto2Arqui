# AC2 — Ficha de vigilancia tecnológica

**Estudiante:** Yohel Alas Gómez · **Proyecto:** gem5 GEMM (EL4314)

Fuentes consultadas el 28/11/26; enlaces y afirmaciones verificados uno por uno el 29/11/26.

---

## Tecnología 1: Arm SME y SME2 (Scalable Matrix Extension)

**Qué es.** Extensión de Armv9-A que se construye sobre SVE/SVE2. Agrega un almacenamiento
bidimensional llamado **ZA**, que guarda bloques (*tiles*) de matrices, e instrucciones
que acumulan el **producto externo** de dos vectores en uno de esos bloques [1]; por
ejemplo, `FMOPA` calcula un producto externo en FP32 y lo suma al bloque [2]. Igual que
SVE, es agnóstica a la longitud vectorial: el mismo código corre en hardware con
distintas longitudes [3]. SME2 agrega instrucciones multivector que operan sobre grupos de
dos o cuatro registros Z a la vez [4].

**Por qué importa.** Una multiplicación de matrices se puede escribir como una suma de
productos externos acumulados en un bloque de C [2].
Eso es exactamente GEMM, el núcleo que se estudia en el proyecto y que domina el cómputo
de las redes neuronales. Con SVE (E3), cada instrucción `fmla` actualiza **un vector** de
una fila de C; con SME, una instrucción actualiza **un bloque completo** de C, con lo que
se reutiliza cada dato cargado muchas más veces. Esto ataca justo el problema que
encontré en E3: con N = 128 el núcleo queda limitado por memoria y aumentar la VL deja de
dar speedup proporcional.

**Cómo contribuye a mi aprendizaje.** Me da el siguiente paso natural después de E3:
entender por qué la reutilización de datos (lo que en el informe llamamos *tiling*,
siguiendo a Goto y van de Geijn) importa más que el ancho del vector. Además, gem5
incluye soporte arquitectónico para SME (FEAT_SME) desde la versión 23.0 [5], así que con
el mismo entorno Docker del proyecto podría probar un GEMM con SME como trabajo futuro.

---

## Tecnología 2: RISC-V Vector Extension (RVV 1.0)

**Qué es.** La extensión vectorial estándar de la arquitectura abierta RISC-V, ratificada
en su versión 1.0 en 2021 [6], [7]. Al igual que SVE, es de longitud vectorial variable:
el programa pide cuántos elementos procesar y el hardware responde cuántos puede manejar
en cada iteración. Las versiones de borrador anteriores (por ejemplo, la 0.7.1) no son
compatibles con la 1.0 [8].

**Por qué importa.** Es la alternativa abierta a SVE: cualquier empresa o universidad
puede implementar un procesador vectorial RVV sin pagar licencias, y ya existen diseños
de código abierto como Ara [7] y estudios de su rendimiento en HPC [9]. Para la industria
de semiconductores, y en particular para centros de diseño en países como Costa Rica,
una ISA abierta reduce la barrera de entrada.

**Cómo contribuye a mi aprendizaje.** Comparar RVV con SVE me obliga a separar el
concepto (vectores de longitud agnóstica con predicados o longitud dinámica) de la
implementación de Arm. Si entiendo los dos modelos, lo aprendido en E3 no queda atado
a un solo fabricante. También muestra un riesgo real: el hardware construido con un
borrador (0.7.1) quedó incompatible con el software actual [8], lo que refuerza la
importancia de fijar versiones, como hicimos con gem5 v26.0.0.0 en el Docker.

---

## Recursos de aprendizaje

| Recurso | Tipo | Para qué lo uso |
|---|---|---|
| Arm Learning Paths, «Multiplying matrices with SME2» [10] | Tutorial guiado | Pasa de una multiplicación en C simple al producto externo, luego a ensamblador SME2 y a intrínsecos en C; es la continuación directa del GEMM SVE de E3 |
| Remke et al., «Hello SME! Generating Fast Matrix Multiplication Kernels Using the Scalable Matrix Extension» [11] | Artículo (arXiv) | Ejemplo de núcleos GEMM con SME y de cómo se mide su rendimiento |
| Notas de versión de gem5 [5] | Documentación oficial | Saber qué extensiones soporta cada versión del simulador antes de diseñar un experimento |

---

## Referencias

[1] Z. Xiu, «Part 1: Arm Scalable Matrix Extension (SME) Introduction», Arm Community Blogs, 23 may. 2024.
https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/arm-scalable-matrix-extension-introduction

[2] Z. Xiu, «Part 2: Arm Scalable Matrix Extension (SME) Instructions», Arm Community Blogs, 24 jun. 2024.
https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/arm-scalable-matrix-extension-introduction-p2

[3] Arm, «SME», Arm Learning Insights. https://learn.arm.com/insights/sme/

[4] Z. Xiu, «Part 4: Arm SME2 Introduction», Arm Community Blogs, 4 nov. 2025.
https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/part4-arm-sme2-introduction

[5] gem5, «RELEASE-NOTES.md», versión 23.0 (Arm ISA improvements: FEAT_SME).
https://gem5.googlesource.com/public/gem5/+/refs/heads/develop/RELEASE-NOTES.md

[6] RISC-V International, «RISC-V Ratified Specifications Library».
https://docs.riscv.org/reference/home/index.html

[7] M. Perotti et al., «A “New Ara” for Vector Computing: An Open Source Highly Efficient
RISC-V V 1.0 Vector Processor Design», IEEE 33rd Int. Conf. on Application-specific Systems,
Architectures and Processors (ASAP), 2022. arXiv:2210.08882.
https://arxiv.org/abs/2210.08882

[8] J. K. L. Lee, M. Jamieson, N. Brown y R. Jesus, «Test-driving RISC-V Vector hardware for HPC», First International Workshop on RISC-V for HPC (ISC 2023), arXiv:2304.10319.
https://arxiv.org/abs/2304.10319

[9] S. Nassyr et al., «Great Expectations: Benchmarking the Real-World Performance of RVV 1.0
in HPC», International Workshop on RISC-V for HPC (ISC 2026), arXiv:2608.28097. https://arxiv.org/abs/2608.28097

[10] Arm, «Multiplying matrices with SME2», Arm Learning Paths.
https://learn.arm.com/learning-paths/cross-platform/multiplying-matrices-with-sme2/overview/

[11] S. Remke y A. Breuer, «Hello SME! Generating Fast Matrix Multiplication Kernels Using
the Scalable Matrix Extension», arXiv:2409.18779, 2024. https://arxiv.org/abs/2409.18779
