# Conclusiones técnicas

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
