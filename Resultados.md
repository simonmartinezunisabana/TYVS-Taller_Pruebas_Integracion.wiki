# Resultados

## Matriz de pruebas

La matriz completa —con cada caso de prueba, su entrada, resultado esperado, tipo de prueba y el nombre exacto del método que lo valida— vive en [`matriz-de-pruebas.md`](https://github.com/simonmartinezunisabana/TYVS-Taller_Pruebas_Integracion/blob/master/matriz-de-pruebas.md), en la raíz del repositorio. Cubre ~35 casos distribuidos entre H2, Mock, Fake, Testcontainers, Sistema (HTTP) y Pact.

Dos notas importantes documentadas ahí:
- Las filas redundantes entre H2/Fake/Mock para los mismos casos de negocio (menor de edad, edad imposible, fallecido, id inválido) son deliberadas: cada técnica responde una pregunta distinta (ver [Tipos de pruebas](Tipos-de-pruebas) y [Pruebas con Mockito](Pruebas-con-Mockito)).
- Los tres casos de Pact solo verifican la *forma* del contrato (código HTTP + cuerpo), no la regla de negocio en sí, que ya está cubierta en otros niveles.

## Defectos encontrados

Documentados en detalle en [`defectos.md`](https://github.com/simonmartinezunisabana/TYVS-Taller_Pruebas_Integracion/blob/master/defectos.md), en la raíz del repositorio:

1. **`DUPLICATED` devolvía `200 OK` en vez de `409 Conflict`** — corregido; ver [Pruebas de Sistema](Pruebas-de-Sistema) para el detalle técnico del cambio en cadena (controlador, cliente HTTP, contrato Pact).
2. **Nombre vacío no era rechazado** — el endpoint aceptaba `name=""` sin validación; corregido añadiendo `@NotBlank` + `@Valid`, respondiendo `422 Unprocessable Entity`.
3. **Ruptura de contrato simulada** (`id` → `documento`) — demostración deliberada de que Pact detecta incompatibilidades entre consumidor y proveedor; revertida tras confirmar la detección. Ver [Contract testing con Pact](Contract-Testing-Pact).

## Cobertura de código (JaCoCo)

El `pom.xml` fue extendido para fusionar los reportes de cobertura de pruebas unitarias (Surefire) e integración/sistema (Failsafe), que JaCoCo genera por separado por defecto:

| Reporte | Qué mide | Resultado |
|---|---|---|
| `target/site/jacoco/index.html` | Solo pruebas unitarias | 46% |
| `target/site/jacoco-it/index.html` | Solo integración/sistema | 75% |
| `target/site/jacoco-merged/index.html` | **Cobertura global real** (fusión de ambos `.exec`) | **92% líneas / 73% ramas** |

![Cobertura solo unitarias — 46%](imagenes/jacoco-unitarias-46.png)
![Cobertura solo integración/sistema — 75%](imagenes/jacoco-integracion-75.png)
![Cobertura global fusionada — 92%](imagenes/jacoco-merged-92.png)

El 92% global supera cómodamente el 80% exigido por la rúbrica. A nivel de paquete, todos los paquetes relevantes (`application`, `delivery`) superan el umbral del 70% exigido; los dos paquetes con menor cobertura son casos esperados y de bajo riesgo:
- `domain.model.rq` (67%) — DTOs de request, en su mayoría getters/setters triviales.
- La clase principal `Application`/`main` (37%) — el método `main()` de arranque de Spring Boot, que no aporta lógica de negocio propia y normalmente no se prueba directamente.

Ninguno de los dos afecta el cumplimiento del umbral global ni el de los paquetes con lógica de negocio real.
