# Universidad Latina de Costa Rica
**BISOF-18 Sistemas Operativos II**  
**Estudiante:** Katelyn Alleyne Arce  
**Estudiante:** Katelyn Alleyne Arce  
**Análisis de casos #1 y #2: Plataformas institucionales basadas en contenedores e inteligencia artificial**

- **Caso #1:** Plataforma Web Institucional Escalable con Contenedores
- **Caso #2:** Plataforma de Inteligencia Artificial para Inferencia de Modelos

---

# ANÁLISIS DE CASO #1
## Plataforma Web Institucional Escalable con Contenedores

## 1. Contexto y propósito

La Universidad Latina plantea una plataforma institucional capaz de hospedar aplicaciones web desarrolladas con tecnologías como Python, NodeJS, Drupal y WordPress (PHP). La propuesta utiliza contenedores Docker, balanceo de carga con HAProxy y automatización CI/CD para facilitar el despliegue, la administración y el crecimiento de los servicios.

El laboratorio de WordPress desarrollado permite estudiar una parte representativa de esta arquitectura: dos servidores Apache/PHP, una base de datos MariaDB, Redis y HAProxy. La práctica demuestra el balanceo entre réplicas web y la continuidad de las solicitudes cuando una de ellas se detiene. No equivale, por sí sola, a una plataforma institucional de alta disponibilidad completa.

## 2. Objetivos del caso

- Diseñar una plataforma web basada en contenedores y servicios independientes.
- Comprender la comunicación HTTP entre clientes, balanceadores y servidores web.
- Analizar el aislamiento de procesos y recursos mediante Docker.
- Comprobar el balanceo de carga entre dos instancias web.
- Evaluar la tolerancia al fallo de una réplica.
- Identificar aspectos pendientes de seguridad, escalabilidad, persistencia y automatización.

## 3. Arquitectura de referencia

```mermaid
flowchart TD
    A[Usuarios / navegador] --> B[HAProxy]
    B --> C[web1 Apache / PHP]
    B --> D[web2 Apache / PHP]
    C --> E[MariaDB]
    D --> E
    C --> F[Redis]
    D --> F
    G[Archivos WordPress compartidos] --- C
    G --- D
    H[Docker Compose / red interna] -. administra .-> B
    H -. administra .-> C
    H -. administra .-> D
    H -. administra .-> E
    H -. administra .-> F
```

La solución implementada contiene cinco servicios:

| Componente | Responsabilidad |
|---|---|
| HAProxy | Recibe solicitudes HTTP, realiza comprobaciones de salud y distribuye el tráfico. |
| web1 | Primera instancia Apache/PHP que ejecuta WordPress. |
| web2 | Segunda instancia Apache/PHP que ejecuta WordPress. |
| MariaDB | Guarda usuarios, publicaciones, opciones y demás datos persistentes. |
| Redis | Proporciona caché de objetos y puede almacenar sesiones PHP de plugins. |

Los dos backends comparten los archivos ubicados en `/home/orh`, montados como `/var/www/html`. El usuario `www-data` se configuró con UID/GID 1003:1003 en ambos contenedores, para coincidir con el propietario de los archivos en el host.

## 4. Análisis técnico de las actividades

### 4.1 Simulación de un servicio en contenedor

La aplicación WordPress se ejecuta dentro de contenedores que incluyen Apache y PHP. Docker aísla los procesos y permite definir límites y configuraciones de ejecución. El contenedor no tiene un kernel independiente: comparte el kernel del sistema operativo anfitrión y utiliza mecanismos como namespaces y cgroups para aislamiento y control de recursos.

En esta práctica no se implementó una página independiente de “Hola mundo”; se desplegó una aplicación real de WordPress. Esta implementación permite estudiar los mismos fundamentos de publicación HTTP, procesos, puertos, volúmenes y aislamiento con una aplicación más completa.

**Análisis de persistencia:** los archivos del sitio se mantienen en el directorio compartido `/home/orh`; los datos estructurados se guardan en MariaDB mediante un volumen persistente; Redis dispone de almacenamiento propio para sus datos. La persistencia depende de estos montajes y volúmenes, no de la vida útil del contenedor.

### 4.2 Balanceo de carga

HAProxy recibe las solicitudes por el puerto 803 del host y las distribuye entre `web1` y `web2` mediante `roundrobin`. Se incorporó el encabezado `X-Backend` para identificar cuál instancia atendió cada solicitud.

La prueba de diez solicitudes mediante `curl` mostró respuestas procedentes de ambos servidores. Esto permite confirmar que el tráfico se distribuye entre las réplicas disponibles. La distribución exacta puede depender de las conexiones y de la disponibilidad de los servidores en el momento de la prueba.

### 4.3 Alta disponibilidad y tolerancia a fallos

Se realizaron dos pruebas independientes:

1. Se detuvo `web1`. HAProxy continuó enviando solicitudes a `web2`, que respondió con HTTP 200 OK.
2. Se restauró `web1`, se detuvo `web2` y las solicitudes posteriores fueron atendidas por `web1`, también con HTTP 200 OK.

Estas pruebas demuestran tolerancia al fallo de una réplica web. Sin embargo, no demuestran alta disponibilidad integral: HAProxy, MariaDB, Redis, el host Ubuntu y el almacenamiento compartido siguen siendo puntos únicos de fallo. Una solicitud que ya estuviera siendo procesada por una instancia detenida también podría interrumpirse.

### 4.4 Seguridad

En la práctica se mantuvieron MariaDB y Redis dentro de la red interna de Docker, sin publicar sus puertos directamente en el host. Esto reduce la exposición de servicios de infraestructura. También se verificaron permisos restrictivos de archivos: el directorio `/home/orh` con modo 750, `wp-config.php` con modo 600 y `wp-login.php` con modo 640.

La conexión web observada se realizó por HTTP en el entorno local. Para una publicación institucional se debería agregar HTTPS/TLS en el punto de entrada, proteger credenciales y secretos, aplicar reglas de firewall, limitar el acceso administrativo, actualizar imágenes y dependencias, y realizar copias de seguridad verificadas. No se debe afirmar que HTTPS, Let's Encrypt, CI/CD o un firewall institucional fueron implementados en esta práctica si no existe evidencia de ello.

### 4.5 Escalabilidad y mantenimiento

La arquitectura permite agregar más réplicas web y registrarlas en HAProxy. Sin embargo, escalar horizontalmente requiere que las instancias compartan o reciban de forma consistente los archivos, la configuración y los datos necesarios. El directorio `/home/orh` es local al host y no se comparte automáticamente entre máquinas distintas.

Para evolucionar hacia una plataforma institucional se podrían evaluar Docker Swarm o Kubernetes, almacenamiento compartido, redundancia de base de datos, balanceadores redundantes, automatización CI/CD, gestión de secretos y monitoreo centralizado.

## 5. Análisis de rendimiento

Las evidencias disponibles demuestran que las solicitudes se distribuyeron entre dos backends y que cada réplica pudo atender solicitudes cuando la otra estaba detenida. No se realizó una prueba de carga con JMeter ni se registraron métricas de latencia percentil, solicitudes por segundo o consumo comparativo bajo carga. Por tanto, no corresponde asignar cifras de rendimiento que no fueron medidas.

Para una evaluación posterior se recomienda ejecutar pruebas con diferentes niveles de concurrencia y registrar:

- Latencia media, p95 y p99.
- Solicitudes por segundo.
- Porcentaje de errores HTTP.
- CPU y memoria por contenedor mediante `docker stats`.
- Conexiones y sesiones en HAProxy.
- Tiempo de recuperación al detener y restaurar un backend.

## 6. Preguntas de análisis del caso #1

**1. ¿Qué ventaja ofrece utilizar contenedores para hospedar aplicaciones institucionales?**  
Permiten empaquetar la aplicación y sus dependencias en entornos reproducibles, aislados y más sencillos de desplegar. También facilitan crear varias instancias del mismo servicio.

**2. ¿Qué función cumple HAProxy?**  
Actúa como punto de entrada HTTP, distribuye solicitudes entre los servidores disponibles y puede dejar de enviar tráfico a una instancia que no supera sus comprobaciones de salud.

**3. ¿Qué diferencia existe entre balanceo de carga y alta disponibilidad?**  
El balanceo distribuye el tráfico entre varias instancias. La alta disponibilidad busca mantener el servicio ante fallos y requiere eliminar o reducir puntos únicos de fallo en toda la arquitectura.

**4. ¿Qué demuestra detener una de las réplicas web?**  
Demuestra que HAProxy puede enviar solicitudes posteriores a la réplica que permanece disponible. No garantiza que las solicitudes que estaban en curso en la instancia detenida se completen.

**5. ¿Por qué es importante la persistencia?**  
Porque los datos deben sobrevivir a la recreación de contenedores. En esta solución los archivos de WordPress están en un bind mount y los datos de MariaDB se mantienen en un volumen.

**6. ¿Qué riesgo existe si MariaDB es un único servicio?**  
Si MariaDB falla, las dos réplicas web pueden quedar sin acceso a los datos y el sitio puede dejar de funcionar correctamente, aunque Apache y HAProxy sigan activos.

**7. ¿Qué mejoras de seguridad se requieren para producción?**  
HTTPS/TLS, firewall, segmentación de red, secretos fuera del código, control de acceso, actualizaciones, copias de seguridad y monitoreo de eventos.

**8. ¿Cómo podría crecer horizontalmente la solución?**  
Agregando instancias web y configurando su descubrimiento y balanceo. En varios hosts también se necesitarían almacenamiento compartido y servicios de datos redundantes.

**9. ¿Qué aporta CI/CD?**  
Automatiza pruebas, construcción de imágenes, análisis de seguridad y despliegues. Ayuda a reducir errores manuales y a mantener versiones controladas.

**10. ¿Por qué el laboratorio no representa alta disponibilidad institucional completa?**  
Porque se probó la redundancia de la capa web, pero no se duplicaron HAProxy, MariaDB, Redis, el host ni el almacenamiento.

## 7. Conclusión del caso #1

El laboratorio permitió comprobar la utilidad de Docker Compose para desplegar una aplicación web formada por varios servicios. HAProxy distribuyó solicitudes entre dos instancias WordPress y mantuvo la atención de solicitudes posteriores cuando una de las réplicas fue detenida. También se verificaron la identidad de usuario, los permisos de archivos y la conexión de Redis.

La principal limitación es que la redundancia se concentra en la capa web. Para convertir esta solución en una plataforma institucional se necesitarían mecanismos adicionales de seguridad, persistencia redundante, monitoreo, automatización CI/CD y orquestación.

## 8. Evidencias del caso #1

Las capturas disponibles del laboratorio se incluyen en la carpeta `img`. Se conservan con nombres descriptivos y numeración propia del caso. Las imágenes muestran el despliegue, WordPress, Redis, balanceo, estadísticas de HAProxy, permisos y pruebas de detención/restauración de los backends.

![Despliegue de Docker Compose](img/02_Despliegue_compose.png)

![Escritorio de WordPress](img/09_Escritorio_wordpress.png)

![Redis Object Cache conectado](img/12_Redis_object_cache_conectado.png)

![Prueba de balanceo entre web1 y web2](img/13_Prueba_balanceo_diez_solicitudes.png)

![Estadísticas de HAProxy](img/15_Encabezados_backend_y_estadisticas_haproxy.png)

![Prueba de continuidad mediante web2](img/17_Respuesta_web2_y_sesion_wordpress.png)

![Estado final de los contenedores](img/19_Estado_final_contenedores.png)

---
