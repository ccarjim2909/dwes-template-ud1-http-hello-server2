# Práctica cooperativa UD1 — HTTP y Hello Server

Repositorio del equipo para la práctica cooperativa de Desarrollo Web en Entorno Servidor (UD1).
Enlace al [enunciado y criterios de evaluación](https://github.com/IES-Rafael-Alberti/dwes/blob/main/ud01-introduccion-entorno-servidor/03-ejercicios/03-practica-cooperativa-2026/README.md).

## 1. Equipo y reparto de responsabilidades

- **Equipo:** [Nombre o identificador de vuestro equipo]

| Integrante | Usuario GitHub | Slice o responsabilidad |
|---|---|---|
| Oscar | `@oscargarciajaen` | HTTP / traza |
| Aaron | `@aaron050223` | Endpoint y prueba TDD |
| Jesus | `@jesusgallardooo` | Seguridad o error controlado |
| Cristian | `@ccarjim2909` | Integración, documentación y apoyo |

## 2. Entorno y comprobación de la línea base

Comandos ejecutados desde la raíz del repositorio para verificar el entorno y las pruebas iniciales:

```bash
java -version
./mvnw --version
./mvnw test
```

*(En Windows se emplean `mvnw.cmd --version` y `mvnw.cmd test`)*

### Versiones y resultado comprobado
- **Java (JDK):** 
  ```bash
    openjdk version "25.0.4.1" 2026-08-18 LTS
    OpenJDK Runtime Environment Microsoft-14951867 (build 25.0.4.1+1-LTS)
    OpenJDK 64-Bit Server VM Microsoft-14951867 (build 25.0.4.1+1-LTS, mixed mode, sharing)
  ```
- **Maven Wrapper:**
  ```bash
    Apache Maven 3.9.11 (3e54c93a704957b63ee3494413a2b544fd3d825b)
    Maven home: C:\Users\UsuarioM\.m2\wrapper\dists\apache-maven-3.9.11\03d7e36a140982eea48e22c1dcac01d8862b2550b2939e09a0809bbc5182a5bc
    Java version: 25.0.4.1, vendor: Microsoft, runtime: C:\Users\UsuarioM\.jdks\ms-25.0.4.1
    Default locale: es_ES, platform encoding: UTF-8
    OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"
  ```
- **Arranque del servidor:** 
  ```bash
    `./mvnw spring-boot:run`
  ```
- **Resultado pruebas iniciales:** 
  ```bash
    [INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.734 s -- in edu.iesrafaelalberti.dwes.helloserver.HelloControllerTest
    [INFO]
    [INFO] Results:
    [INFO]
    [INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
    [INFO]
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time:  22.629 s
    [INFO] Finished at: 2026-12-03T12:33:29+01:00
    [INFO] ------------------------------------------------------------------------
  ```

## 3. Evidencias del equipo

### Slice HTTP — `@oscargarciajaen`
- **Cliente utilizado:** curl
- **Traza de petición y respuesta:**
  ```http
  GET /api/hello HTTP/1.1
  Host: localhost:8081
  Accept: */*

  HTTP/1.1 200 OK
  Content-Type: application/json
  Content-Length: 36
  Date: Wed, 09 Dec 2026 08:07:56 GMT

  {"message":"Hola desde el servidor"}
  ```
- **Explicación (método, ruta, estado, cabeceras y cuerpo):**
  - Método: `GET`
  - Ruta: `/api/hello`
  - Estado: `200 OK`
  - Cabeceras: `Content-Type: application/json`, `Content-Length: 36`
  - Cuerpo: `{"message":"Hola desde el servidor"}`
  - El controlador `HelloController` expone este endpoint devolviendo un JSON con la clave `message`.

### Slice Endpoint y TDD (`GET /api/info`) — `@aaron050223`
- **Contrato acordado:** `{"name":"Hello Server","version":"1.0.0","status":"UP"}`
- **Paso rojo (test antes de implementar la ruta):**
  ```text
  [ERROR] HelloControllerTest.servesInfo:38 Status expected:<200> but was:<404>
  [ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0
  [INFO] BUILD FAILURE
  ```
  El test `servesInfo` se escribió antes que el endpoint; como la ruta no existía, Spring respondía `404 Not Found`.
- **Paso verde (tras implementar la ruta con el JSON acordado):**
  ```text
  [INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
  [INFO] BUILD SUCCESS
  ```
- **Comprobación desde cliente REST (`curl`):**
  ```http
  GET /api/info HTTP/1.1
  Host: localhost:8081
  Accept: */*

  HTTP/1.1 200
  Content-Type: application/json
  Content-Length: 55

  {"name":"Hello Server","version":"1.0.0","status":"UP"}
  ```
  Arranque usado: `./mvnw spring-boot:run -Dspring-boot.run.arguments=--server.port=8081`

### Slice Seguridad / Error controlado — `@jesusgallardooo`
- **Cliente utilizado:** curl
- **Prueba de ruta inexistente o error controlado:**
  ```http
  GET /api/ruta-inexistente HTTP/1.1
  Host: localhost:8081
  Accept: */*

  HTTP/1.1 404 
  Content-Type: application/json
  Transfer-Encoding: chunked
  Date: Wed, 09 Dec 2026 16:29:53 GMT

  {"timestamp":"2026-12-09T16:29:52.984Z","status":404,"error":"Not Found","path":"/api/ruta-inexistente"}
  ```
- **Explicación (método, ruta, estado, cabeceras y cuerpo):**
  - Método: `GET`
  - Ruta: `/api/ruta-inexistente` (ruta no registrada en el servidor)
  - Estado: `404 Not Found`
  - Cabeceras: `Content-Type: application/json`, `Transfer-Encoding: chunked`
  - Cuerpo: JSON con `timestamp`, `status`, `error` y `path`
- **Medida de seguridad HTTP justificada:**
  - Ante una ruta inexistente el servidor responde con un error controlado en JSON que solo incluye datos genéricos (`status`, `error` y `path`), sin traza de pila, nombres de clases internas, versiones del framework ni rutas del código fuente.
  - Esto evita la fuga de información (information disclosure) que podría ayudar a un atacante a descubrir la estructura interna de la aplicación, y unifica el formato de respuesta de error.
  - Nota de alcance: en esta práctica de UD1 no se implementan autenticación, roles ni una API REST completa.

## 4. Organización en Git y entrega

- **Issue de entrega (checklist):** [Pegar enlace al Issue de Entrega UD1](https://github.com/ccarjim2909/dwes-template-ud1-http-hello-server2/issues/1)
- **Colección / instrucciones cliente HTTP:** [Enlace o ruta en el repositorio si aplica](https://github.com/ccarjim2909/dwes-template-ud1-http-hello-server2)

## 5. Entregas y defensa

- README del equipo actualizado con integrantes, slices, comandos y resultado
  de las pruebas.
- Issue de entrega con enlaces y checklist completado.
- Traza HTTP y cualquier colección/instrucción de cliente necesaria.
- Cada integrante entrega **individualmente en Moodle el enlace al mismo
  repositorio** y puede explicar su slice en la defensa de grupo.
- Aplicar la política de IA indicada en la tarea y las normas de UD1; no usar
  IA generativa para resolver o redactar esta actividad.

## Alcance del starter

Incluye Spring Boot 4.0.5, JDK 25, Maven Wrapper, un controlador mínimo con HTML, JSON y `/health`, y el endpoint `/api/info` desarrollado mediante TDD. CRUD, persistencia, OpenAPI y autenticación completa quedan fuera de este ejercicio de UD1.
