# Comparación de IAs generativas de imágenes

Trabajo Fin de Grado de **Laura Szmigielska** · Grado en Sistemas de Información, ETSISI (Universidad Politécnica de Madrid) · Tutor: Agustín Yagüe · 2026 · **Calificación: 9/10**

¿Qué herramienta de IA conviene para crear imágenes, y cuánto influye cómo se escribe el prompt? Para responderlo lancé los mismos 9 prompts en 6 herramientas y pedí a 3 personas que puntuaran las 54 imágenes sin saber cuál había hecho cada una.

![El mismo prompt avanzado de ilustración infantil en las seis herramientas](.github/mismo_prompt_seis_herramientas.jpg)

*El mismo prompt (un zorro de cuento con bufanda roja) en las seis herramientas. Imágenes recortadas a cuadrado.*

**[Leer la memoria completa (PDF, 80 páginas)](TFG_Laura_Szmigielska.pdf)** · **[Ver la presentación de la defensa](Presentacion_defensa.pdf)**

## Qué descubrí

- **No hay una herramienta que gane en todo.** Ideogram 2.0 es la más equilibrada (4,46 sobre 5) y DALL·E 3 la más fiel a lo que se le pide (4,56 en fidelidad).
- **Más detalle en el prompt no siempre da mejor nota.** El nivel intermedio (3,94) supera al básico y al avanzado (3,82 los dos). Parte de la diferencia se debe a cómo se mide: un prompt largo tiene más condiciones que cumplir.
- **Las personas siguen siendo lo más difícil de construir bien.** Tienen la coherencia visual más baja (3,65), mientras que la arquitectura es el escenario mejor resuelto (4,25 de media).
- **Las dos mejores son también las más lentas,** con unos 40 segundos por imagen.

| Herramienta | Fidelidad | Coherencia | Estilo | Nota global | Tiempo medio |
|---|---:|---:|---:|---:|---:|
| Ideogram 2.0 | 4,44 | 4,81 | 4,33 | **4,46** | 40,2 s |
| DALL·E 3 | 4,56 | 4,63 | 3,33 | **4,17** | 37,2 s |
| Midjourney v7 | 4,41 | 4,44 | 2,33 | **3,86** | 26,0 s |
| Adobe Firefly 3 | 4,22 | 4,15 | 3,33 | **3,82** | 15,2 s |
| Stable Diffusion 3.5 | 3,85 | 3,78 | 3,33 | **3,60** | 15,4 s |
| Flux.1 [schnell] | 3,48 | 3,41 | 3,33 | **3,24** | 9,6 s |

![Puntuación según el nivel de detalle del prompt](.github/nivel_de_prompt.png)

## Cómo lo hice

1. **Tres escenarios:** personas en movimiento, arquitectura e ilustración infantil.
2. **Tres niveles de prompt** en cada uno: básico, intermedio y avanzado.
3. **Evaluación ciega:** tres personas puntuaron de 1 a 5 la fidelidad al prompt y la coherencia visual. La consistencia de estilo la valoró una sola persona.
4. **Nota global ponderada,** con pesos distintos según el escenario: en personas importa más la anatomía y en ilustración, el estilo.
5. **Concordancia entre evaluadores:** kappa de Fleiss de 0,17 e ICC(2,1) de 0,48.

Todo el estudio costó 66,41 € en suscripciones.

## Qué hay que tener en cuenta

Son 54 imágenes y tres evaluadores que no siempre coincidieron, así que es una primera aproximación y no una prueba estadística. Las diferencias de menos de dos décimas las trato como empates. Además, estas herramientas cambian muy rápido: los resultados son una foto de mediados de 2026.

## Los datos

En [`datos/puntuaciones.csv`](datos/puntuaciones.csv) están las puntuaciones de las 54 imágenes, con los evaluadores anónimos (`e1`, `e2` y `e3`) y el tiempo de generación en segundos. El código de cada prompt combina escenario y nivel: `P1-A` es personas, nivel básico. Los prompts completos están en el apartado 4.5 de la memoria.

## Sobre esta versión

El texto de la memoria es el original. En cinco capturas de pantalla he borrado datos personales de la barra del navegador.

© 2026 Laura Szmigielska. Si quieres usar o citar este trabajo, menciona la autoría.
