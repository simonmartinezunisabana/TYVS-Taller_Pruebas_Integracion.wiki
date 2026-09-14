# Registraduría — Taller de Pruebas de Integración y Sistema

## Descripción del dominio

Este proyecto simula el sistema de registro de votantes de una **Registraduría**. Expone un único caso de uso —`registerVoter`— que decide si una persona puede quedar registrada como votante, aplicando reglas de negocio sobre su edad, su estado vital y si su identificación ya fue usada antes. Ese resultado se expone tanto por un endpoint HTTP (`POST /register`) como, indirectamente, a través de un segundo servicio —`certificados`— que emite un certificado electoral solo a quienes la Registraduría acepta como votantes válidos.

El propósito del taller no es el dominio en sí (ya se trabajó en el taller de pruebas unitarias previo), sino usarlo como caso de estudio para **diseñar, implementar y ejecutar pruebas de integración y de sistema** sobre una arquitectura limpia: verificar cómo interactúan los componentes reales entre sí (caso de uso ↔ persistencia ↔ HTTP ↔ un segundo servicio consumidor), en vez de solo probar clases aisladas.

## Equipo

| Nombre | Correo institucional |
|---|---|
| Simón Martínez | simonmaga@unisabana.edu.co |

## Contenido de esta Wiki

- [Tipos de pruebas](Tipos-de-pruebas) — diferencia entre unitarias, integración y sistema
- [Arquitectura limpia](Arquitectura-limpia) — capas del proyecto y por qué facilitan probar
- [Pruebas de Integración](Pruebas-de-Integracion) — H2 real, formato AAA
- [Pruebas con Mockito](Pruebas-con-Mockito) — dobles de prueba, `when`/`verify`/`never`, y el reto del `FakeRepository`
- [Bases de datos reales con Testcontainers](Bases-de-Datos-Reales-Testcontainers) — PostgreSQL en Docker, divergencia H2/Postgres
- [Contract testing con Pact](Contract-Testing-Pact) — consumidor/proveedor, y una ruptura de contrato demostrada
- [Pruebas de Sistema (HTTP)](Pruebas-de-Sistema) — caja negra, códigos HTTP, `@Valid`
- [Resultados](Resultados) — matriz de pruebas, defectos encontrados, cobertura JaCoCo
- [Conclusiones](Conclusiones) — reflexión técnica final

## Cómo ejecutar el proyecto

```bash
cd registraduria
mvn clean verify
```

- `mvn test` corre **solo** las pruebas unitarias (`*Test.java`, vía Surefire) — rápido, sin base de datos ni Docker.
- `mvn verify` corre **todo**: unitarias + integración + sistema (`*IT.java`, vía Failsafe), incluidas las de Testcontainers (requiere Docker corriendo).

Los reportes de cobertura quedan en:
- `target/site/jacoco/index.html` — solo unitarias
- `target/site/jacoco-it/index.html` — solo integración/sistema
- `target/site/jacoco-merged/index.html` — **cobertura global real** (fusión de ambos)
