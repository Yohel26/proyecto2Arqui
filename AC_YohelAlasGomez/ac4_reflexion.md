# AC4 — Reflexión crítica individual

**Estudiante:** Yohel Alas Gómez · **Proyecto:** gem5 GEMM (EL4314)

*Estructura según el ciclo reflexivo de Gibbs (1988).*

**Descripción.** Mi parte del proyecto fue el entorno gem5/Docker, el experimento E3
(SVE escalar vs. vectorial) y la integración E6 (propuesta bajo un presupuesto de costo
32). Empecé sin haber usado nunca gem5, SVE, OpenMP ni Ruby: 9 de las 12 competencias
de mi matriz estaban en 0.

**Sentimientos.** Al inicio me sentí inseguro, porque cada parte dependía de otra que
tampoco dominaba: no podía probar SVE sin un gem5 funcionando, ni proponer un diseño
sin entender las estadísticas. En la última semana hubo presión por el tiempo, pero
ver que las corridas pasaban la verificación me dio confianza en los resultados.

**Evaluación.** Las tres brechas prioritarias se cumplieron: la imagen Docker la usa
todo el grupo, el bucle SVE pasa la verificación con las cuatro VL y pude explicar con
estadísticas por qué el speedup deja de escalar. Mi nivel promedio subió de 0.4 a 1.7.

| Competencia | Inicial | Final |
|---|---|---|
| Estadísticas de gem5 (4) | 0 | 2 |
| Intrínsecos ACLE de SVE (6) | 0 | 2 |
| Coherencia y Ruby (10) | 0 | 2 |
| Compilar y configurar gem5 (2, 3) | 0 | 1 |
| SVE, ensamblador, OpenMP (5, 7, 9) | 0 | 1 |
| Automatización y pruebas (12) | 2 | 2 |

Ninguna competencia llegó a 3. Cumplí las metas, pero en varias todavía necesito ayuda
o documentación para trabajar.

**Análisis de las estrategias.**

- *Lectura de código existente: eficaz.* Leer el código de Julio y la configuración de
  E5 me permitió reutilizar en lugar de reescribir. El desensamblado idéntico después
  de la refactorización y la corrida escalar que reproduce E1 lo demuestran
  (bitácora, entradas 4 y 6).
- *IA generativa: eficaz para avanzar, parcialmente eficaz para aprender.* Me permitió
  terminar E3 y E6 a tiempo y verificar todo con simulaciones propias y 47 pruebas
  (declaración de IA). Pero las competencias donde la IA escribió la mayor parte del
  código (compilar gem5, OpenMP, ensamblador) quedaron en nivel 1: el resultado
  funciona, pero no lo podría reproducir solo. Donde usé la IA para que me explicara
  (estadísticas, coherencia), llegué a nivel 2.
- *Tutoriales y videos: eficaces solo al inicio.* Sirvieron para Docker y la instalación
  de gem5 (entradas 1 y 2), pero no cubren SVE ni gem5 v26, por lo que después dejé de
  usarlos.

Además, cambié de estrategia durante el proyecto: trabajé todo en `main` y luego tuve
que separarlo en ramas por experimento (entrada 9). Hacerlo desde el inicio habría
ahorrado tiempo y facilitado la revisión de los compañeros.

**Conclusión.** Aprendo más rápido partiendo de código que ya funciona y modificándolo
que leyendo teoría sola. La IA acelera mucho el trabajo, pero el aprendizaje solo
ocurre cuando le pido que explique y luego compruebo yo mismo el resultado.

**Plan de acción.** Ante la próxima tecnología nueva: (1) empezar desde la primera
semana, porque casi todo mi trabajo quedó concentrado al final; (2) hacer un ejemplo
mínimo propio antes de pedirle código a la IA, y usarla más para explicar que para
escribir; (3) usar una rama por tema desde el principio; (4) agregar documentación
oficial (gem5, Arm ACLE) a mis estrategias, porque los videos se desactualizan.

**Aporte al video (2 min de aprendizaje continuo).** Qué necesitábamos: un entorno gem5
común. Qué hicimos: una imagen Docker compartida y código común reutilizado. Qué
funcionó: verificar cada resultado con simulación, también los que hizo la IA.
