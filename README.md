# Arquitectura de microservicios con Spring Boot y Spring Cloud

Proyecto de aprendizaje para explorar la comunicación entre microservicios con Spring Boot 3, Spring Cloud Gateway y descubrimiento de servicios mediante Eureka.

## Estructura del proyecto

| Módulo | Función | Java | Spring Boot | Spring Cloud | Puerto |
| --- | --- | --- | --- | --- | --- |
| `msvc-gateway-server` | API Gateway y cliente de Eureka | 21 | 3.3.2 | 2023.0.3 | 8090 |
| `msvc-items` | Servicio de ítems y cliente de Eureka | 21 | 3.3.1 | 2023.0.2 | 8002 |

**`msvc-gateway-server` no es un servidor Eureka.** Es un gateway que utiliza el registro de Eureka para localizar los servicios de destino.

El repositorio no incluye el servidor Eureka ni el servicio `msvc-products`. Ambos son dependencias externas para probar el flujo completo; deben estar disponibles por separado.

## Rutas del gateway

| Ruta de entrada | Servicio de destino | Filtro |
| --- | --- | --- |
| `/api/products/**` | `msvc-products` | `StripPrefix=2` |
| `/api/items/**` | `msvc-items` | `StripPrefix=2` |

El filtro elimina los dos primeros segmentos de la ruta antes de reenviar la petición. Por ejemplo, `/api/items/1` se reenvía como `/1` al servicio de ítems.

## Requisitos

- JDK 21.
- Una terminal por módulo para ejecutar los servicios en paralelo.
- Un servidor Eureka externo accesible en `http://localhost:8761/eureka` según la configuración local.
- El servicio externo `msvc-products` registrado en Eureka para las operaciones que dependen de productos.

Cada módulo incluye Maven Wrapper, por lo que no es necesario instalar Maven globalmente. La primera ejecución necesita conexión a Internet para descargar Maven y las dependencias.

## Ejecución local

1. Inicia el servidor Eureka externo y comprueba su panel en `http://localhost:8761`.
2. Inicia y registra el servicio externo `msvc-products` si vas a probar el flujo completo.
3. Desde la raíz del repositorio, inicia el servicio de ítems en una terminal:

   ```bash
   cd msvc-items
   ./mvnw spring-boot:run
   ```

4. Desde la raíz del repositorio, inicia el gateway en otra terminal:

   ```bash
   cd msvc-gateway-server
   ./mvnw spring-boot:run
   ```

En Windows, utiliza `mvnw.cmd spring-boot:run` dentro de cada carpeta de módulo.

## Comprobación

- Revisa en el panel de Eureka que los servicios se hayan registrado.
- El gateway escucha en `http://localhost:8090` y expone las rutas indicadas arriba.
- El servicio de ítems escucha en `http://localhost:8002`.
- Si una petición a través del gateway falla, comprueba los registros de los módulos, el registro de Eureka y la disponibilidad del servicio de destino. Arrancar estos dos módulos no sustituye al servidor Eureka ni al servicio de productos que faltan en este repositorio.
