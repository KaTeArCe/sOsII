# Taller #1: Contenedores

**Universidad Latina de Costa Rica** · **BISOF 18 – Sistemas Operativos II**

- **Estudiante:** Katelyn Alleyne Arce
- **Docente:** Carlos Andrés Mendez Rodríguez
- **Sede:** San Pedro, San José
- **Fecha:** diciembre de 2026

---

## 1. Introducción

Los contenedores permiten ejecutar aplicaciones en entornos aislados que incluyen los componentes y las dependencias necesarias para su funcionamiento. A diferencia de las máquinas virtuales tradicionales, los contenedores comparten el kernel del sistema operativo anfitrión, por lo que normalmente requieren menos recursos y permiten desplegar servicios de manera más ligera.

En este laboratorio se trabajó con Docker y Docker Compose en Ubuntu. Se preparó una arquitectura compuesta por una base de datos MariaDB, dos servidores web con Apache y PHP, y HAProxy como balanceador de carga. También se realizaron pruebas de conectividad, funcionamiento y administración de los contenedores.

## 2. ¿Qué es un contenedor?

Un contenedor es un entorno aislado que permite ejecutar una aplicación junto con sus bibliotecas, dependencias y configuraciones. Su funcionamiento se basa en imágenes que contienen los archivos necesarios para ejecutar el servicio.

Los contenedores comparten el kernel del sistema operativo anfitrión, pero mantienen separados sus procesos y sistemas de archivos. Por esta razón suelen ser más ligeros que las máquinas virtuales, que requieren ejecutar un sistema operativo invitado completo.

Una imagen Docker sirve como base para crear contenedores. Los cambios realizados durante la ejecución pertenecen al contenedor; para conservar datos importantes cuando un contenedor se elimina o se recrea, se utilizan volúmenes o montajes.

## 3. Diferencias entre tecnologías de contenedores

Las tecnologías de contenedores tienen distintos objetivos. Algunas permiten ejecutar sistemas Linux aislados, mientras que otras se enfocan en empaquetar y ejecutar aplicaciones.

| Tecnología | Función principal | Características | Uso común |
| :--- | :--- | :--- | :--- |
| **LXC** | Contenedores de sistema | Aísla entornos Linux con varios procesos y servicios. | Laboratorios y entornos similares a servidores Linux. |
| **LXD** | Administración de contenedores y máquinas virtuales | Facilita la gestión de instancias, perfiles, redes y snapshots. | Administración de entornos Linux aislados. |
| **Docker** | Plataforma de contenedores de aplicaciones | Permite crear imágenes, ejecutar contenedores y administrar redes y volúmenes. | Desarrollo, pruebas y despliegue de aplicaciones. |
| **Podman** | Motor de contenedores de aplicaciones | Alternativa a Docker; puede funcionar sin un daemon central y admite ejecución rootless. | Desarrollo y despliegues con enfoque en seguridad. |
| **containerd** | Runtime de contenedores | Administra la ejecución de contenedores e imágenes. | Infraestructura de contenedores y Kubernetes. |
| **CRI-O** | Runtime para Kubernetes | Implementa la interfaz CRI para ejecutar contenedores. | Nodos de Kubernetes. |
| **runc** | Runtime de bajo nivel | Ejecuta contenedores que cumplen con las especificaciones OCI. | Capa de ejecución utilizada por otros motores. |
| **nerdctl** | Interfaz de línea de comandos para containerd | Ofrece comandos similares a Docker sobre containerd. | Administración y pruebas con containerd. |

En términos generales, LXC/LXD se orienta a contenedores de sistema, mientras que Docker y Podman se utilizan principalmente para contenedores de aplicaciones. containerd, CRI-O y runc cumplen funciones relacionadas con la ejecución interna de los contenedores.

## 4. Arquitectura implementada

La práctica se desarrolló utilizando los siguientes componentes:

- **MariaDB:** motor de base de datos relacional.
- **web1:** primer servidor web con Apache y PHP.
- **web2:** segundo servidor web con Apache y PHP.
- **HAProxy:** balanceador de carga que recibe las solicitudes HTTP y las distribuye entre los servidores web.
- **Docker Compose:** herramienta utilizada para definir y levantar los servicios desde un archivo YAML.
- **Red `proyecto_webnet`:** red privada tipo bridge que permite la comunicación entre los contenedores.

Los servidores web utilizan una imagen basada en `php:7.4-apache`. En sus Dockerfiles se instalaron las extensiones `pdo` y `pdo_mysql`, necesarias para que PHP pueda conectarse a MariaDB. El archivo `index.php` realiza una consulta a la tabla `usuarios` y muestra la dirección IP del servidor que atendió la petición.

## 5. Flujo de la petición

1. El usuario realiza una solicitud HTTP desde el navegador o mediante `curl` al puerto 80 del equipo anfitrión.
2. HAProxy recibe la solicitud.
3. HAProxy selecciona uno de los servidores disponibles, `web1` o `web2`, utilizando el algoritmo de balanceo configurado.
4. El servidor web seleccionado procesa el archivo `index.php` mediante Apache y PHP.
5. PHP se conecta al servicio MariaDB utilizando el nombre del servicio como hostname.
6. MariaDB procesa la consulta a la tabla `usuarios` y devuelve los resultados.
7. El servidor web genera la respuesta y la envía al cliente a través de HAProxy.

## 6. Desarrollo de la práctica

### 6.1 Instalación y verificación de Docker

Se instaló Docker Engine y el complemento Docker Compose en Ubuntu utilizando el repositorio oficial de Docker. Se verificó la instalación consultando las versiones y ejecutando la imagen de prueba `hello-world`. También se configuró el acceso del usuario al grupo `docker` para ejecutar comandos sin anteponer `sudo`.

![Verificación de Docker, Compose y hello-world](img/01_Docker_version_hello_world.png)

### 6.2 Preparación y estructura del proyecto

Se transfirió y descomprimió el archivo `grafana.zip` proporcionado para el laboratorio. Se identificaron las carpetas y archivos necesarios: `haproxy`, `web1`, `web2`, `docker-compose.yml` y el archivo SQL de inicialización.

![Estructura de carpetas del proyecto](img/02_Estructura_del_proyecto.png)

### 6.3 Revisión del archivo docker-compose.yml

Se revisó el archivo principal de Docker Compose para identificar los servicios, las imágenes, las dependencias, los puertos, los volúmenes y la red que conforman la arquitectura.

![Configuración inicial de Docker Compose](img/03_Docker_compose_original.png)

Se verificó que el puerto 80 del equipo anfitrión estuviera disponible para publicar el servicio HAProxy. En esta implementación se utilizó el mapeo `80:80`, por lo que el acceso se realizó mediante `http://127.0.0.1:80`.

![Verificación del puerto 80](img/04_Verificacion_puerto_80.png)

También se comprobó la estructura de la configuración inicial mediante `docker compose config`.

![Validación inicial de Docker Compose](img/05_Docker_compose_config_inicial.png)

### 6.4 Configuración de HAProxy

Se examinó el archivo `haproxy.cfg`, en el cual se define el frontend que recibe las solicitudes HTTP y el backend que contiene los dos servidores web. Se configuró el balanceo mediante el algoritmo `roundrobin` y se habilitaron comprobaciones de disponibilidad (`check`) para los servidores.

![Configuración original de HAProxy](img/06_Configuracion_HAProxy_original.png)

Durante la validación se ajustó el modo HTTP en la sección `defaults` para que la opción `httplog` funcionara correctamente. Después de modificar la configuración se reinició HAProxy y se comprobó que cargara correctamente.

![Configuración corregida de HAProxy](img/20_Configuracion_HAProxy_corregida.png)

### 6.5 Construcción de las imágenes de los servidores web

Se revisaron los Dockerfiles de `web1` y `web2`. Ambos utilizan `php:7.4-apache` como imagen base, instalan las extensiones `pdo` y `pdo_mysql`, copian el archivo `index.php` al directorio de Apache y exponen el puerto 80 para la comunicación interna.

![Dockerfile de web1](img/07_Dockerfile_web1.png)

![Dockerfile de web2](img/08_Dockerfile_web2.png)

### 6.6 Código PHP de los servidores web

Se revisó el código PHP de ambos servidores. Los dos utilizan PDO para conectarse a MariaDB mediante el hostname `mariadb`, la base de datos `mi_base_de_datos` y el usuario configurado en Docker Compose.

![Código PHP de web1](img/09_Codigo_PHP_web1.png)

![Código PHP de web2](img/10_Codigo_PHP_web2.png)

### 6.7 Inicialización de la base de datos

Durante la revisión se identificó que el archivo SQL inicial creaba una tabla llamada `mensajes`, mientras que el código PHP consultaba una tabla llamada `usuarios`. Para que la aplicación funcionara correctamente, se ajustó el archivo SQL para crear la tabla `usuarios` e insertar un registro de prueba.

![Contenido SQL original](img/11_SQL_original.png)

![Edición del archivo SQL](img/12_Edicion_SQL.png)

![Archivo SQL corregido](img/13_SQL_corregido.png)

Posteriormente, se habilitó el montaje del archivo SQL en el servicio MariaDB, dentro del directorio de inicialización de la imagen.

![Edición de Docker Compose para montar el archivo SQL](img/14_Edicion_Docker_Compose.png)

Se verificó que el archivo quedara correctamente asociado al contenedor mediante la configuración final de Compose.

![Docker Compose con el montaje del archivo SQL](img/15_Docker_compose_config_con_volumen.png)

### 6.8 Construcción y despliegue de los servicios

Se ejecutó el comando siguiente desde el directorio del proyecto:

```bash
docker compose up --build -d
```

Este comando permitió construir las imágenes personalizadas de los servidores web y levantar los servicios definidos en Docker Compose en segundo plano.

![Construcción y arranque de los contenedores](img/16_Construccion_y_arranque_contenedores.png)

### 6.9 Prueba de conexión con MariaDB

Se realizó una solicitud al servicio publicado por HAProxy. La respuesta confirmó que PHP pudo conectarse a MariaDB y recuperar el registro de prueba de la tabla `usuarios`.

![Prueba de conexión con MariaDB](img/17_Prueba_conexion_MariaDB.png)

### 6.10 Prueba de balanceo de carga

Se realizaron varias solicitudes consecutivas utilizando `curl`. En la respuesta se observó el valor de `SERVER_ADDR`, que permitió identificar cuál servidor web atendió cada petición. Las direcciones IP alternaron entre `web1` y `web2`, demostrando el funcionamiento del balanceo configurado.

![Solicitudes atendidas por web1 y web2](img/18_Balanceo_de_carga_web1_web2.png)

### 6.11 Administración e inspección de la red Docker

Se listaron las redes disponibles y se inspeccionó `proyecto_webnet`. La revisión permitió comprobar el uso del controlador `bridge`, la subred, la puerta de enlace y los contenedores conectados.

![Inspección de la red Docker](img/19_Inspeccion_red_Docker.png)

También se verificaron las direcciones y la resolución de nombres entre los contenedores.

![Inspección de red y direcciones IP](img/24_Inspeccion_red_y_direcciones.png)

### 6.12 Inspección de contenedores, puertos y procesos

Se consultaron los puertos publicados por HAProxy, los procesos que se ejecutaban dentro de los contenedores y el uso de recursos mediante herramientas de Docker. Estas comprobaciones permitieron revisar el estado operativo de los servicios.

![Reinicio y validación de HAProxy](img/21_Reinicio_y_validacion_HAProxy.png)

![Inspección del estado de un contenedor](img/22_Inspeccion_estado_contenedor.png)

### 6.13 Revisión de logs

Se revisaron los registros de MariaDB y de los servicios para comprobar el arranque y detectar posibles problemas. En los registros de MariaDB se observó que el servidor estaba listo para aceptar conexiones.

![Logs de MariaDB](img/25_Logs_MariaDB.png)

También se revisaron los registros generales de los servicios mediante Docker Compose.

![Estado y logs de los servicios](img/32_Estado_y_logs_de_servicios.png)

### 6.14 Resolución DNS entre contenedores

Se utilizó `getent hosts` desde los contenedores web para comprobar que el nombre `mariadb` se resolviera a la dirección IP interna correspondiente. Esta prueba permitió verificar la comunicación mediante DNS interno de Docker.

![Resolución DNS desde los contenedores](img/26_Resolucion_DNS_contenedores.png)

![Resolución DNS desde web1](img/27_DNS_web1.png)

![Resolución DNS desde web2](img/28_DNS_web2.png)

### 6.15 Volúmenes y montajes

Se listaron los volúmenes administrados por Docker y se inspeccionó el volumen asociado a MariaDB. También se revisaron los montajes configurados para los servicios.

![Inspección de volúmenes](img/23_Inspeccion_volumenes.png)

![Inspección del volumen Docker](img/29_Inspeccion_volumen_Docker.png)

### 6.16 Administración del ciclo de vida de los contenedores

Se practicaron operaciones de detención, inicio y reinicio. En particular, se detuvo `web2`, se comprobó que apareciera detenido, se inició nuevamente y se verificó que los servicios volvieran a estar activos. También se reinició HAProxy y se realizó una nueva solicitud para comprobar la respuesta del sistema.

![Inicio de web2 y prueba posterior](img/30_Inicio_web2_y_prueba.png)

![Estado de los contenedores](img/31_Estado_contenedores.png)

### 6.17 Reconstrucción y validación final

Se reconstruyeron las imágenes de los servidores web para comprobar que el proceso de construcción se completara correctamente.

![Reconstrucción de imágenes](img/33_Reconstruccion_imagenes.png)

Finalmente, se consultó el estado de los servicios y se validó la configuración completa de Docker Compose. Los cuatro contenedores quedaron en ejecución y la configuración fue interpretada correctamente. Se mostró una advertencia informativa indicando que el atributo `version` del archivo Compose está obsoleto y se ignora en las versiones actuales; esta advertencia no impidió el funcionamiento del entorno.

![Estado final de los contenedores](img/34_Estado_final_contenedores.png)

![Validación final de Docker Compose](img/35_Validacion_final_Docker_Compose.png)

## 7. Resultados obtenidos

Al finalizar la práctica se obtuvieron los siguientes resultados:

- Se instaló Docker Engine y Docker Compose en Ubuntu y se verificó su funcionamiento.
- Se construyeron las imágenes personalizadas de `web1` y `web2`.
- Se desplegaron cuatro contenedores: MariaDB, web1, web2 y HAProxy.
- Se comprobó la conexión entre PHP y MariaDB mediante una consulta a la tabla `usuarios`.
- Se verificó el balanceo de carga al observar respuestas provenientes de las direcciones IP de ambos servidores web.
- Se comprobó la comunicación interna mediante la red bridge y la resolución DNS de Docker.
- Se inspeccionaron los contenedores, los logs, los puertos, los procesos, los recursos y los volúmenes.
- Se realizaron operaciones de detención, inicio y reinicio de contenedores.
- Se reconstruyeron las imágenes web y se validó la configuración final de Docker Compose.

## 8. Conclusión

La práctica permitió comprender el funcionamiento de los contenedores y la forma en que Docker facilita la creación, configuración y administración de servicios independientes. Mediante Docker Compose fue posible definir una arquitectura que integra una base de datos, dos servidores web y un balanceador de carga.

Las pruebas realizadas permitieron comprobar la comunicación entre los servicios, la conexión de PHP con MariaDB y la distribución de solicitudes entre `web1` y `web2`. Además, las actividades de inspección y administración facilitaron la comprensión del manejo de redes, volúmenes, registros y ciclo de vida de los contenedores.

En conclusión, el laboratorio permitió aplicar los conceptos de contenedorización en un entorno práctico y reconocer la utilidad de Docker para desplegar y administrar aplicaciones de manera organizada y eficiente.

---

## 9. Anexo de evidencias

Las capturas utilizadas en este informe se incluyen en la carpeta `img`, con nombres descriptivos y numeración consecutiva. Para conservar la visualización de las imágenes, se recomienda mantener esa carpeta junto con este archivo Markdown.
