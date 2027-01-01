<p align="right"><a href="README.md">English</a></p>

# ISC2 CC Trainer Pro

[Abrir el simulador en GitHub Pages](https://iclexi.github.io/CC-Trainer/) · HTML y JavaScript en un solo archivo

Simulador independiente para preparar la certificación ISC2 CC. Genera 1.000 preguntas de práctica a partir de plantillas propias. Permite estudiar por dominio, simular un examen adaptativo y revisar las explicaciones y el historial local.

## Cómo usarlo

1. Abre [el simulador](index.html) en local o usa [GitHub Pages](https://iclexi.github.io/CC-Trainer/).
2. Escribe un nombre de prueba.
3. Elige `Exam Mode` para un examen cronometrado sin corrección inmediata.
4. Usa `Study Mode`, `Domain Drill` o `Weak Drill` para practicar.
5. Revisa la puntuación final, los temas que necesitan refuerzo, los errores y las explicaciones.
6. Pulsa `Export` para respaldar el progreso local.

![Modo de estudio con un participante ficticio](docs/study.png)

## Terminar un repaso con 12 preguntas falladas

Preparé una copia de prueba con 12 preguntas distintas falladas una vez. Al abrir `Weak Drill` y responder las 12, la versión anterior dejaba el panel sin pregunta. El navegador conservaba las 24 respuestas acumuladas y el historial seguía sin mostrar un intento terminado.

Corregí la selección para que el repaso empiece por las preguntas falladas. Cuando se agotan, el simulador completa las 35 con otras del banco y evita las que ya aparecieron en ese intento.

En la prueba automática elegí siempre la primera opción. En la captura se ven ocho aciertos de 35 y `Attempt complete`. Al recargar, el intento seguía en el historial. Repetí el recorrido con 34 y 35 fallos previos. En los tres casos conté 35 identificadores distintos y recuperé el intento desde el archivo de `Export`.

![Weak Drill terminado con ocho aciertos de 35 en la prueba automática](docs/weak-drill-complete.png)

## Recuperar el progreso

**Import** lee una copia del progreso creada por **Export**. El banco de preguntas está integrado en el simulador. Para practicar con preguntas escritas por ti, consulta el [formato de Cyber Quiz Lab](https://github.com/iClexi/cyber-quiz-lab/blob/main/README.es.md).

### 1. Guardar una copia antes de importar

Abre **Local History** y pulsa **Export**. Guarda el JSON sin editar. Contiene los intentos en `attempts`, las estadísticas en `stats` y el perfil en `profile`. Usa la misma versión del simulador para recuperar la copia. Los registros con la misma clave se actualizan y el perfil se restaura.

Para probarlo usé dos perfiles ficticios y un mismo identificador de intento. Guardé la copia de `Demo A` con tres aciertos de cuatro. El valor de `percent` era `75`.

### 2. Detectar una puntuación imposible

En una copia de prueba cambié solo `percent` a `100`. La versión anterior aceptó el archivo porque el porcentaje estaba dentro del intervalo permitido. El historial mostraba un 100 % pese a los tres aciertos de cuatro.

![Antes de corregir la importación, el historial muestra la puntuación incorrecta del 100 %](docs/history-with-inconsistent-score.png)

### 3. Conservar los datos ante un error

Corregí la validación para comparar el porcentaje con los aciertos y el total, usando el mismo redondeo que al guardar. También se comprueba que las fechas de los intentos y de la última práctica se puedan representar en el navegador.

Cargué `Demo B` con un acierto de cuatro. Al elegir el archivo contradictorio en **Import**, el navegador mostró este aviso.

> Could not import progress. Choose an intact JSON backup from Export, not a question bank. Your saved progress is unchanged.

Cerré el aviso. El historial seguía mostrando `Demo B` con el 25 %. Comparé los intentos, las estadísticas y el perfil guardados en el navegador. Los tres conservaron sus valores. Repetí la comprobación con un JSON incompleto y con un banco de preguntas.

![Historial del perfil de prueba B después de cerrar el aviso de importación](docs/history-after-rejected-import.png)

Cuando la copia incluye resultados por dominio, se comprueban también sus porcentajes y se suman los aciertos y las preguntas. Ambas sumas deben coincidir con las del intento. Para comprobarlo cambié el porcentaje de un dominio con un acierto de dos al 100 % y dejé el total general en 75 %. La importación se detuvo y los tres conjuntos de datos conservaron sus valores.

### 4. Recuperar la copia original

Volví a **Import** y seleccioné el archivo intacto de `Demo A`. Tras el mensaje `Progress imported.` recargué la página. El mismo intento volvió a mostrar el 75 %. Los tres conjuntos de datos coincidieron con los guardados antes de la prueba.

![Vista móvil del historial tras recuperar la copia original de Demo A y recargar](docs/history-after-restoring-export.png)

En otra prueba importé por separado dos estadísticas con los identificadores `7` y `"7"`. El navegador distingue el número del texto. Antes, al exportar solo se conservaba una de las filas. Tras la corrección, recargué la página y el archivo descargado contenía ambas filas y las cinco respuestas acumuladas.

La copia guarda los intentos registrados y las estadísticas. Una sesión en curso no se puede reanudar desde el archivo. Si el contador de una pregunta alcanza el límite de enteros seguros de JavaScript, aparece un aviso. La respuesta cuenta para el intento y se conserva la estadística anterior de esa pregunta.

## Uso local

Descarga `index.html` y ábrelo en un navegador. El archivo contiene la aplicación completa y funciona sin servidor.

## Notas

- Las preguntas se basan en los temas públicos de ISC2 CC. El material es de práctica y no contiene preguntas oficiales.
- El navegador guarda los intentos en local.
- En el examen, la corrección y las explicaciones aparecen al final.
- Los [avisos de terceros](THIRD_PARTY_NOTICES.txt) también están en el código fuente de `index.html`, dentro de `third-party-notices`.
