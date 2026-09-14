# Tipos de pruebas

Este taller trabaja con tres niveles de prueba distintos sobre el mismo proyecto. La diferencia entre ellos no es solo el tamaño del código que tocan, sino **qué pregunta responde cada uno** y **qué tan real es el entorno** contra el que corren.

## Unitarias (`*Test.java`, Surefire, `mvn test`)

Prueban una clase (normalmente el caso de uso `RegisterVoter`/`Registry`) de forma completamente aislada, usando **dobles de prueba** (mocks o fakes) en lugar de una base de datos real. Responden la pregunta: *¿la lógica de negocio, por sí sola, es correcta?*

- No requieren base de datos, Docker ni red.
- Corren en milisegundos.
- Ya se trabajaron en el taller anterior; en este taller se ampliaron con más casos límite (edad negativa, edad por encima del máximo, persona fallecida, id no positivo) y con un `FakeRepository` propio (ver [Pruebas con Mockito](Pruebas-con-Mockito)).

## De integración (`*IT.java`, Failsafe, `mvn verify`)

Prueban cómo interactúan **componentes reales** entre sí — típicamente el caso de uso contra una base de datos H2 en memoria real (no un mock). Responden la pregunta: *¿el caso de uso y la capa de persistencia funcionan correctamente juntos?*

- Usan H2 (rápida, en memoria) como sustituto de PostgreSQL para la mayoría de los casos.
- Un subconjunto adicional usa **Testcontainers** para correr contra un PostgreSQL real en Docker, porque H2 no reproduce fielmente el dialecto SQL de Postgres (ver [Bases de datos reales con Testcontainers](Bases-de-Datos-Reales-Testcontainers)).
- Más lentas que las unitarias (cientos de milisegundos a varios segundos), pero mucho más rápidas que levantar el sistema completo.

## De sistema (`*IT.java`, HTTP end-to-end)

Prueban la aplicación **como caja negra**, a través de su API HTTP real (`RegistryControllerIT`), y la interacción **entre dos servicios** vía contract testing con Pact (`certificados` como consumidor, `registraduria` como proveedor). Responden la pregunta: *¿el sistema completo, expuesto como lo vería un cliente externo, se comporta como se espera?*

- Verifican códigos de estado HTTP (200, 400, 409, 422), formato de las respuestas y validación de entrada.
- El contract testing verifica que dos servicios que **nunca se levantan juntos** en la prueba, igual sean compatibles entre sí (ver [Contract testing con Pact](Contract-Testing-Pact)).

## Por qué las tres son necesarias

Una prueba unitaria en verde con un mock no garantiza que la consulta SQL real funcione contra PostgreSQL; una prueba de integración con H2 no garantiza que el dialecto de PostgreSQL se comporte igual; y ninguna de las dos garantiza que el contrato HTTP expuesto al consumidor externo (`certificados`) siga siendo válido tras un cambio interno. Cada nivel cierra un hueco que el anterior deja abierto — por eso la matriz de pruebas del taller (ver [Resultados](Resultados)) incluye deliberadamente filas redundantes entre H2/Mock/Fake para el mismo caso de negocio: cada técnica responde una pregunta distinta.
