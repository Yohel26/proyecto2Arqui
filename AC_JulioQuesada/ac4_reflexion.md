# AC4 — Reflexión crítica individual

**Estudiante:** Julio Quesada Hernández · **Proyecto:** gem5 GEMM (EL4314)

*Estructura basada en el ciclo reflexivo de Gibbs. Niveles según la autoevaluación AC1, reconstruida al cierre.*

**Descripción.** Mi participación consistió en preparar los cuatro benchmarks originales, ejecutar E1 y E5 e integrar sus resultados al repositorio. El principal desafío fue aplicar conceptos de arquitectura en un entorno de simulación que requería herramientas nuevas para mí.

**Sentimientos y evaluación.** Al inicio, la cantidad de herramientas y configuraciones representó una dificultad. Al conseguir que las pruebas funcionaran, pude relacionar los resultados con conceptos vistos en clase. Las tres metas técnicas se cumplieron, aunque completar las simulaciones no significa que pueda reproducir todo sin ayuda. La comparación propuesta de competencias es:

| Competencias (ID de AC1) | Inicial → final | Cambio |
|---|---|---|
| Linux, Git, coherencia, métricas (1, 3, 11, 12) | 1 → 2 | +1 cada una |
| Docker, gem5, compilación cruzada, OpenMP (2, 4, 6, 10) | 0 → 2 | +2 cada una |
| SVE (9) | 0 → 1 | +1 |
| C, ILP y cachés (5, 7, 8) | 2 → 2 | 0 |

**Análisis.** La lectura del código y de las estadísticas fue eficaz para relacionar conceptos con evidencias: pude identificar cómo los MSHR agrupan solicitudes en E1. La experimentación fue la estrategia más útil para comprobar resultados y corregir errores. En E5, el benchmark terminaba el cálculo correctamente, pero gem5 abortaba; repetir la prueba tras incorporar `m5_exit` permitió distinguir ambas situaciones. La IA aceleró el desarrollo, pero su efectividad como recurso de aprendizaje fue parcial: recibir código funcional no equivale a comprenderlo ni a poder desarrollarlo de forma independiente. La revisión documental al cierre permitió identificar nuevas tecnologías, aunque habría sido más útil incorporarla desde el inicio.

**Conclusión y plan de acción.** Aprendí que el rendimiento depende tanto de la arquitectura como de la organización de los datos, y que una métrica aislada no basta para explicar un resultado. Para un próximo proyecto, comenzaría antes, desarrollaría ejemplos mínimos por mi cuenta, consultaría documentación oficial antes de solicitar código a la IA y registraría las actividades y tiempos a medida que ocurren. También explicaría cada modificación antes de ejecutarla para desarrollar mayor autonomía.

**Aporte al video.** Qué necesité: aprender gem5 y aplicar paralelismo y coherencia. Qué hice: pruebas pequeñas, revisión del código y asistencia de IA. Qué funcionó: comprobar las soluciones mediante simulaciones propias; qué debo mejorar: depender menos del código generado y documentar mi proceso desde el inicio.
