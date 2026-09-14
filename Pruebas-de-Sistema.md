# Pruebas de Sistema (HTTP)

Ubicadas en `RegistryControllerIT.java`, prueban la aplicación como **caja negra**: hacen peticiones HTTP reales contra el endpoint `POST /register` y verifican la respuesta (código de estado + cuerpo), sin conocer ni depender de las clases internas del caso de uso.

## Códigos de estado HTTP usados y por qué

| Código | Cuándo se usa | Razonamiento |
|---|---|---|
| `200 OK` | Resultados de negocio válidos según la regla, incluyendo rechazos "esperados" del dominio (`UNDERAGE`, `DEAD`, `INVALID_AGE`) | La petición fue bien formada y procesada correctamente; el hecho de que el negocio decida no registrar a alguien no es un error HTTP |
| `400 Bad Request` | JSON mal formado, o un campo con un tipo de dato incorrecto (`"age":"treinta"`), o un valor de enum inválido (`gender="X"`) | La petición en sí es inválida — el servidor no puede ni interpretarla |
| `409 Conflict` | Un id que ya fue registrado antes (`DUPLICATED`) | Es un conflicto con el estado actual del recurso, no un error del cliente ni una regla de negocio "silenciosa" — semánticamente más correcto que devolver `200` |
| `422 Unprocessable Entity` | La petición está bien formada pero es semánticamente inválida (`name=""`) | Bean Validation (`@Valid`) detecta el problema antes de llegar al caso de uso |

## El defecto DUPLICATED (200 → 409)

Originalmente, un id duplicado devolvía `200 OK` con cuerpo `DUPLICATED` — indistinguible, a nivel de código HTTP, de un registro válido. Se decidió corregirlo a `409 Conflict`, lo que implicó cambios en cadena:

1. `RegistryController.register(...)` cambió su firma de `String` a `ResponseEntity<String>`, calculando el status según el resultado:
   ```java
   HttpStatus status = (r == RegisterResult.DUPLICATED) ? HttpStatus.CONFLICT : HttpStatus.OK;
   return ResponseEntity.status(status).body(r.name());
   ```
2. El cliente HTTP del otro servicio (`RegistraduriaClient`, ver [Contract testing con Pact](Contract-Testing-Pact)) usa `RestTemplate`, que **lanza una excepción** en cualquier respuesta 4xx/5xx por defecto — antes del cambio, un 409 habría roto silenciosamente ese cliente. Se añadió manejo explícito:
   ```java
   try {
       return rest.postForEntity(url, request, String.class).getBody();
   } catch (HttpStatusCodeException ex) {
       return ex.getResponseBodyAsString();
   }
   ```
3. El contrato de Pact (`votanteDuplicado`) se actualizó de `.status(200)` a `.status(409)` para reflejar el nuevo comportamiento acordado entre consumidor y proveedor.

## Validación de entrada con Bean Validation

Se añadió `@NotBlank` al campo `name` de `PersonDTO`, y `@Valid` en la firma del controlador, para que Spring rechace nombres vacíos **antes** de que la petición llegue al caso de uso:

```java
@NotBlank(message = "name no puede estar vacio")
private String name;
```

Un nuevo manejador de excepciones traduce el fallo de validación a una respuesta clara:

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<String> handleValidation(MethodArgumentNotValidException ex) {
    return ResponseEntity.unprocessableEntity().body("VALIDATION_ERROR");
}
```

## Casos cubiertos en `RegistryControllerIT`

9 pruebas en total: registro válido, duplicado (409), menor de edad, fallecido, edad fuera de rango biológico, género inválido (400), JSON mal formado (400), tipo de dato incorrecto en `age` (400), y nombre vacío (422). Ver la lista completa con nombres exactos de método en la matriz de pruebas ([Resultados](Resultados)).
