# AC2 — Ficha de vigilancia tecnológica

**Estudiante:** Julio Quesada Hernández · **Proyecto:** gem5 GEMM (EL4314)

Fuentes verificadas para esta ficha el 29/11/2026. Se estudian dos líneas de evolución arquitectónica relacionadas con los benchmarks y E5; no se realizaron simulaciones nuevas de estas tecnologías.

## Tecnología 1: Arm SVE2 (Scalable Vector Extension 2)

**Qué es.** SVE2 amplía SVE en Armv9-A conservando la programación agnóstica a la longitud vectorial y la predicación por elemento. Agrega operaciones orientadas, entre otras aplicaciones, a procesamiento entero, señales y multimedia. La longitud implementada puede variar en múltiplos de 128 bits hasta 2048 bits [1].

**Por qué importa.** En el GEMM vectorial utilizamos intrínsecos SVE para procesar varios elementos `float` en una iteración. Con SVE2 se conserva el principio de adaptar el programa a la longitud disponible, pero se amplía el conjunto de operaciones y aplicaciones. Esto permite reutilizar el modelo de programación en otras cargas de trabajo. No implica que un GEMM que ya utiliza instrucciones SVE sea automáticamente más rápido en SVE2: la ganancia depende de las instrucciones y del hardware.

**Cómo contribuye a mi aprendizaje.** Me permite distinguir la arquitectura de instrucciones de su implementación física y comprender que la vectorización no se limita a GEMM. Como ejercicio futuro, podría comparar un bucle entero de procesamiento de señales con SVE2 frente a una versión escalar, verificar su ensamblador y medir ciclos e instrucciones, previa comprobación del soporte del simulador.

## Tecnología 2: AMBA CHI y su evolución CHI Chip-to-Chip (C2C)

**Qué es.** CHI define una interfaz y transacciones de interconexión coherente para procesadores y otros componentes. Su evolución CHI C2C extiende el intercambio de transacciones CHI a sistemas con varios chips o chiplets; Arm publicó la especificación inicial en 2024 [2, 3]. Ruby incluye un modelo CHI configurable que permite representar variantes de coherencia MESI y MOESI [4].

**Por qué importa.** En E5 observamos que la ubicación de los datos altera las solicitudes de exclusividad y el tráfico de coherencia. En sistemas con más núcleos y chiplets, la interconexión, los directorios y la latencia de comunicación adquieren mayor importancia. CHI no elimina por sí mismo el falso compartido; el diseño del programa sigue siendo determinante.

**Cómo contribuye a mi aprendizaje.** Es una continuación de E5: además de estudiar los estados de una línea de caché, permite investigar cómo las solicitudes se comunican entre nodos. Como trabajo futuro, compararía una configuración Ruby CHI con los resultados existentes de MESI y MOESI, manteniendo la carga y documentando las diferencias de jerarquía. Para ello tendría que verificar o preparar un entorno con CHI; los binarios actuales se construyeron para los dos protocolos de E5. El modelo CHI de gem5 no implica soporte completo de CHI C2C.

## Recursos de aprendizaje

| Recurso | Aplicación |
|---|---|
| Arm Learning Paths: Port Code to Arm Scalable Vector Extension [5] | Practicar predicación y bucles de longitud agnóstica, modificando el benchmark SVE. |
| Learning gem5, Introduction to Ruby [6] | Comprender controladores, redes y máquinas de estados antes de ampliar E5. |

## Referencias

[1] Arm, *Introducing SVE2: New features in SVE2*. https://support.arm.com/documentation/102340/0100/New-features-in-SVE2?lang=en

[2] Arm, *AMBA 5*. https://www.arm.com/en/architecture/system-architectures/amba/amba-5

[3] Arm, *Ecosystem Collaboration Drives New AMBA Specification for Chiplets*, 14 feb. 2024. https://newsroom.arm.com/blog/amba-chi-c2c-specification

[4] gem5, *CHI*. https://www.gem5.org/documentation/general_docs/ruby/CHI/

[5] Arm, *From Arm Neon to SVE*. https://learn.arm.com/learning-paths/servers-and-cloud-computing/sve/sve_basics/

[6] gem5, *Introduction to Ruby*. https://www.gem5.org/documentation/learning_gem5/part3/MSIintro/
