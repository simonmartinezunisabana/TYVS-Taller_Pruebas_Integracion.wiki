# Arquitectura limpia

El proyecto `registraduria` está organizado en capas siguiendo los principios de Clean Architecture, lo que fue clave para poder probar cada nivel (unitario, integración, sistema) de forma aislada.

## Capas

- **`domain`** — el modelo de negocio puro: entidades como `RegistryRecord`, sin dependencias de frameworks ni de infraestructura.
- **`application`** (`usecase` / `port`) — la lógica de negocio (`Registry`/`RegisterVoter`) y los **puertos** (interfaces) que esa lógica necesita, como `RegistryRepositoryPort`. El caso de uso no sabe si detrás del puerto hay H2, PostgreSQL o un `HashMap` en memoria.
- **`infrastructure`** (`persistence`) — las implementaciones concretas de esos puertos: el repositorio JDBC que sabe hablar con H2 o PostgreSQL.
- **`delivery`** (`rest`) — los adaptadores de entrada: el controlador HTTP (`RegistryController`), los DTOs de request/response y el manejador de excepciones (`RegistryExceptionHandler`).

## Por qué esto facilita probar

La regla de dependencia de Clean Architecture (las capas externas dependen de las internas, nunca al revés) es exactamente lo que permite:

1. **Sustituir la infraestructura sin tocar el dominio.** El caso de uso solo conoce `RegistryRepositoryPort` (una interfaz), así que en pruebas unitarias se le puede inyectar un mock de Mockito, un `FakeRepository` casero con un `HashMap`, o —en pruebas de integración— una implementación real contra H2 o PostgreSQL, sin cambiar una sola línea del caso de uso.
2. **Probar la capa HTTP de forma independiente.** El controlador (`delivery`) solo depende del caso de uso (`application`), no de la base de datos directamente, así que las pruebas de sistema (`RegistryControllerIT`) pueden enfocarse en códigos de estado, formato de payload y validación (`@Valid`) sin preocuparse por la lógica de negocio, que ya está cubierta en otro nivel.
3. **Aislar el "reto adicional" del contract testing.** El servicio `certificados` consume `registraduria` únicamente a través de su contrato HTTP (`RegistraduriaClient`), nunca importando sus clases internas — es la misma separación de capas, pero entre dos servicios en vez de entre capas de uno solo.

En resumen: cada nivel de prueba descrito en [Tipos de pruebas](Tipos-de-pruebas) existe porque la arquitectura define un punto de sustitución claro (un puerto, un controlador, un cliente HTTP) en el cual insertar un doble de prueba o un componente real, según lo que se quiera verificar.
