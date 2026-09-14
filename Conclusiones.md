# Conclusiones técnicas

## Reflexión final

**¿Qué capas fueron más difíciles de probar y por qué?**
La capa de `infrastructure` (persistencia) fue la más costosa de probar bien, no porque su lógica sea complicada, sino porque es la única capa donde "verde" puede mentir: una prueba contra H2 pasa aunque el SQL no sea portable a PostgreSQL (ver la divergencia de plegado de identificadores en [Bases de datos reales con Testcontainers](Bases-de-Datos-Reales-Testcontainers)). La capa `delivery` también costó más de lo esperado una vez se introdujo el cambio de `DUPLICATED` a `409`, porque expuso una dependencia oculta: el cliente HTTP de otro servicio (`RegistraduriaClient`) asumía que toda respuesta sería 2xx.

**¿Qué beneficios observas en usar mocks frente a H2 o base real?**
Los mocks son la única forma práctica de probar *ausencia* de interacción (`verifyNoInteractions`, `verify(repo, never())...`) y de simular fallos de infraestructura (una `SQLException`) que serían casi imposibles de provocar de forma determinista contra una base real. Cuestan cero tiempo de ejecución. Su límite es que un mock siempre responde lo que se le programó, nunca lo que la base de datos real haría distinto — por eso no reemplazan a H2 ni a Testcontainers, sino que responden una pregunta distinta (ver [Pruebas con Mockito](Pruebas-con-Mockito)).

**¿Cómo mejorarías el diseño de `RegistryController` o `RegistryRepository` para facilitar las pruebas automáticas?**
En `RegistryController`, extraería el mapeo de `RegisterResult` a `HttpStatus` a un componente propio (por ejemplo, un `RegisterResultHttpMapper`), en vez de tenerlo como un condicional inline en el método `register`. Eso permitiría probar esa traducción de forma unitaria y pura, sin necesidad de levantar el contexto de Spring completo. En `RegistryRepository`, separaría la construcción de la cadena de conexión JDBC de la lógica de acceso a datos, para poder inyectar configuraciones de prueba (como el nombre de base de datos H2 por clase) sin tocar el constructor principal — algo que hoy se resuelve con convenciones de nombre (`regdb_ctrl_it`) en lugar de con inyección explícita.

**¿Qué aprendiste sobre integración continua (CI) al ejecutar tus pruebas con Maven y JaCoCo?**
Que "pruebas en verde" y "cobertura reportada" son dos cosas separadas que hay que verificar por separado: JaCoCo genera reportes distintos para Surefire (`jacoco/`) y Failsafe (`jacoco-it/`) por defecto, y sin fusionarlos explícitamente (`jacoco:merge` + un tercer `report`) el "80% global" que exige un pipeline de CI es simplemente inalcanzable de ver en un solo número — hay que construirlo. También aprendí que un `mvn test` que pasa en verde no dice nada sobre las pruebas de integración (`*IT.java` no corren ahí), así que un pipeline de CI que solo ejecute `mvn test` daría una falsa sensación de seguridad; el paso correcto para un gate de CI es `mvn clean verify`.

## Sobre los niveles de prueba

Trabajar los tres niveles (unitario, integración, sistema) sobre el mismo caso de uso dejó claro que no son redundantes entre sí, aunque a veces prueben "lo mismo" en apariencia: una prueba unitaria con mock confirma que el caso de uso *llama correctamente* al puerto de persistencia; una prueba de integración con H2 confirma que esa llamada *efectivamente persiste* los datos correctamente; y una prueba de sistema por HTTP confirma que *el cliente externo* recibe la respuesta correcta. Cada capa de la arquitectura limpia expone un punto natural donde insertar exactamente el tipo de doble de prueba (o componente real) que hace falta para responder esa pregunta, sin tener que modificar el código de producción para hacerlo testeable.

## Sobre H2 vs. PostgreSQL real

La prueba `shouldResolveQuotedLowercaseIdentifier` fue la evidencia más concreta de por qué "verde en H2" no basta: la misma consulta SQL se resuelve distinto según el motor, por una diferencia de plegado de identificadores (H2 a mayúsculas, PostgreSQL a minúsculas) que ningún test contra H2 podría detectar. Testcontainers costó ~26x más tiempo de ejecución que el equivalente en H2, y ese costo se justificó exactamente ahí: no se trata de mover todas las pruebas a Postgres real, sino de usarlo selectivamente donde la fidelidad del motor importa.

## Sobre contract testing

El experimento de ruptura deliberada de contrato (`id` → `documento`) fue el ejercicio más revelador: sin Pact, ese tipo de incompatibilidad entre dos servicios solo se habría descubierto en producción o en un ambiente de integración manual costoso de mantener. Con Pact, se detectó en segundos, sin necesidad de levantar ambos servicios a la vez — y quedó claro por qué, a escala real (repositorios y pipelines separados), esto requiere un Pact Broker en lugar de una carpeta local de pactos.

## Sobre el defecto DUPLICATED → 409

Este fue el caso más ilustrativo de que un cambio aparentemente pequeño (un código de estado HTTP) tiene efectos en cascada en un sistema con más de un servicio: cambiar `200` a `409` obligó a revisar el cliente HTTP consumidor (`RestTemplate` lanza excepciones en 4xx por defecto) y el contrato de Pact acordado entre ambos servicios. Sin las pruebas de sistema y de contrato ya existentes, ese efecto en cascada se habría descubierto en tiempo de ejecución, no en el pipeline.

## Sobre cobertura de código

La cobertura por separado de Surefire y Failsafe (46% y 75%) habría dado una imagen incompleta y, sobre todo, **no comparable directamente con el umbral del 80% de la rúbrica**, que evidentemente se refiere a la cobertura combinada del proyecto. Fusionar ambos `.exec` con `jacoco:merge` fue necesario para obtener un número global auténtico (92%) en vez de sumar visualmente dos reportes separados — una diferencia que además evita el error de reportar una cobertura menor a la real, o de tener que justificar manualmente por qué el número "real" es mayor que cualquiera de los dos reportes por separado.

## Reflexión general

El mayor aprendizaje del taller no fue una técnica aislada, sino la idea de que las pruebas de integración y sistema no reemplazan a las unitarias ni compiten con ellas: cada nivel existe para cerrar un hueco específico que el nivel anterior deja abierto por diseño (velocidad a cambio de aislamiento), y la arquitectura limpia del proyecto es la que hace posible insertar el doble de prueba correcto en el punto correcto, en lugar de tener que elegir entre "todo real" o "todo simulado".
