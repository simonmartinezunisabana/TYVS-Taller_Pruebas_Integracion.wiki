# Contract testing con Pact

El "reto adicional" del taller consiste en verificar la compatibilidad entre dos servicios —`registraduria` (proveedor) y `certificados` (consumidor)— **sin necesidad de levantar ambos a la vez**. Esto se logra con contract testing dirigido por el consumidor (*consumer-driven contract testing*), usando Pact.

## Cómo funciona

1. **El consumidor** (`certificados`) declara, en una prueba propia, qué espera recibir del proveedor para cada escenario: qué request enviará y qué response espera de vuelta. Pact genera con eso un archivo de **contrato** (el "pacto"), en formato JSON.
2. **El proveedor** (`registraduria`) verifica, en su propia prueba y en su propio pipeline, que sigue cumpliendo ese contrato — sin necesidad de que el consumidor esté corriendo.

Nunca es necesario levantar los dos servicios al mismo tiempo para validar esta relación.

## `CertificadoServicePactTest` (lado consumidor)

Define 3 interacciones contra un `MockServer` (provisto por Pact), una por cada escenario de negocio relevante para `certificados`:

- **`votanteValido`** (id 900) — dado que el votante existe y es válido, `certificados` espera `200`/`VALID` y emite el certificado.
- **`votanteDuplicado`** (id 901) — dado que el id ya está registrado, `certificados` espera **`409`**/`DUPLICATED` y no emite certificado. *(Este código cambió de 200 a 409 durante el taller — ver el defecto correspondiente en [Resultados](Resultados)).*
- **`votanteMenorDeEdad`** (id 902) — dado un `@State("no hay ningun votante registrado con id 902")`, `certificados` espera `200`/`UNDERAGE` y tampoco emite certificado.

## `RegistraduriaProviderPactIT` (lado proveedor)

Verifica, contra el pacto generado por el consumidor, que el proveedor real efectivamente responde lo que el contrato dice. Cada interacción del consumidor tiene un método `@State` correspondiente en el proveedor que prepara los datos necesarios — por ejemplo:

```java
@State("no hay ningun votante registrado con id 902")
void sinVotante902() {
    repo.deleteAll();
}
```

## Demostración de ruptura de contrato

Para verificar que Pact realmente detecta incompatibilidades (y no solo pasa en verde por costumbre), se hizo un experimento deliberado: se cambió el nombre del campo JSON `"id"` a `"documento"` tanto en la interacción de Pact como en el cliente HTTP real (`RegistraduriaClient`), simulando que alguien renombra un campo sin coordinar el cambio entre servicios.

Resultado: las 3 verificaciones del proveedor (`RegistraduriaProviderPactIT.verificarPacto`) fallaron con mensajes del tipo `Expected body 'X' to match 'INVALID'` — Pact detectó exactamente la incompatibilidad esperada. El cambio se revirtió después de la demostración; queda documentado como "Defecto 03 (simulado)" en `defectos.md`.

## Por qué esto no escala con una carpeta local de pactos

En este taller, el pacto generado por el consumidor se guarda localmente en `target/pacts/` y el proveedor lo lee del mismo sistema de archivos, porque ambos "servicios" viven en el mismo repositorio. En un escenario real, donde el consumidor y el proveedor están en repositorios y pipelines de CI/CD separados, esto no es viable: el proveedor no tiene acceso al `target/pacts/` del pipeline del consumidor.

La solución estándar de la industria es un **Pact Broker**: un servicio centralizado donde el consumidor publica cada pacto que genera, y el proveedor lo descarga desde ahí para verificarlo. El Broker además habilita el concepto de **"can-i-deploy"**: antes de desplegar una nueva versión de cualquiera de los dos servicios, se le pregunta al Broker si esa versión es compatible con todas las versiones del otro servicio actualmente desplegadas en cada ambiente — evitando desplegar un cambio que rompería el contrato en producción, sin tener que coordinar manualmente los releases de ambos equipos.
