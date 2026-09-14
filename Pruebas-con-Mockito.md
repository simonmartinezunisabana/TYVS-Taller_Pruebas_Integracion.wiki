# Pruebas con Mockito

Las pruebas unitarias del caso de uso `Registry` usan **dobles de prueba** para aislar la lógica de negocio de la persistencia. En este taller se trabajaron dos técnicas distintas y complementarias: mocks de Mockito y un fake casero.

## Mocks de Mockito (`RegistryWithMockTest`)

Un mock simula el comportamiento de `RegistryRepositoryPort` mediante *stubbing* (`when(...).thenReturn(...)`) y permite **verificar interacciones** que un fake no puede comprobar directamente:

```java
@Test
public void shouldRejectUnderageWithoutTouchingRepository() {
    RegistryRepositoryPort repo = mock(RegistryRepositoryPort.class);
    Registry registry = new Registry(repo);

    RegisterResult result = registry.register(1, "Menor", 17, true);

    assertEquals(RegisterResult.UNDERAGE, result);
    verifyNoInteractions(repo);
}
```

Puntos clave de Mockito usados:
- `when(repo.existsById(anyInt())).thenReturn(true)` — simula que el repositorio ya tiene el id.
- `verify(repo, never()).save(...)` / `verifyNoInteractions(repo)` — comprueba que, ante un rechazo de negocio (menor de edad, fallecido, etc.), el caso de uso **nunca llega a tocar** la persistencia.
- Simulación de fallos de infraestructura: `when(repo.save(...)).thenThrow(new SQLException(...))` para verificar que el caso de uso envuelve el error en una excepción de dominio (`RegistryPersistenceException`) en lugar de dejar escapar el `SQLException` crudo.

Esta técnica es la única que puede confirmar *ausencia de interacción* — algo que un fake con `HashMap` no puede aseverar directamente sin instrumentación adicional.

## El reto del `FakeRepository`

Como reto adicional, se construyó un doble de prueba alternativo: un **fake** hecho a mano que implementa `RegistryRepositoryPort` con un `HashMap<Integer, RegistryRecord>` real en memoria, en vez de simular respuestas:

```java
public class FakeRepository implements RegistryRepositoryPort {
    private final Map<Integer, RegistryRecord> data = new HashMap<>();

    @Override public boolean existsById(int id) { return data.containsKey(id); }

    @Override public void save(int id, String name, int age, boolean isAlive) {
        data.put(id, new RegistryRecord(id, name, age, isAlive));
    }

    @Override public Optional<RegistryRecord> findById(int id) { return Optional.ofNullable(data.get(id)); }

    @Override public void deleteAll() { data.clear(); }
}
```

Con este fake, `RegistryWithFakeRepositoryTest` prueba el **estado real** resultante de una secuencia de operaciones (por ejemplo, registrar un id y luego verificar que un segundo registro con el mismo id sí resulta en `DUPLICATED`, sin necesidad de programar ese comportamiento con `when(...)` — surge naturalmente del propio `HashMap`).

## Mock vs. Fake: cuándo usar cada uno

| | Mock (Mockito) | Fake (`HashMap`) |
|---|---|---|
| Verifica interacciones (`verify`, `never`) | Sí | No directamente |
| Simula fallos de infraestructura (excepciones) | Sí, fácilmente | No es su propósito |
| Refleja un estado real tras varias operaciones | No (cada `when` es independiente) | Sí, naturalmente |
| Velocidad | Instantánea | Instantánea |
| Qué pregunta responde | *¿El caso de uso llama correctamente al puerto?* | *¿El caso de uso produce el estado correcto tras una secuencia de operaciones?* |

Ambas técnicas son deliberadamente redundantes con las pruebas de integración sobre H2 para los mismos casos de negocio — cada una responde una pregunta distinta, como se explica en [Tipos de pruebas](Tipos-de-pruebas) y se documenta en la matriz de pruebas (ver [Resultados](Resultados)).
