# Preparación express para la defensa de la Entrega #3

Esta guía está diseñada para estudiar en pocas horas. Primero explica los conceptos en lenguaje sencillo; después
incluye una demostración, preguntas probables y respuestas cortas.

No hay que memorizar párrafos completos. Hay que entender el recorrido:

```text
Postman o Swagger
    → Controller
    → DTO
    → Service
    → Repository
    → PostgreSQL
    → DTO de respuesta
```

---

## 1. Resumen oral de 60 segundos

> “La API administra ubicaciones, eventos, asistentes, registros, usuarios y administradores. Spring Boot atiende
> las peticiones HTTP, los DTO transportan datos validados, los servicios contienen las reglas de negocio y los
> repositorios acceden a PostgreSQL. Las relaciones principales son ubicación-evento, evento-asistente mediante
> registro, y persona-usuario. El cupo no se almacena: se calcula con la capacidad menos los registros activos.
> La base usa un índice único parcial para impedir registros activos duplicados. El proyecto tiene 58 pruebas JUnit,
> 32 operaciones documentadas en Swagger y una colección Postman con 51 peticiones y 82 aserciones. Docker empaqueta
> la aplicación y Kubernetes la ejecuta con una imagen local. act automatiza pruebas, construcción, despliegue y
> pruebas rápidas.”

---

## 2. Arquitectura por capas

| Capa | Responsabilidad | Ejemplo |
| :--- | :--- | :--- |
| Controller | Recibe HTTP, valida el DTO y devuelve estado/JSON | `RegistroController` |
| Service | Aplica reglas y transacciones | `RegistroService` |
| Repository | Consulta y guarda mediante Spring Data JPA | `RegistroRepository` |
| Model | Entidades persistentes | `Evento`, `Registro` |
| DTO | Contrato de entrada/salida | `EventoRequestDTO` |
| Mapper | Convierte entidad ↔ DTO | `EventoMapper` |
| Exception | Convierte excepciones en respuestas uniformes | `GlobalExceptionHandler` |

### Explicación sencilla

El controlador es la puerta. No debería tener lógica compleja. El servicio es el cerebro que decide si una
operación es válida. El repositorio es quien habla con la base. Los DTO evitan exponer directamente las entidades
de JPA.

### Qué responder si preguntan por DTO

> “Los DTO separan el contrato HTTP del modelo de persistencia. Solo aceptamos los campos necesarios y aplicamos
> validaciones sin exponer relaciones internas ni datos sensibles como `passwordHash`.”

### Qué responder si preguntan por Lombok

> “Lombok genera getters, setters, constructores y builders. Reduce código repetitivo; las reglas siguen escritas
> explícitamente en los servicios.”

---

## 3. Modelo de datos y relaciones

| Relación | Implementación |
| :--- | :--- |
| Ubicación 1:N Evento | `evento.ubicacion_id` |
| Evento N:M Asistente | Tabla intermedia `registro` |
| Persona 1:0..1 Usuario | `persona.usuario_id` único |
| Administrador y Asistente | Herencia JOINED desde Persona |

### Reglas más importantes

1. `cuposDisponibles = capacidadMaxima - registrosActivos`.
2. Un asistente no puede tener dos registros activos en el mismo evento.
3. Solo se registra en eventos publicados y futuros.
4. Cancelar un registro lo pasa a `CANCELADO` y libera cupo.
5. No se eliminan entidades que tengan relaciones activas incompatibles.
6. Un usuario vinculado debe tener el rol correcto y no se elimina mientras tenga perfil.

### Índice único parcial

```sql
CREATE UNIQUE INDEX uq_registro_activo
ON registro (evento_id, asistente_id)
WHERE estado = 'ACTIVO';
```

La condición `WHERE` es clave: impide duplicados activos, pero permite reinscribirse después de cancelar.

### Bloqueo para evitar sobrecupo

`EventoRepository.buscarParaRegistro` usa `PESSIMISTIC_WRITE`. La transacción bloquea la fila del evento mientras
cuenta inscritos y crea el registro. Así dos peticiones simultáneas no pueden leer el mismo cupo y exceder la
capacidad.

### Respuesta corta

> “El servicio bloquea el evento, cuenta registros activos, verifica estado, fecha, duplicado y cupo, y recién
> entonces guarda dentro de una transacción.”

---

## 4. Manejo central de errores

`GlobalExceptionHandler` usa `@RestControllerAdvice` y devuelve `ErrorResponse`.

| Código | Significado |
| :---: | :--- |
| 400 | Validación, JSON inválido o rol incompatible |
| 404 | Recurso inexistente |
| 405 | Método HTTP no permitido |
| 409 | Duplicado o regla de negocio |
| 415 | Tipo de contenido incorrecto |
| 500 | Error inesperado |

El detalle técnico del error 500 se registra en el servidor, pero no se envía al cliente.

### Frase clave

> “El controlador no construye errores por su cuenta; las excepciones viajan a un manejador global para que toda la
> API responda con la misma estructura.”

---

## 5. Testing explicado desde cero

### JUnit

JUnit encuentra y ejecuta métodos marcados con `@Test`. Una prueba prepara datos, ejecuta una acción y compara el
resultado con `assertThat`.

### Mockito

Mockito crea repositorios falsos. Así una prueba de negocio no necesita PostgreSQL.

Ejemplo mental de `RegistroServiceTest`:

```text
evento tiene capacidad 3
existen 2 registros activos
asistente no está duplicado
→ registrar debe crear un registro
→ deben quedar 0 cupos
```

No se prueba el repositorio real: se configura `when(...)` para indicar qué debe devolver.

### AssertJ

AssertJ ofrece comparaciones legibles:

```java
assertThat(respuesta.getCuposDisponibles()).isZero();
```

### MockMvc

MockMvc simula una petición HTTP sin iniciar Tomcat. Se usa en `ApiErrorHandlingTest` para comprobar estados y el
JSON de error.

### Postman y Newman

Postman ejecuta la API completa con PostgreSQL y datos reales. Newman hace lo mismo desde consola.

### Diferencia importante

- Una prueba unitaria aísla una regla.
- Una prueba HTTP verifica el contrato del controlador.
- Postman verifica el flujo completo entre capas y base de datos.

### Qué significa “58 pruebas en verde”

Significa que los 58 casos definidos terminaron sin errores. No significa que cada línea del proyecto tenga 100 %
de cobertura. La rúbrica evalúa que las pruebas funcionen y cubran las reglas importantes.

### Ejecutar todo

```bash
mvn clean verify
```

### Ejecutar una sola suite

```bash
mvn -Dtest=RegistroServiceTest test
mvn -Dtest=ApiErrorHandlingTest test
```

### Distribución

| Pruebas | Cantidad |
| :--- | ---: |
| Reglas de Registro | 13 |
| Ubicación | 9 |
| Evento | 9 |
| Manejo HTTP de errores | 8 |
| Asistente | 7 |
| Usuario | 6 |
| Administrador | 6 |

---

## 6. Swagger y OpenAPI

OpenAPI es el contrato que describe rutas, métodos, parámetros, cuerpos y respuestas. Swagger UI lo muestra de forma
interactiva.

```text
http://localhost:8080/swagger-ui/index.html
http://localhost:8080/v3/api-docs
```

La API tiene 32 operaciones.

### Qué decir

> “Swagger no reemplaza las pruebas: documenta el contrato. Postman demuestra que los endpoints funcionan.”

---

## 7. Docker explicado desde cero

| Concepto | Significado |
| :--- | :--- |
| Dockerfile | Receta para construir la imagen |
| Imagen | Paquete con aplicación y dependencias |
| Contenedor | Instancia en ejecución de una imagen |
| Etiqueta | Nombre de la versión de una imagen |

Ejemplo:

```text
eventos-api:e3-ab98b56
```

- `eventos-api`: repositorio o nombre de imagen.
- `e3-ab98b56`: etiqueta de esta compilación.
- `ab98b56`: commit de Git relacionado.

El Dockerfile usa dos etapas:

1. Maven + JDK compilan y generan `eventos-api.jar`.
2. El runtime de Java recibe únicamente el JAR.

Esto reduce la imagen final y evita incluir Maven. La aplicación se ejecuta como UID/GID `10001`, no como root.

También tiene un `HEALTHCHECK` que consulta:

```text
/actuator/health
```

---

## 8. Kubernetes explicado desde cero

| Objeto | Función sencilla |
| :--- | :--- |
| Namespace | Carpeta lógica del proyecto |
| Pod | Proceso donde corre un contenedor |
| Deployment | Mantiene la cantidad deseada de Pods |
| Service | Dirección estable para acceder al Pod |
| NodePort | Expone el Service en un puerto del nodo |
| ConfigMap | Configuración no secreta |
| Secret | Credenciales |
| Probe | Comprobación de salud |
| Rollout | Proceso de actualización |

### Recursos del proyecto

- Namespace: `eventos`.
- Pod: ejecuta la API en el puerto `8080`.
- Deployment: mantiene una réplica.
- Service: `NodePort 30080`.
- ConfigMap: `DB_URL`.
- Secret: `DB_USER` y `DB_PASSWORD`.
- Readiness, liveness y startup probes.

### `imagePullPolicy: Never`

Indica que Kubernetes no busque la imagen en internet. Debe existir localmente en Docker Desktop.

Si falta, aparece `ErrImageNeverPull`.

### PostgreSQL

Continúa en Docker Compose. El Pod alcanza el host mediante:

```text
host.docker.internal:5432
```

### Explicación oral

> “Kubernetes no construye imágenes. El pipeline construye la imagen local, luego el Deployment crea un Pod que
> usa esa imagen. El Service ofrece una dirección estable y NodePort permite consultarla desde localhost.”

### Comandos de comprobación

```bash
kubectl -n eventos get pods,deploy,svc
kubectl -n eventos get deployment eventos-api \
  -o jsonpath='{.spec.template.spec.containers[0].image}{" "}{.spec.template.spec.containers[0].imagePullPolicy}{"\n"}'
curl http://localhost:30080/actuator/health
```

Resultado esperado:

```text
eventos-api-... 1/1 Running
eventos-api:e3-ab98b56 Never
{"status":"UP"}
```

---

## 9. CI/CD y act explicados desde cero

CI significa integración continua: compilar y probar automáticamente.

CD significa entrega o despliegue continuo: construir el artefacto y actualizar el entorno automáticamente.

`act` ejecuta localmente el workflow de GitHub Actions. El proyecto tiene dos jobs:

1. `verify`: `mvn clean verify`.
2. `deploy-local`:
   - inicia PostgreSQL;
   - construye la imagen;
   - usa `KUBECONFIG_B64`;
   - aplica manifiestos;
   - actualiza la imagen del Deployment;
   - espera rollout;
   - ejecuta smoke tests.

### Kubeconfig

Es el archivo que permite autenticarse ante el clúster. Se copia a `.kube-local/config`, que está ignorado por Git.

### Qué decir

> “El pipeline toma el commit actual, genera una etiqueta, construye la imagen, actualiza Kubernetes y comprueba
> salud, Swagger y la API. Eso evita un despliegue manual.”

---

## 10. Demo recomendada de 8 minutos

### Minuto 0: repositorio

```bash
git switch main
git pull --ff-only origin main
git log -1 --oneline
```

Explicar la integración por ramas y pull requests.

### Minuto 1: pruebas

```bash
mvn clean verify
```

Mostrar 58 pruebas.

### Minuto 2: base de datos

```bash
docker compose ps
```

Mostrar `eventos-db healthy`.

### Minuto 3: Swagger

Abrir:

```text
http://localhost:8080/swagger-ui/index.html
```

Mostrar entidades y una operación.

### Minuto 4: Postman

Ejecutar la colección y mostrar 51/82.

### Minuto 5: Docker Desktop

Mostrar en **Images**:

```text
eventos-api:e3-ab98b56
```

### Minuto 6: Kubernetes

```bash
kubectl -n eventos get pods,deploy,svc
curl http://localhost:30080/actuator/health
```

### Minuto 7: act

Mostrar el resultado del último pipeline o ejecutarlo:

```bash
./scripts/run-act.sh
```

### Minuto 8: GitHub

Mostrar PR #6 a #11, revisiones y Contributors.

---

## 11. Preguntas probables y respuestas

### ¿Por qué Spring Boot?

Porque integra servidor web, validación, JPA, configuración y pruebas, reduciendo infraestructura manual.

### ¿Por qué PostgreSQL?

Necesitamos relaciones, restricciones, transacciones y un índice único parcial.

### ¿Por qué cupo no es una columna?

Es un valor derivado. Guardarlo obligaría a sincronizarlo con altas, cancelaciones y borrados.

### ¿Cómo evitan sobrecupo concurrente?

Con una transacción y un bloqueo pesimista sobre la fila del evento.

### ¿Qué evita duplicar una inscripción activa?

La regla del servicio y el índice único parcial en PostgreSQL.

### ¿Se puede volver a inscribir después de cancelar?

Sí, porque el índice solo aplica a registros `ACTIVO`.

### ¿Por qué existe Registro?

Resuelve la relación N:M entre eventos y asistentes y conserva estado y fechas.

### ¿Por qué Persona no tiene controller?

Persona es abstracta. Se administran sus especializaciones Administrador y Asistente.

### ¿Por qué no se devuelve `passwordHash`?

Porque UsuarioResponseDTO no contiene ese campo y la entrada usa `WRITE_ONLY`.

### ¿Qué algoritmo protege contraseñas?

BCrypt mediante `PasswordEncoder`.

### ¿Qué es Mockito?

Una herramienta para reemplazar dependencias reales por objetos simulados y probar lógica aislada.

### ¿Qué diferencia JUnit, Mockito y MockMvc?

JUnit ejecuta tests; Mockito simula dependencias; MockMvc simula HTTP.

### ¿Por qué hay pruebas de servicio y de controlador?

Las primeras verifican reglas; las segundas verifican códigos HTTP y formato de errores.

### ¿Por qué Postman si ya hay JUnit?

Porque valida el sistema completo con Spring, PostgreSQL y relaciones reales.

### ¿Qué demuestra Swagger?

El contrato OpenAPI documentado. No demuestra por sí solo que el negocio funcione.

### ¿Qué hace Docker?

Empaqueta aplicación y runtime en una imagen reproducible.

### ¿Por qué usuario no-root?

Reduce privilegios si el contenedor se ve comprometido.

### ¿Qué diferencia Deployment y Pod?

Pod ejecuta; Deployment garantiza que exista la cantidad deseada.

### ¿Qué es Service?

Una dirección estable aunque cambie la IP del Pod.

### ¿Qué es NodePort 30080?

Puerto del nodo que permite acceder al Service y a la API.

### ¿Qué significa `imagePullPolicy: Never`?

Usar obligatoriamente una imagen local, sin descargarla de un registro.

### ¿Qué pasa si la imagen no existe?

El Pod falla con `ErrImageNeverPull`; hay que construir una con la etiqueta correcta.

### ¿Qué hace act?

Ejecuta localmente el workflow de GitHub Actions.

### ¿Qué pasa si fallan las pruebas?

El job `verify` falla y el despliegue no comienza porque depende de él.

### ¿Cómo se actualiza Kubernetes?

`kubectl set image` cambia la etiqueta y Kubernetes hace un rollout.

### ¿Cómo comprueban que terminó?

Con `kubectl rollout status` y probes.

### ¿Dónde está el Kubeconfig?

En `.kube-local/config`; está ignorado y el workflow lo recibe como secreto.

### ¿Dónde están las credenciales?

En un Secret de Kubernetes, no en el repositorio.

### ¿Cómo demuestran colaboración?

Con ramas individuales, commits, PR #6 a #11, revisores y Contributors.

---

## 12. Plan si algo falla durante la demo

| Falla | Qué hacer |
| :--- | :--- |
| PostgreSQL | Ejecutar `docker compose up -d postgres` |
| API local | Usar `java -jar target/eventos-api.jar` |
| Swagger no abre | Revisar `/actuator/health` y puerto 8080 |
| Kubernetes no responde | Revisar Pod y Service con `kubectl -n eventos get all` |
| Imagen ausente | Ejecutar act o construir la etiqueta correspondiente |
| Postman modifica datos | Reiniciar volumen si hay autorización del equipo |
| act falla por Kubeconfig | Revisar `.kube-local/config` y contexto `docker-desktop` |

Mantener capturas previas de pruebas, pipeline, Postman y Kubernetes como respaldo.

---

## 13. Cómo estudiar esta noche

### Ronda 1: 25 minutos

Leer secciones 1 a 5 y explicar en voz alta el flujo Controller-Service-Repository.

### Ronda 2: 25 minutos

Leer secciones 6 a 9 y explicar Docker, Pod, Service y `act` sin mirar.

### Ronda 3: 20 minutos

Responder las preguntas sin leer y regresar solo a las falladas.

### Ronda 4: 15 minutos

Ejecutar el flujo local o ver las capturas de respaldo.

### Regla de oro

Si no recuerdas un detalle, explicar el propósito:

> “Esa parte la resolvimos con [herramienta] para garantizar [objetivo], y puede verificarse con [comando].”
