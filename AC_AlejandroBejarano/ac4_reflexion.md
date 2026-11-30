# AC4 — Reflexión crítica individual

**Estudiante:** Alejandro Bejarano Rodríguez · **Proyecto:** gem5 GEMM (EL4314)  
*Reflexión basada en el ciclo de Gibbs (1988).*

**Descripción.** Automaticé los scripts `run_e2.sh` y `run_e4.sh`, y ejecuté E2 (ancho de emisión y ROB) y E4 (speedup y eficiencia con 1–8 núcleos O3). Empecé sin experiencia con gem5, O3CPU ni OpenMP; 7 de mis 12 competencias estaban en nivel 0 o 1.

**Sentimientos.** Me preocupaba el poco tiempo: gran parte del trabajo quedó para la última semana y las herramientas eran nuevas para mí. La organización del equipo redujo esa presión: Yohel preparó Docker y Julio entregó los benchmarks, así que pude avanzar sobre una base funcional. Confirmar los patrones esperados —el IPC se estanca con ancho ≥ 2 y la eficiencia llega a ≈ 98 % con 8 núcleos— me dio confianza. En cambio, redactar el informe, los documentos AC y el video al final fue apresurado.

**Evaluación.** El script de E2 automatizó 12 corridas y el grupo lo usó sin cambios. En E2, las estadísticas de gem5 indicaron que el límite del IPC con ancho ≥ 2 era la caché L1D, no el ancho de emisión. En E4, el speedup fue 7.823 con 8 núcleos y la eficiencia, 97,78–100 %, lo que estima una fracción serial de ≈ 0,36 %. Mi promedio en la matriz de competencias aumentó de ≈ 0,9 a ≈ 1,75; ninguna llegó a nivel 3. En gem5 desde cero, OpenMP avanzado y compilación cruzada llegué a nivel 1: comprendí el trabajo, pero dependí de compañeros o IA y no podría reproducirlo todo sin ayuda.

**Análisis.** Consultar a mis compañeros fue lo más eficaz para desbloquearme, y el repositorio compartido permitió aprovechar sus benchmarks y el entorno ya configurado. La IA me ayudó a entender estadísticas y la ley de Amdahl, pero su primer script Bash usó parámetros incompatibles con nuestra versión de gem5; verificarlo y corregirlo tomó más tiempo que partir de una plantilla existente. También debí leer antes `run_e1.sh`, `parse_stats.py` y la plantilla del curso: buscar documentación externa y probar opciones de `se.py` sin revisar primero el código produjo corridas inválidas.

**Conclusión y aprendizajes.** Aprendo mejor modificando una solución funcional en pasos pequeños y comprobando cada resultado. De esta experiencia me llevo que conviene empezar con tiempo, revisar primero el código y la documentación oficial, y usar la IA para aclarar conceptos, verificando sus sugerencias en el entorno real. También aprendí que los entregables escritos y el video requieren trabajo distribuido durante el proyecto, no solo al final.

**Aporte al video (2 min).** Necesitábamos comprender el comportamiento superescalar y el escalamiento multinúcleo. Automatizamos las corridas y la extracción de métricas; el repositorio compartido evitó duplicar trabajo y las simulaciones reales respaldaron las conclusiones.
