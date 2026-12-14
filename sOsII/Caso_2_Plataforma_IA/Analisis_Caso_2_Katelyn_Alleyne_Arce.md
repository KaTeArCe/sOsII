# ANÁLISIS DE CASO #2
## Plataforma de Inteligencia Artificial para Inferencia de Modelos

## 1. Contexto y propósito

La Universidad Latina desea diseñar una plataforma institucional de Inteligencia Artificial que permita ejecutar y publicar diferentes tipos de modelos para ser consumidos por aplicaciones internas, cursos, proyectos de investigación y servicios universitarios.

Una plataforma de IA no consiste solamente en ejecutar un modelo. Incluye el modelo, el motor que realiza los cálculos, el servidor que expone una API, la capa de orquestación y la infraestructura de CPU, GPU, memoria, almacenamiento y red.

El caso propone iniciar con una arquitectura sencilla en un servidor y evolucionar hacia una plataforma distribuida únicamente cuando los requisitos de rendimiento, disponibilidad o escalabilidad lo justifiquen.

## 2. Objetivo del caso

Diseñar y analizar una plataforma de IA que permita publicar modelos como servicios de inferencia, considerando procesos y contenedores, uso de CPU/RAM/GPU, administración de memoria, sockets, concurrencia, colas, batching, versionado, alta disponibilidad, escalabilidad, seguridad y observabilidad.

No se requiere implementar todos los componentes. El objetivo es construir una parte representativa y analizar cómo se integraría en una arquitectura de producción.

## 3. Componentes de la plataforma

| Capa | Responsabilidad | Ejemplos del caso |
|---|---|---|
| Modelo | Representa los pesos y la arquitectura que resuelve una tarea. | LLM, embeddings, clasificador, visión, ONNX |
| Motor de inferencia | Carga los pesos y ejecuta las operaciones del modelo. | vLLM Engine, TensorRT-LLM, ONNX Runtime, PyTorch |
| Servidor de inferencia | Expone el modelo mediante una API y administra solicitudes. | Triton Inference Server, vLLM Server, SGLang |
| Orquestación | Administra réplicas, despliegues, versiones y disponibilidad. | Kubernetes, KServe, Ray Serve, Slurm |
| Infraestructura | Proporciona capacidad de cómputo y comunicación. | CPU, GPU, RAM, VRAM, almacenamiento y red |
| Observabilidad | Registra métricas, eventos y errores. | Prometheus, Grafana y logs |

## 4. Arquitectura propuesta

La siguiente arquitectura representa una propuesta de diseño, no una implementación ya ejecutada en el laboratorio.

```mermaid
flowchart TD
    A[Aplicaciones / usuarios] --> B[Gateway API / autenticación]
    B --> C[Servidor de inferencia]
    C --> D[Motor de inferencia]
    D --> E[Modelo cargado]
    E --> F[CPU / GPU / RAM / VRAM]
    G[Repositorio de modelos] --> C
    H[Orquestación: Docker / Kubernetes / KServe] -. administra .-> C
    I[Prometheus / Grafana / logs] -. monitorea .-> C
    J[Secretos / TLS / políticas de acceso] -. protege .-> B
```

### 12.1 Flujo de inferencia

1. Una aplicación envía una solicitud a la API mediante HTTP/JSON o gRPC.
2. El gateway valida la identidad, los permisos y los límites de uso.
3. El servidor de inferencia recibe la solicitud y determina qué modelo y versión utilizar.
4. El motor de inferencia ejecuta el modelo utilizando CPU o GPU y administra la memoria necesaria.
5. La respuesta se serializa y se devuelve al cliente.
6. Las métricas y los logs permiten observar latencia, errores, uso de recursos y cantidad de solicitudes.

## 5. Análisis técnico de las actividades

### 13.1 Publicación de un modelo como servicio

Se recomienda comenzar con un modelo pequeño que pueda ejecutarse con los recursos disponibles. Las opciones descritas en el caso incluyen un modelo PyTorch, un modelo ONNX, un clasificador o un modelo pequeño mediante vLLM si existe una GPU compatible.

El modelo puede ejecutarse localmente para identificar el proceso y observar su consumo de memoria. Después se publica mediante un servidor de inferencia, directamente o dentro de un contenedor, y se consume mediante `curl` o un cliente Python.

**Análisis de procesos y recursos:** el servidor de inferencia mantiene procesos o workers que reciben solicitudes. Al cargar el modelo, los pesos ocupan RAM o VRAM según el motor y la configuración. Durante la inferencia también se utilizan memoria temporal, buffers y recursos de cómputo. El consumo real depende del tamaño del modelo, precisión numérica, longitud de entradas, concurrencia y hardware.

### 13.2 Comunicación HTTP, API y gRPC

La comunicación entre aplicaciones y servidores de inferencia se puede realizar mediante HTTP o gRPC. En vLLM puede utilizarse una API compatible con OpenAI. Triton permite analizar endpoints HTTP y gRPC.

Una llamada local a una función ocurre dentro del mismo proceso y no necesita enviar los datos por la red. Una llamada remota debe serializar los datos, transmitirlos mediante sockets, recibirlos y deserializarlos. Esto introduce latencia y consumo de recursos de red, pero permite separar clientes y servidores.

HTTP suele facilitar la integración y depuración con herramientas comunes. gRPC utiliza Protocol Buffers y HTTP/2, y puede ser conveniente para comunicación eficiente entre servicios con contratos definidos. La elección depende de compatibilidad, latencia, volumen de datos y necesidades de streaming.

### 13.3 Concurrencia, planificación y batching

Cuando llegan varias solicitudes simultáneas, el servidor debe administrarlas mediante colas, workers y mecanismos de planificación. Si la llegada supera la capacidad de procesamiento, aumenta el tiempo de espera y puede ser necesario aplicar límites o backpressure.

**Dynamic batching:** agrupa varias solicitudes independientes en un lote para ejecutar el modelo de forma más eficiente. Es útil cuando el modelo y el servidor permiten combinar entradas compatibles.

**Continuous batching:** en motores de LLM, incorpora y retira secuencias activas mientras otras continúan generando tokens. Esto ayuda a aprovechar mejor la GPU cuando las solicitudes tienen duraciones diferentes.

El batching puede aumentar el throughput, aunque esperar a reunir un lote también puede elevar la latencia de una solicitud individual. Por ello se debe buscar un equilibrio entre utilización de recursos y tiempo de respuesta.

### 13.4 Prueba de concurrencia y medición

El caso propone probar con 1, 2, 5 y 10 clientes concurrentes, si el equipo lo permite. Los resultados deben registrarse en una tabla como la siguiente. Los valores quedan pendientes hasta ejecutar la prueba; no se inventan cifras.

| Concurrencia | Latencia aproximada | Solicitudes por segundo | CPU/GPU | Observaciones |
|---:|---|---|---|---|
| 1 | Pendiente de medir | Pendiente de medir | Pendiente de medir | Línea base |
| 2 | Pendiente de medir | Pendiente de medir | Pendiente de medir | Comparar con línea base |
| 5 | Pendiente de medir | Pendiente de medir | Pendiente de medir | Observar cola y throughput |
| 10 | Pendiente de medir | Pendiente de medir | Pendiente de medir | Verificar saturación y errores |

Para interpretar la prueba se deben observar latencia media y percentiles, solicitudes por segundo, errores, longitud de colas, CPU, RAM, GPU y VRAM. Un aumento de concurrencia no garantiza mayor rendimiento: si se saturan los recursos, puede aumentar la latencia y reducirse el throughput efectivo.

### 13.5 Versionado y ciclo de vida de modelos

Un repositorio de modelos puede mantener varias versiones de un mismo modelo, cada una en una carpeta independiente. El servidor de inferencia debe permitir seleccionar la versión que atiende las solicitudes.

Una actualización controlada puede cargar una versión nueva, validarla y redirigir gradualmente el tráfico. Si se detectan errores, se puede regresar a la versión anterior mediante rollback. Mantener dos versiones cargadas al mismo tiempo puede aumentar el consumo de RAM o VRAM.

Los despliegues blue/green mantienen dos entornos y cambian el tráfico de uno al otro. Los despliegues canary envían inicialmente una proporción pequeña de solicitudes a la versión nueva y aumentan el porcentaje si los resultados son satisfactorios.

### 13.6 Disponibilidad, escalabilidad y orquestación

Se pueden considerar tres niveles:

- **Standalone:** un proceso o contenedor ejecuta el servidor de inferencia en un equipo. Es la alternativa más sencilla para prototipos.
- **Múltiples instancias:** un proxy distribuye solicitudes entre varios servidores y realiza comprobaciones de salud. Requiere considerar dónde se cargan los modelos y cómo se distribuye la carga de GPU.
- **Plataforma orquestada:** Kubernetes o KServe administran despliegues, réplicas, escalamiento y versiones. Es útil cuando la complejidad y el número de servicios justifican la orquestación.

Kubernetes no es obligatorio para todo proyecto. Para un prototipo o una carga pequeña, Docker o Docker Compose pueden ser suficientes. KServe adquiere sentido cuando se requiere administrar varios modelos y despliegues de inferencia sobre Kubernetes, con capacidades de escalamiento y división de tráfico.

En ambientes HPC, Slurm puede asignar recursos y programar trabajos de entrenamiento o inferencia. Kubernetes está más orientado a servicios y contenedores de larga duración; Slurm está orientado a la asignación de recursos y ejecución de trabajos en clústeres de cómputo.

### 13.7 Seguridad

Una plataforma institucional de inferencia debería incluir:

- autenticación de clientes y autorización por roles;
- TLS/HTTPS para proteger las comunicaciones;
- protección y rotación de API keys y otros secretos;
- segmentación de red y exposición mínima de puertos;
- límites de solicitudes, cuotas y controles contra abuso;
- aislamiento de contenedores y permisos mínimos;
- control de acceso a GPU y recursos compartidos;
- políticas de retención y protección de prompts, entradas y salidas que puedan contener información sensible.

Los contenedores ayudan al aislamiento, pero no sustituyen una política de seguridad completa. También deben mantenerse actualizadas las imágenes, dependencias y herramientas de inferencia.

### 13.8 Observabilidad

La plataforma debe registrar métricas de CPU, RAM, VRAM, utilización de GPU, cantidad de solicitudes, solicitudes en espera, latencia, throughput, errores y eventos de carga o descarga de modelos.

`docker stats` permite observar recursos de contenedores; `ps`, `top` y `htop` ayudan a examinar procesos; `ss -lntp` permite identificar puertos y sockets en escucha; `nvidia-smi` permite revisar la utilización y memoria de GPU NVIDIA. Prometheus y Grafana pueden utilizarse para recopilar y visualizar métricas de forma centralizada.

## 6. Comparación de los niveles de despliegue

| Característica | Standalone | Containerizada | Orquestada |
|---|---|---|---|
| Complejidad inicial | Baja | Media-baja | Alta |
| Aislamiento | Depende del sistema | Contenedor | Contenedor administrado por plataforma |
| Reproducibilidad | Depende de configuración manual | Alta mediante imágenes | Alta con manifiestos y políticas |
| Escalamiento | Principalmente vertical | Varias instancias manuales o Compose | Réplicas y políticas de escalamiento |
| Recuperación | systemd o intervención manual | Reinicio de contenedor | Controladores y health checks |
| Versionado | Manual | Etiquetas de imagen/modelo | Despliegues y estrategias de tráfico |
| Uso recomendado | Prueba local | Servicio pequeño o mediano | Plataforma con múltiples servicios y equipos |

## 7. Preguntas de análisis del caso #2

**1. ¿Cuál es la diferencia entre un modelo, un motor de inferencia y un servidor de inferencia?**  
El modelo contiene la arquitectura y los pesos entrenados. El motor de inferencia ejecuta las operaciones del modelo y administra los recursos de cómputo. El servidor de inferencia expone el modelo mediante una API y administra solicitudes, versiones, colas y métricas.

**2. ¿Qué funciones del sistema operativo intervienen al cargar un modelo?**  
Intervienen la creación y planificación de procesos o threads, la asignación de memoria virtual y física, la lectura de archivos desde almacenamiento, la comunicación con dispositivos como la GPU y la administración de sockets cuando el modelo se consume remotamente.

**3. ¿Qué ocurre con la memoria RAM y VRAM al mantener varias versiones de un modelo?**  
Cada versión cargada puede requerir memoria para sus pesos, estructuras y buffers. Si se mantienen varias versiones simultáneamente, aumenta el consumo de RAM o VRAM y puede reducirse la cantidad de solicitudes o modelos que el equipo puede atender.

**4. ¿Qué similitudes existen entre un servidor de inferencia y un servidor web?**  
Ambos reciben solicitudes por la red, escuchan en puertos, administran conexiones concurrentes, ejecutan lógica de aplicación, devuelven respuestas y requieren monitoreo, seguridad y escalabilidad. La diferencia es que el servidor de inferencia también administra modelos y recursos de cómputo especializados.

**5. ¿Por qué gRPC puede ser útil entre componentes de una plataforma de IA?**  
Porque utiliza Protocol Buffers y HTTP/2, ofrece contratos de datos definidos y soporta comunicación eficiente entre servicios. Puede ser conveniente cuando se necesita una interfaz estructurada y comunicación de alto rendimiento.

**6. ¿Qué problema intenta resolver el batching?**  
Busca agrupar varias solicitudes para ejecutar operaciones del modelo de manera más eficiente y aprovechar mejor el hardware, especialmente la GPU. Puede aumentar el throughput, aunque debe equilibrarse con la latencia que introduce la espera para formar el lote.

**7. ¿Cuál es la diferencia conceptual entre dynamic batching y continuous batching?**  
Dynamic batching agrupa solicitudes compatibles que esperan en una cola para procesarlas juntas. Continuous batching, usado por motores de LLM, permite incorporar y retirar secuencias activas mientras otras siguen generando tokens.

**8. ¿Qué relación existe entre batching y planificación de procesos?**  
Ambos organizan el trabajo que espera por recursos limitados. El batching decide qué solicitudes se agrupan para una ejecución, mientras que la planificación determina cuándo y cómo se asigna el tiempo de CPU, GPU u otros recursos.

**9. ¿Por qué no siempre es necesario utilizar Kubernetes?**  
Porque Kubernetes añade complejidad operativa y puede no ser necesario para un modelo, un servidor o una carga pequeña. Docker o Docker Compose pueden satisfacer prototipos y despliegues sencillos.

**10. ¿Cuándo tendría sentido agregar KServe?**  
Cuando la organización ya utiliza Kubernetes y necesita administrar múltiples modelos de inferencia, réplicas, escalamiento, división de tráfico, despliegues canary y rollback de manera estandarizada.

**11. ¿Qué ventajas tendría Slurm en un entorno HPC?**  
Permite asignar recursos de cómputo de un clúster, programar trabajos y administrar colas para entrenamiento o inferencia. Es útil cuando las cargas se ejecutan como trabajos que requieren CPU, GPU y memoria durante un tiempo determinado.

**12. ¿Qué riesgos existen si múltiples usuarios comparten una GPU?**  
Pueden competir por memoria VRAM y capacidad de cómputo, provocar saturación, aumentar la latencia o causar errores por falta de memoria. También existe riesgo de aislamiento insuficiente si no se controlan permisos y límites.

**13. ¿Qué métricas utilizaría para determinar si una plataforma de inferencia está saturada?**  
CPU, RAM, VRAM, utilización de GPU, longitud de cola, solicitudes en espera, latencia media y percentiles, throughput, errores y tiempo de carga de modelos. La combinación de estas métricas ayuda a identificar el recurso limitante.

**14. ¿Cómo se podría actualizar un modelo sin interrumpir completamente el servicio?**  
Se puede cargar una nueva versión en paralelo, validar su funcionamiento y redirigir gradualmente el tráfico mediante una estrategia canary o blue/green. Si aparecen errores, se puede regresar a la versión anterior.

**15. ¿Qué componentes adicionales serían necesarios para convertir un prototipo en un servicio institucional?**  
Autenticación y autorización, TLS, gestión de secretos, gateway, cuotas, monitoreo, logging, almacenamiento de modelos, versionado, backups, políticas de privacidad, alta disponibilidad, orquestación y procedimientos de actualización y rollback.

## 8. Resultados esperados y aspectos pendientes de implementación

El documento del caso presenta actividades sugeridas y alternativas tecnológicas, pero no aporta resultados de ejecución de un servidor Triton o vLLM, pruebas HTTP/gRPC, concurrencia, consumo de GPU ni métricas de rendimiento. Por ello, este análisis describe el diseño y los resultados que deberían medirse, sin presentar como realizadas pruebas que no están documentadas.

Para completar una implementación representativa se recomienda seleccionar un modelo pequeño compatible con el equipo, publicarlo con un servidor de inferencia, ejecutar solicitudes de prueba, observar procesos y puertos, y registrar métricas con diferentes niveles de concurrencia. Si el equipo no dispone de GPU NVIDIA, se puede seleccionar una alternativa compatible con CPU, como un modelo pequeño con ONNX Runtime o PyTorch.

## 1. Conclusión del caso #2

El caso permite comprender que una plataforma de inteligencia artificial requiere integrar varias capas: modelo, motor de inferencia, servidor, API, orquestación e infraestructura. Los conceptos clásicos de Sistemas Operativos aparecen en la gestión de procesos, memoria, planificación, concurrencia, sockets, entrada/salida y aislamiento de recursos.

La elección de herramientas debe responder a las necesidades reales. Un prototipo puede comenzar con un proceso o contenedor y evolucionar hacia múltiples instancias o una plataforma orquestada cuando existan requerimientos de escala, disponibilidad y gobierno. La observabilidad, seguridad y gestión de versiones deben considerarse desde el diseño, incluso cuando no todos los componentes se implementen en la primera etapa.

## 2. Propuesta de arquitectura institucional integrada

Como propuesta de evolución, la Universidad podría utilizar un gateway con autenticación como punto de entrada. Desde ahí, las solicitudes se dirigirían a servidores de inferencia especializados: uno para LLM mediante vLLM y otro para modelos de clasificación, visión o embeddings mediante Triton. Kubernetes/KServe podría administrar las réplicas cuando el volumen de uso lo justifique. Prometheus y Grafana recopilarían métricas; un repositorio de modelos conservaría versiones aprobadas; y una capa de seguridad protegería credenciales, tráfico y datos.

La plataforma debería iniciar con un alcance pequeño y medible. Antes de incorporar orquestación compleja, conviene medir latencia, throughput, memoria, concurrencia y errores en el escenario de uso real.

---

# 19. Comparación general entre ambos casos

| Aspecto | Caso #1: Plataforma web | Caso #2: Plataforma de IA |
|---|---|---|
| Servicio principal | WordPress | Modelo de inferencia |
| Runtime / motor | Apache y PHP | PyTorch, ONNX Runtime, vLLM Engine u otro |
| Servidor | HAProxy y backends web | Triton Server o vLLM Server |
| Comunicación | HTTP | HTTP/JSON o gRPC |
| Recursos críticos | CPU, RAM, almacenamiento, red | CPU, RAM, GPU, VRAM y red |
| Concurrencia | Workers y conexiones web | Colas, batching y secuencias de inferencia |
| Persistencia | MariaDB y archivos compartidos | Repositorio de modelos y almacenamiento de datos |
| Escalabilidad | Más réplicas web | Más instancias de inferencia y recursos GPU |
| Disponibilidad | Health checks y backends web redundantes | Réplicas, health checks, orquestación y modelos disponibles |
| Observabilidad | Logs, estadísticas HAProxy y Docker stats | Métricas de inferencia, GPU, latencia, throughput y logs |
| Seguridad | TLS, firewall, permisos, secretos | TLS, API keys, roles, cuotas, aislamiento y protección de prompts |
