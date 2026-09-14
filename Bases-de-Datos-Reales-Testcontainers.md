# Bases de datos reales con Testcontainers

H2 en memoria es rápida, pero **no es PostgreSQL**: no reproduce fielmente su dialecto SQL, sus tipos de datos ni su comportamiento transaccional. Una prueba en verde contra H2 no garantiza nada sobre el motor real de producción. Testcontainers cierra ese hueco levantando un **PostgreSQL real dentro de un contenedor Docker**, exclusivamente para la duración de la prueba, y destruyéndolo al terminar.

## `RegistryRepositoryPostgresIT`

Las pruebas de esta clase (5 en total) corren contra `postgres:13-alpine` (imagen elegida tras un ajuste de compatibilidad, ver más abajo) y cubren:

- `shouldPersistAndRejectDuplicate` — mismo comportamiento de duplicados que sobre H2, pero contra Postgres real.
- `shouldRoundTripRecord` — los datos leídos de vuelta son exactamente los escritos.
- `shouldRejectOversizedName` — un nombre más largo que la columna `VARCHAR(100)` provoca una excepción real de infraestructura (algo que H2 podría no reproducir igual).
- `shouldResolveQuotedLowercaseIdentifier` — demuestra una **divergencia real de dialecto SQL**: una consulta con `SELECT "name"` (identificador entre comillas, minúsculas) se resuelve correctamente en PostgreSQL, pero fallaría en H2, porque H2 pliega los identificadores a mayúsculas por defecto mientras PostgreSQL los pliega a minúsculas. Esta es la prueba que justifica, con evidencia concreta, por qué "verde en H2" no es suficiente.
- `shouldBeRunningOnPostgres` — verificación de sanidad: confirma que el motor detrás del contenedor es realmente PostgreSQL y no H2.

## Costo: velocidad

Las 5 pruebas de Testcontainers tardan **~11.3 segundos**, frente a los ~0.43 segundos de las 7 pruebas equivalentes sobre H2 (`RegistryIT`) — una diferencia de **~26x**. Ese costo es el precio de la fidelidad: se paga solo donde aporta evidencia que H2 no puede dar (la divergencia de dialecto), no en todos los casos.

## Incidente resuelto: Docker Engine 29 y Testcontainers 1.19.8

Al ejecutar estas pruebas por primera vez, todas se saltaban en silencio. El diagnóstico, paso a paso:

1. Se añadió temporalmente `printStackTrace()` en el método `hayDocker()` para ver la causa real en vez de que quedara silenciada.
2. Primer error real: `ContainerFetchException` al no poder descargar `testcontainers/ryuk:0.7.0`. Se resolvió haciendo `docker pull testcontainers/ryuk:0.7.0` manualmente.
3. Segundo error real: `BadRequestException (Status 400)` referenciando el pipe de Docker en Windows (`npipe://./pipe/docker_cli`). Se intentó, sin éxito: borrar `~/.testcontainers.properties`, fijar `DOCKER_HOST` al pipe, y luego a `tcp://localhost:2375` (habilitando esa opción en Docker Desktop) — el mismo error se repitió en los tres intentos.
4. Investigación (búsqueda web + el issue `testcontainers/testcontainers-java#11235`) reveló la causa raíz: **Docker Engine 29 exige una versión de API ≥ 1.40**, pero el cliente `docker-java` que trae Testcontainers 1.19.8 negocia por defecto la versión 1.32, y el servidor rechaza la conexión.
5. **Solución aplicada**: un archivo `registraduria/src/test/resources/docker-java.properties` con una sola línea:
   ```properties
   api.version=1.44
   ```
   Esto fuerza al cliente a usar una versión de API compatible con Docker Engine 29, sin necesidad de actualizar Testcontainers a la serie 2.x (un cambio mucho más invasivo). Tras aplicar el archivo, se pudo eliminar por completo la variable de entorno `DOCKER_HOST` y las pruebas conectaron sin problema.

Este incidente es también uno de los "defectos" documentados con más detalle en [Resultados](Resultados) — aunque en este caso el defecto está en el tooling del entorno, no en el código de la aplicación, la investigación y el workaround documentado son parte del entregable.
