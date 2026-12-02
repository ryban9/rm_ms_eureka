# Discovery Server · R&M Detalles

Servidor de registro y descubrimiento de microservicios mediante Eureka. El Gateway y los servicios clientes registran aquí sus instancias para encontrarse por nombre, por ejemplo `catalogo-service` o `ventas-service`.

No almacena información del negocio ni se conecta a Supabase. Las solicitudes de Angular se envían al API Gateway; Eureka no sustituye al Gateway ni a los microservicios.

## Tecnologías y requisitos

Versiones declaradas en `pom.xml`:

| Elemento | Versión |
| --- | --- |
| Java | 21 |
| Spring Boot | 4.1.2 |
| Spring Cloud | 2025.1.5 |
| Construcción | Maven |

Se necesita un JDK 21 y Maven instalado: este proyecto no incluye Maven Wrapper. Comprueba que Maven también utiliza Java 21 con `mvn -version`; configurar solamente el SDK del IDE no cambia necesariamente el Java de Maven.

## Configuración

Archivo principal: `src/main/resources/application.yml`.

| Variable de entorno | Valor predeterminado | Uso |
| --- | --- | --- |
| `PORT` | `8761` | Puerto HTTP del servidor |

El nombre de la aplicación es `discovery-server`. Funciona como servidor independiente:

- `register-with-eureka: false`: no se registra a sí mismo como cliente.
- `fetch-registry: false`: no consulta otro registro Eureka.
- `enable-self-preservation: true`: conserva el mecanismo de autopreservación configurado.

No requiere `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` ni claves de Supabase. Tampoco tiene un pool de conexiones de base de datos. Actualmente no se declara un límite HTTP explícito en `application.yml`.

## Iniciar en desarrollo

Desde la raíz de este proyecto:

```powershell
java -version
mvn -version
mvn spring-boot:run
```

Para cambiar el puerto en la sesión actual de PowerShell:

```powershell
$env:PORT = '8761'
mvn spring-boot:run
```

En IntelliJ, configura el JDK 21 y ejecuta `ec.rmdetalles.discovery.DiscoveryServerApplication`.

Para detener un proceso iniciado en la terminal, usa `Ctrl+C`. En IntelliJ, usa Stop en su configuración de ejecución.

## Empaquetar y ejecutar el JAR

```powershell
mvn clean package
java -jar target/discovery-server-0.0.1-SNAPSHOT.jar
```

Estos comandos son instrucciones para ejecución manual; añadir este README no los ejecuta.

## Consultar el servidor

Con el puerto predeterminado:

| Dirección | Función |
| --- | --- |
| <http://localhost:8761/> | Panel de Eureka e instancias registradas |
| <http://localhost:8761/eureka/> | URL base del registro para los clientes |
| <http://localhost:8761/actuator/health> | Estado de salud |
| <http://localhost:8761/actuator/health/readiness> | Sonda de disponibilidad |
| <http://localhost:8761/actuator/health/liveness> | Sonda de actividad |
| <http://localhost:8761/actuator/info> | Información expuesta por Actuator; puede estar vacía |

El panel puede no mostrar aplicaciones hasta que arranquen los clientes y completen su registro.

## Conectar Gateway y microservicios

Los proyectos clientes de este sistema leen `EUREKA_SERVER_URL`. Configúrala en **cada cliente**, no en este servidor independiente:

```text
EUREKA_SERVER_URL=http://localhost:8761/eureka/
```

El Gateway usa rutas como `lb://catalogo-service`; el nombre debe coincidir con `spring.application.name` del servicio registrado.

Orden sugerido de arranque local:

1. `discovery-server`.
2. Microservicios del negocio.
3. `api-gateway-service`.
4. Frontend Angular.

## Despliegue

- En contenedores o servidores distintos, `localhost` apunta al propio entorno de cada proceso. Usa una dirección de Eureka accesible desde todos los clientes, como `http://discovery-server:8761/eureka/` si ese es el nombre del servicio en la red de Docker.
- Las direcciones y puertos anunciados por los microservicios deben ser accesibles desde el Gateway. Registrarse correctamente no garantiza por sí solo que una instancia sea alcanzable.
- Este proyecto no incluye una configuración de autenticación para proteger el registro. Mantén Eureka en una red privada y no expongas su panel o registro a Internet sin protección.
- Este proyecto contiene una sola instancia independiente de Eureka; no configura réplicas ni alta disponibilidad.
- El registro es independiente de los datos comerciales. Reiniciar Eureka no elimina ventas, clientes o inventario; los clientes deben restablecer su registro.

## Problemas frecuentes

| Problema | Qué revisar |
| --- | --- |
| `release version 21 not supported` | El JDK que muestra `mvn -version` debe ser 21 |
| Puerto ocupado | Detener la instancia anterior o cambiar `PORT` y actualizar las URL de los clientes |
| Panel sin servicios | Clientes en ejecución, `EUREKA_SERVER_URL`, conectividad y logs de registro |
| Gateway devuelve 503 | Nombre del servicio, instancia registrada y accesibilidad de su dirección/puerto |
| Aviso de autopreservación | Revisar pérdida de latidos, conectividad y reinicios antes de alterar la configuración |

## Git

El `.gitignore` excluye `target/`, configuración del IDE, variables locales, logs y diagnósticos. Versiona el código, `pom.xml`, la configuración sin secretos, este README y el propio `.gitignore`.

Un `.gitignore` no retira archivos que ya estuvieran versionados. Antes de publicar, revisa `git status` y `git ls-files`.
