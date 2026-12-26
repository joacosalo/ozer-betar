# Ozer Betar

Herramienta creada por Joaquín Salomón para los educadores de Betar: madrijim, bogrim y la Hanagá, mayores de 18. Responde consultas sobre la ideología y la historia de Betar (Ruaj Betarí, Jabotinsky, símbolos, Shoá, conflicto árabe-israelí) y ayuda a preparar peulot, sijot y material educativo.

No está pensada para que la usen los janijim: ellos reciben el contenido a través de su madrij, en la peulá.

## Fuentes

- **Mishnat Betar — Ideario de Betar Uruguay** (Beta 3.2, Joaquín Salomón). Tiene prioridad en todo lo ideológico.
- **El Libro Azul de Betar** (capítulos 2, 4, 7, 8, 9 y 10). Se usa para historia y contexto, y como complemento donde Mishnat Betar no llega.

Si las dos fuentes se contradicen en algo ideológico, vale lo que dice Mishnat Betar. Si ninguna de las dos cubre una pregunta, el asistente lo dice.

## Cómo se usa

Preguntale directamente, por ejemplo:

- "¿Qué es el Hadar betarí?"
- "¿Cómo le explico el Monismo a una kvutzá de 12 años?"
- "Preparame una peulá de 1 hora sobre Ki Sheket Hu Refesh para janijim de liceo"
- "¿Qué dice Betar sobre el Shtei Guedot?"
- "¿Qué hizo Betar durante la Shoá?"

## Actualizar las fuentes

Los textos están en `skills/ozer-betar/references/`. Del Libro Azul se incluyen seis capítulos (uno por archivo en `libro-azul/`), por el límite de 500 KB de texto del directorio. Cuando salga una versión nueva de Mishnat Betar, hay que reemplazar `mishnat-betar.md` (y actualizar `indice.md`).
