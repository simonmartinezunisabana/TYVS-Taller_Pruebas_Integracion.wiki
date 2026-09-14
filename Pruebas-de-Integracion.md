# Pruebas de Integración

Ubicadas en `RegistryIT.java`, corren el caso de uso `Registry` contra una base de datos **H2 real en memoria** (no un mock), verificando que el caso de uso y la capa de persistencia funcionan correctamente juntos.

## Formato AAA (Arrange-Act-Assert)

Cada prueba sigue el mismo esquema:

```java
@Test
public void shouldRejectUnderagePersonAndNotPersistIt() {
    // Arrange
    int id = 42;
    // Act
    RegisterResult result = registry.register(id, "Menor", 17, true);
    // Assert
    assertEquals(RegisterResult.UNDERAGE, result);
    assertFalse(repo.existsById(id));
}
```

La parte de *Assert* verifica dos cosas a la vez en los casos de rechazo: el resultado devuelto **y** que el registro efectivamente no haya quedado persistido (`assertFalse(repo.existsById(id))`) — sin esa segunda aserción, una prueba podría pasar en falso si el resultado es correcto pero el dato se guardó de todos modos.

## Casos cubiertos

Además de los casos ya existentes (`shouldRegisterValidPerson`, `shouldPersistValidVoterAndRejectDuplicates`), se añadieron 5 pruebas de casos límite y de rechazo:

- `shouldRejectUnderagePersonAndNotPersistIt` — menor de edad.
- `shouldRejectNegativeAgeAsInvalidAndNotPersistIt` — edad negativa.
- `shouldRejectAgeAboveMaximumAsInvalidAndNotPersistIt` — edad por encima del máximo biológico.
- `shouldRejectDeadPersonAndNotPersistIt` — persona fallecida.
- `shouldRejectNonPositiveIdAsInvalidAndNotPersistIt` — id no positivo.

Las 7 pruebas de esta clase corren en **~0.43 segundos** en total, lo cual demuestra por qué H2 es la opción por defecto para integración: es prácticamente tan rápida como una prueba unitaria, pero ejercita SQL real (esquema, inserciones, consultas) en lugar de un doble de prueba.

## Límite de esta técnica

H2 no es PostgreSQL: aunque válida para verificar que el caso de uso y el repositorio colaboran bien, no garantiza que el mismo código se comporte igual contra el motor de base de datos real de producción (diferencias de dialecto SQL, tipos de datos, comportamiento transaccional). Ese hueco lo cierra la siguiente técnica: ver [Bases de datos reales con Testcontainers](Bases-de-Datos-Reales-Testcontainers).
