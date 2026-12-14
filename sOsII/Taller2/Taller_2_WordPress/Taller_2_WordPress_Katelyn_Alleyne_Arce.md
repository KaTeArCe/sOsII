# Taller #2: WordPress con balanceo de carga, Redis y tolerancia a fallos

**Universidad Latina de Costa Rica** · Sistemas Operativos II

- **Estudiante:** Katelyn Alleyne Arce
- **Docente:** Carlos Andrés Mendez Rodríguez
- **Sede:** San Pedro, San José
- **Fecha:** noviembre, 2026

---

## 1. Introducción

Los contenedores permiten ejecutar aplicaciones en entornos aislados que incluyen los componentes y las dependencias necesarias para su funcionamiento. Docker facilita la creación, configuración y administración de estos entornos, mientras que Docker Compose permite definir varios servicios y su comunicación desde un solo archivo.

En este laboratorio se implementó una infraestructura de WordPress con dos servidores web, una base de datos MariaDB, Redis y HAProxy como balanceador de carga. El objetivo fue comprobar que las dos réplicas web pudieran atender el mismo sitio y que el servicio continuara respondiendo cuando una de ellas dejara de estar disponible.

## 2. Objetivo general

Desplegar y validar un sitio WordPress en Docker Compose con dos réplicas web, balanceo round-robin mediante HAProxy, integración con MariaDB y Redis, y pruebas de tolerancia al fallo de cada backend.

## 3. Arquitectura implementada

La infraestructura se compone de cinco servicios principales:

- **MariaDB:** almacena los datos persistentes de WordPress.
- **Redis:** proporciona caché de objetos y puede almacenar sesiones PHP utilizadas por algunos plugins.
- **web1:** primera réplica del servidor Apache/PHP.
- **web2:** segunda réplica del servidor Apache/PHP.
- **HAProxy:** recibe las solicitudes HTTP y las distribuye entre los dos servidores web.

Ambos backends utilizan la imagen personalizada `wordpress-ha-php:8.3` y comparten los archivos de WordPress ubicados en `/home/orh`, montados dentro de los contenedores en `/var/www/html`.

### 3.1 Flujo de una solicitud

1. El navegador accede al sitio mediante `http://localhost:803`.
2. HAProxy recibe la solicitud y selecciona un backend disponible.
3. `web1` o `web2` ejecuta WordPress desde el directorio compartido.
4. WordPress consulta MariaDB para recuperar o actualizar la información del sitio.
5. WordPress puede utilizar Redis Object Cache para almacenar y recuperar objetos.
6. La respuesta vuelve al navegador a través de HAProxy.

### 3.2 Recursos compartidos

| Recurso | Ubicación o función |
|---|---|
| Archivos, plugins, temas y medios | `/home/orh`, montado en ambos backends |
| Datos de WordPress | MariaDB |
| Caché de objetos | Redis, base lógica 0 |
| Sesiones PHP de plugins | Redis, base lógica 1 |
| Autenticación de WordPress | Cookie del navegador, claves/salts compartidos y base de datos |

## 4. Desarrollo de la práctica

### 4.1 Verificación del usuario y directorio de WordPress

Se verificó que el usuario Linux `orh` tuviera UID y GID `1003:1003`, y que fuera propietario del directorio `/home/orh`. Esta correspondencia es necesaria para que los permisos del sistema de archivos se interpreten correctamente desde los contenedores.

![Usuario orh y directorio de WordPress](img/01_Usuario_orh_y_directorio.png)

### 4.2 Despliegue de los servicios con Docker Compose

Se ejecutó `docker compose up -d` para crear la red, los volúmenes y los contenedores definidos en el proyecto. Posteriormente se consultó el estado de los servicios con `docker compose ps -a`.

![Despliegue de Docker Compose](img/02_Despliegue_compose.png)

![Estado de los contenedores](img/03_Estado_contenedores_inicial.png)

![Verificación posterior del estado de los contenedores](img/04_Estado_contenedores_final.png)

### 4.3 Validación de WordPress y sus archivos

Se comprobó la respuesta HTTP del sitio y se descargaron los archivos de WordPress en el directorio compartido `/home/orh`. También se revisó el acceso al asistente de instalación desde el navegador.

![Validación HTTP y archivos de WordPress](img/05_Validacion_http_y_archivos_wordpress.png)

![Asistente de instalación de WordPress](img/06_Asistente_instalacion_wordpress.png)

### 4.4 Estado de los servicios y extensiones PHP

Se verificó que los servicios estuvieran activos y que ambos backends contaran con las extensiones PHP necesarias para conectarse a MariaDB y Redis, entre ellas `mysqli`, `pdo_mysql` y `redis`.

![Estado de los servicios](img/07_Estado_servicios.png)

![Extensiones PHP instaladas en web1 y web2](img/08_Extensiones_php_web1_web2.png)

### 4.5 Acceso al escritorio de WordPress y conexión con Redis

Después de completar la instalación se ingresó al escritorio de WordPress. Se realizaron pruebas de conexión desde PHP hacia Redis en ambos backends, comprobando que la conexión fuera exitosa.

![Escritorio de WordPress](img/09_Escritorio_wordpress.png)

![Prueba de conexión a Redis desde PHP](img/10_Conexion_redis_desde_php.png)

### 4.6 Instalación y configuración de Redis Object Cache

Se buscó e instaló el plugin Redis Object Cache desde el panel de administración de WordPress. Después de activarlo, se habilitó la caché de objetos y se verificó que el estado apareciera como `Connected`, utilizando PhpRedis y el servicio `redis` en el puerto 6379.

![Búsqueda del plugin Redis Object Cache](img/11_Busqueda_plugin_redis_object_cache.png)

![Redis Object Cache conectado](img/12_Redis_object_cache_conectado.png)

### 4.7 Prueba de balanceo de carga

Se realizaron diez solicitudes consecutivas mediante `curl`, utilizando el encabezado `X-Backend` para identificar cuál servidor web atendió cada petición. Los resultados muestran solicitudes atendidas por `web1` y `web2`, lo que permite comprobar la distribución de carga configurada en HAProxy.

![Prueba de diez solicitudes entre web1 y web2](img/13_Prueba_balanceo_diez_solicitudes.png)

### 4.8 Identidad de www-data y permisos

Se verificó que el usuario `www-data` tuviera UID y GID `1003:1003` en ambos contenedores. También se revisaron los permisos del directorio `/home/orh`, del archivo `wp-login.php` y de `wp-config.php`.

![Identidad de www-data y permisos de archivos](img/14_Identidad_www_data_y_permisos.png)

### 4.9 Estadísticas de HAProxy

Se revisaron los encabezados HTTP y la página de estadísticas de HAProxy. En la evidencia se observan los backends y el estado de disponibilidad de los servidores web.

![Encabezados X-Backend y estadísticas de HAProxy](img/15_Encabezados_backend_y_estadisticas_haproxy.png)

### 4.10 Prueba de tolerancia al fallo de web1

Se detuvo el contenedor `web1` mediante `docker compose stop web1`. Después se comprobó el estado de los servicios y se verificó que HAProxy continuara enviando las solicitudes al backend disponible.

![Propiedad de archivos y detención de web1](img/16_Propiedad_archivos_y_detencion_web1.png)

La respuesta HTTP obtenida provino de `web2`, y se comprobó que el escritorio de WordPress continuaba accesible mediante el balanceador.

![Respuesta desde web2 y acceso a WordPress](img/17_Respuesta_web2_y_sesion_wordpress.png)

### 4.11 Restauración de web1 y prueba de fallo de web2

Se inició nuevamente `web1` y se verificó el estado de los contenedores. Posteriormente se detuvo `web2` y se comprobó que las solicitudes fueran atendidas por `web1`.

![Restauración de web1 y prueba de detención de web2](img/18_Restauracion_web1_y_fallo_web2.png)

### 4.12 Estado final de los contenedores

Finalmente, se revisó el estado de los servicios mediante `docker compose ps`. La evidencia muestra los contenedores de MariaDB, Redis, HAProxy, web1 y web2 en ejecución.

![Estado final de los contenedores](img/19_Estado_final_contenedores.png)

## 5. Preguntas de análisis

**a. ¿Por qué es relevante que `www-data` tenga UID 1003 dentro de ambos contenedores?**

Porque permite que ambos contenedores accedan a los archivos de WordPress con los permisos correctos. El UID/GID numérico de `www-data` coincide con el propietario `orh` del host, por lo que los permisos del bind mount se interpretan de forma consistente.

**b. ¿Qué ventaja ofrece ajustar el UID/GID en el `entrypoint` en lugar de incorporarlo como `ARG` de construcción?**

Permite reutilizar una misma imagen para diferentes sitios o propietarios. La identidad se ajusta al iniciar el contenedor mediante variables de entorno, sin tener que reconstruir la imagen cada vez que cambia el UID/GID.

**c. ¿Qué ocurriría si `web1` utilizara UID 33 y `web2` UID 1003?**

`web2` podría acceder a los archivos según la propiedad numérica 1003, mientras que `web1` podría encontrar errores de permisos al intentar leer o escribir archivos cuyo propietario y permisos no permiten el acceso al UID 33.

**d. ¿Por qué Redis Object Cache no es, por sí solo, el responsable de mantener el inicio de sesión nativo de WordPress?**

Porque Redis Object Cache almacena objetos para mejorar el rendimiento. WordPress mantiene la autenticación mediante cookies y claves criptográficas, y valida el token contra la misma base de datos. Redis no sustituye ese mecanismo.

**e. ¿Qué datos deben ser idénticos o compartidos para que cualquier réplica valide la cookie de autenticación?**

Las réplicas deben compartir la misma base de datos de WordPress, el mismo archivo `wp-config.php` y las mismas claves y salts de autenticación, además de utilizar la misma URL pública.

**f. ¿Qué diferencia existe entre balanceo de carga y alta disponibilidad?**

El balanceo de carga distribuye las solicitudes entre varios servidores disponibles. La alta disponibilidad busca mantener el servicio operativo ante fallos mediante redundancia y mecanismos de recuperación. El balanceo puede contribuir a la disponibilidad, pero no la garantiza por sí solo.

**g. ¿Por qué esta solución no es completamente tolerante a fallos?**

Porque la redundancia se limita a la capa web. HAProxy, MariaDB, Redis, Docker, el host y el sistema de archivos compartido siguen siendo componentes únicos cuya falla puede afectar a todo el servicio.

**h. ¿Qué ocurre si falla MariaDB?**

WordPress pierde el acceso a la información persistente, como usuarios, entradas, opciones y configuraciones. Aunque `web1` y `web2` continúen activos, no podrán atender correctamente las operaciones que requieren la base de datos.

**i. ¿Qué ocurre si falla Redis? Distinga entre caché de objetos y sesiones PHP de plugins.**

Se pierde la caché de objetos y puede disminuir el rendimiento mientras se reconstruye. Los plugins que utilizan sesiones PHP almacenadas en Redis pueden perder esas sesiones o presentar errores. La autenticación nativa de WordPress no depende normalmente de esas sesiones PHP.

**j. ¿Qué limitación presenta `/home/orh` si las réplicas se trasladan a hosts distintos?**

Es un directorio local del host. No se comparte automáticamente entre máquinas diferentes; para desplegar réplicas en hosts distintos se necesitaría almacenamiento compartido o un mecanismo de sincronización confiable.

**k. ¿Qué función cumplen `fall 1` y `rise 2` en HAProxy?**

`fall 1` indica que basta una comprobación fallida para marcar el servidor como no disponible. `rise 2` exige dos comprobaciones exitosas consecutivas para volver a considerarlo disponible.

**l. ¿Por qué no se expone MariaDB ni Redis mediante `ports`?**

Porque los servicios web acceden a ellos mediante la red interna de Docker. No necesitan estar publicados directamente en el host, lo que reduce la superficie de exposición.

**m. ¿Qué riesgo representa que un usuario pertenezca al grupo `docker`?**

El acceso al socket de Docker permite controlar contenedores y montar rutas del host. En la práctica, puede equivaler a privilegios administrativos o de root, por lo que debe concederse con precaución.

**n. ¿Por qué una solicitud que estaba en ejecución podría fallar aunque exista otra réplica?**

Porque una petición que ya estaba siendo procesada por el backend que falla puede interrumpirse. HAProxy puede dirigir las solicitudes posteriores al servidor saludable, pero no siempre puede trasladar una petición en curso sin afectar al cliente.

**o. ¿Qué componentes deberían duplicarse para eliminar los puntos únicos de fallo?**

Se necesitaría redundancia para HAProxy, MariaDB y Redis, además de almacenamiento compartido y redundante y, de ser posible, hosts independientes. También habría que considerar la redundancia del propio entorno de ejecución.

**p. ¿Cómo cambiaría este laboratorio al implementarlo en Docker Swarm o Kubernetes?**

Se podrían utilizar mecanismos de orquestación para administrar réplicas, detectar fallos, reiniciar contenedores y distribuir solicitudes. Aun así, los datos persistentes, la base de datos, Redis y el almacenamiento también necesitarían una arquitectura redundante.

## 6. Resultados obtenidos

- Se desplegaron cinco servicios mediante Docker Compose: MariaDB, Redis, web1, web2 y HAProxy.
- Se verificó la identidad UID/GID 1003:1003 de `www-data` en ambos backends.
- Se comprobó el acceso a WordPress y la conexión de PHP con Redis.
- Redis Object Cache mostró el estado `Connected`.
- Se observaron solicitudes atendidas por `web1` y `web2`.
- Se comprobó que HAProxy continuara dirigiendo solicitudes al backend disponible al detener cada réplica web.
- Se verificó el estado final de los contenedores.

## 7. Conclusión

La práctica permitió implementar una infraestructura WordPress con dos réplicas web y un balanceador HAProxy, integrando MariaDB para los datos persistentes y Redis para la caché de objetos. Las pruebas de balanceo permitieron observar cómo las solicitudes se distribuyen entre `web1` y `web2`.

Además, las pruebas de detención de cada backend demostraron que HAProxy puede retirar una réplica no disponible y dirigir las solicitudes posteriores hacia la otra. La coincidencia de UID/GID entre `www-data` y el propietario de los archivos permitió mantener permisos consistentes sobre el directorio compartido.

Finalmente, se identificó que la solución ofrece tolerancia al fallo de una réplica web, pero no constituye una arquitectura de alta disponibilidad integral, ya que MariaDB, Redis, HAProxy, el host y el almacenamiento continúan siendo posibles puntos únicos de fallo.

---

## 8. Anexo de evidencias

Las capturas utilizadas en este informe se incluyen en la carpeta `img`, con nombres descriptivos y numeración consecutiva. Para conservar la visualización de las imágenes, se debe mantener la carpeta `img` junto con este archivo Markdown.
