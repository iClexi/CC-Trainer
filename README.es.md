<p align="right"><a href="README.md">English</a></p>

# ISC2 CC Trainer Pro

Simulador independiente para preparar la certificación ISC2 CC. Genera 1.000 preguntas de práctica a partir de plantillas propias. Permite estudiar por dominio, simular un examen adaptativo y revisar las explicaciones y el historial local.

## Cómo usarlo

1. Abre [el simulador](index.html) en local o usa [GitHub Pages](https://iclexi.github.io/CC-Trainer/).
2. Escribe un nombre de prueba.
3. Elige `Exam Mode` para un examen cronometrado sin corrección inmediata.
4. Usa `Study Mode`, `Domain Drill` o `Weak Drill` para practicar.
5. Revisa la puntuación final, los temas que necesitan refuerzo, los errores y las explicaciones.
6. Pulsa `Export` para respaldar el progreso local.

![Modo de estudio con un participante ficticio](docs/study.png)

## Recuperar el progreso

Primero guarda una copia con **Export**. Usa **Import** con el respaldo JSON generado por la misma versión del simulador. Contiene `attempts`, `stats` y `profile`. Se actualizan los registros cuyas claves coincidan y se recupera el perfil. El banco original sigue integrado en la aplicación.

Probé un JSON incompleto, un banco de preguntas y registros de progreso inválidos. El aviso deja intacto el progreso guardado. Vuelve a elegir el respaldo válido y comprueba el mensaje `Progress imported.` Revisa el nombre y **Local History** antes de continuar.

## Uso local

Descarga `index.html` y ábrelo en un navegador. El archivo contiene la aplicación completa y funciona sin servidor.

## Notas

- Las preguntas se basan en los temas públicos de ISC2 CC. El material es de práctica y no contiene preguntas oficiales.
- El navegador guarda los intentos en local.
- En el examen, la corrección y las explicaciones aparecen al final.
- Los [avisos de terceros](THIRD_PARTY_NOTICES.txt) también están en el código fuente de `index.html`, dentro de `third-party-notices`.
