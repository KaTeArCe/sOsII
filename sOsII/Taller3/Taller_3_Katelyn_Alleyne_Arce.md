# Taller #3: Observabilidad del kernel con eBPF en una plataforma WordPress de alta disponibilidad

**Universidad Latina de Costa Rica** · Sistemas Operativos II

- **Estudiante:** Katelyn Alleyne Arce
- **Docente:** Carlos Andrés Mendez Rodríguez
- **Sede:** San Pedro, San José
- **Fecha:** diciembre, 2026

---

## 1. Preguntas de análisis

### Práctica 1: contenedores y procesos reales

**A. ¿El contenedor tiene un kernel propio?**

No. Los contenedores utilizan el kernel Linux del entorno que los ejecuta. En este laboratorio se trabajó con Docker Desktop y WSL2, por lo que los contenedores se ejecutaron dentro de la máquina virtual Linux administrada por Docker Desktop.

**B. ¿Por qué los servicios aparecen como procesos?**

Porque cada contenedor ejecuta procesos Linux reales, como HAProxy, Apache, Redis y MariaDB. Docker proporciona aislamiento, pero no crea un kernel independiente para cada contenedor.

**C. ¿Qué información se obtuvo sobre los procesos y namespaces?**

Se consultaron los PID de los contenedores mediante `docker inspect`, además de la información de procesos y namespaces disponible desde Ubuntu WSL2. Los PID reportados por Docker pertenecen al entorno Linux de Docker Desktop y no deben confundirse con los PID visibles directamente desde WSL2.

**D. ¿Qué relación existe entre los procesos y los cgroups?**

Los cgroups permiten organizar, limitar y contabilizar recursos utilizados por los procesos, como CPU y memoria. En el laboratorio esta observación se complementó con `docker stats`.

### Práctica 2: creación de procesos

**E. ¿Qué diferencia existe entre los eventos `fork` y `exec`?**

`fork` representa la creación de un nuevo proceso a partir de otro, mientras que `exec` representa la sustitución del programa que ejecuta un proceso por otro programa. Se verificó la observación del evento `exec` con `bpftrace`, identificando procesos como `echo`, `date`, `ls` y `whoami`.

### Práctica 3: llamadas al sistema

**F. ¿Qué procesos aparecieron durante el conteo de llamadas al sistema?**

Se observaron procesos como `bash`, `ls`, `date`, `whoami` y `docker.exe`, entre otros procesos del entorno WSL2. El conteo permitió comprobar que las aplicaciones y herramientas del sistema generan llamadas al kernel.

**G. ¿Por qué aparece `docker.exe` en los resultados?**

Porque Docker se utilizó desde Ubuntu WSL2 mediante el ejecutable de Docker Desktop para Windows. Por eso, el proceso `docker.exe` también aparece en la observación realizada desde WSL2.

**H. ¿Qué indica que un proceso genere llamadas al sistema?**

Indica que el proceso solicita servicios al kernel, por ejemplo, para leer o escribir archivos, crear procesos, comunicarse por la red o consultar información del sistema.

**I. ¿Por qué no aparecieron necesariamente los procesos internos de Apache, Redis y MariaDB en las trazas de WSL2?**

Porque Docker Desktop ejecuta los contenedores en una máquina virtual Linux separada de la distribución Ubuntu WSL2. Las herramientas eBPF ejecutadas en Ubuntu observan el kernel de WSL2 y no necesariamente los procesos internos de esa máquina virtual.

### Práctica 4: apertura de archivos con `openat`

**J. ¿Qué permite observar el evento `openat`?**

Permite observar las solicitudes de apertura de archivos realizadas por los procesos. En la prueba se identificaron aperturas de archivos de configuración, bibliotecas y rutas del sistema utilizadas por procesos de Ubuntu.

**K. ¿Por qué aparecen rutas como `/etc/hostname`, `/etc/os-release` y bibliotecas del sistema?**

Porque los programas consultan archivos de configuración e información del sistema y cargan bibliotecas necesarias para su ejecución.

**L. ¿Por qué la traza no debe describirse como una observación directa de Apache dentro del contenedor?**

Porque la traza se ejecutó desde Ubuntu WSL2 y, debido a la separación de Docker Desktop, registró procesos visibles desde ese kernel. Por lo tanto, los resultados se presentan como evidencia de `openat` en WSL2, no como una captura directa de Apache dentro de Docker.

### Práctica 5: comparación entre `strace` y eBPF

**M. ¿Qué diferencia existe entre `strace` y eBPF?**

`strace` permite observar las llamadas al sistema realizadas por un proceso o comando específico. eBPF permite instrumentar eventos del kernel mediante puntos de seguimiento y observar actividad según los probes configurados.

**N. ¿Qué se comprobó con `strace` en este laboratorio?**

Se verificó la versión de `strace`, se obtuvo un resumen de llamadas al sistema al ejecutar `ls /var/log` y se observaron llamadas `openat` al consultar `/etc/hostname`.

**O. ¿Por qué no se adjuntó `strace` directamente al proceso maestro y a los workers de HAProxy?**

Los procesos de HAProxy se ejecutaban dentro de la máquina virtual de Docker Desktop, separada del entorno Ubuntu WSL2 desde el que se ejecutó `strace`. Por esa razón, se documentó la prueba de `strace` sobre procesos accesibles desde WSL2 y no se afirmó que se hubiera trazado directamente HAProxy.

### Práctica 6: conexiones TCP y red

**P. ¿Qué información proporciona `ss`?**

`ss` muestra información de los sockets y conexiones visibles desde el entorno donde se ejecuta. En este laboratorio permitió consultar los sockets de WSL2.

**Q. ¿Qué información se obtuvo con `docker network inspect`?**

Se identificó la red `taller3-ebpf_wordpress-net`, su tipo de controlador `bridge`, la subred `172.18.0.0/16`, la puerta de enlace `172.18.0.1` y las direcciones asignadas a los contenedores.

**R. ¿Cómo se comprobó la comunicación entre los servicios?**

Se ejecutó una solicitud HTTP desde un contenedor temporal conectado a la red Docker hacia HAProxy. La respuesta fue `HTTP/1.1 302 Found` y mostró el encabezado `x-backend: web1`. También se comprobó previamente la alternancia de solicitudes entre `web1` y `web2`.

**S. ¿Por qué `ss` desde WSL2 no muestra necesariamente las conexiones internas de Docker?**

Porque las conexiones internas se encuentran dentro de la red de la máquina virtual de Docker Desktop. La herramienta `ss` ejecutada en Ubuntu WSL2 muestra los sockets de ese entorno, no todos los sockets de la máquina virtual de Docker.

### Práctica 7: sesiones PHP con Redis

**T. ¿Por qué Redis permite que la sesión continúe aunque HAProxy envíe solicitudes a `web1` o `web2`?**

Porque ambos servidores utilizan Redis como almacenamiento compartido de sesiones. Así, la información de la sesión no depende exclusivamente del servidor web que atiende cada solicitud.

**U. ¿Qué resultado se obtuvo al probar la sesión?**

Las tres solicitudes conservaron el mismo identificador de sesión y el contador aumentó de 1 a 2 y luego a 3. Además, el backend alternó entre dos servidores diferentes.

**V. ¿Cómo se comprobó que Redis almacenó la sesión?**

Se consultó la base de datos 1 de Redis y se encontró una clave con el prefijo `PHPREDIS_SESSION`. El comando `DBSIZE` indicó que había una clave almacenada.

**W. ¿Qué relación tiene esto con la alta disponibilidad?**

El almacenamiento compartido de sesiones permite que los servidores web mantengan la continuidad de una sesión aunque el balanceador distribuya solicitudes entre diferentes instancias.

### Práctica 8: actividad de disco

**X. ¿Qué tracepoints de bloque estaban disponibles?**

Se identificaron eventos como `block_rq_issue` y `block_rq_complete`, además de otros tracepoints del subsistema de bloque. También se consultaron los campos disponibles para los dos eventos principales.

**Y. ¿Qué procesos aparecieron en el conteo de `block_rq_issue`?**

Se observaron nombres como `jbd2` y `kworker`, asociados con tareas del sistema relacionadas con el manejo de operaciones de bloque.

**Z. ¿Qué actividad se generó en los servicios?**

Se escribió un archivo de 1.000 líneas en WordPress, se almacenó un dato en Redis y se inició un guardado en segundo plano. En MariaDB se creó una base de datos y una tabla y se insertaron 500 registros.

**AA. ¿Se puede afirmar que los eventos de bloque observados corresponden directamente a cada contenedor?**

No. Debido a que Docker Desktop ejecuta los contenedores en una máquina virtual separada, los eventos registrados por `bpftrace` desde WSL2 no se pueden atribuir directamente a las escrituras internas de cada contenedor. Los resultados se presentan como actividad de bloque observada en el kernel WSL2, mientras que las operaciones de los servicios se verificaron por separado.

### Práctica 9: planificación de CPU

**AB. ¿Qué evento se utilizó para observar la planificación?**

Se utilizó el tracepoint `sched:sched_switch`, que permite contar cambios de contexto observados por el kernel.

**AC. ¿Qué procesos aparecieron en los resultados?**

Se observaron procesos y tareas del entorno WSL2, entre ellos `kworker`, `bash`, `docker.exe`, `bpftrace`, `init` y otros procesos del sistema.

**AD. ¿Qué diferencia existe entre `docker stats` y `bpftrace`?**

`docker stats` presenta el consumo de recursos por contenedor, mientras que `bpftrace` registra eventos del kernel donde se ejecuta. En este laboratorio se utilizaron ambas herramientas como perspectivas complementarias.

**AE. ¿Qué resultados se obtuvieron con `docker stats`?**

Se consultó el consumo de CPU y memoria de HAProxy, `web1`, `web2`, Redis y MariaDB. También se ejecutó `vmstat` para observar estadísticas generales del sistema WSL2.

### Práctica 10: UID/GID y permisos

**AF. ¿Cuál es el UID y GID del usuario `www-data`?**

En `web1` y `web2`, el usuario `www-data` presentó UID 33 y GID 33.

**AG. ¿Con qué usuario se ejecutan los procesos de Apache?**

El proceso principal de Apache aparece ejecutándose como `root`, mientras que los procesos secundarios o trabajadores aparecen ejecutándose como `www-data`.

**AH. ¿Qué permisos tiene el directorio de WordPress?**

El directorio `/var/www/html` pertenece a `www-data:www-data` y tiene permisos `755`.

**AI. ¿Qué permisos tiene el archivo de prueba de sesiones?**

El archivo `ebpf-session-test.php` pertenece a `www-data:www-data` y tiene permisos `644`.

**AJ. ¿Por qué es importante revisar los permisos y propietarios?**

Porque los procesos de la aplicación necesitan permisos adecuados para leer y modificar los archivos. Una configuración incorrecta puede impedir el funcionamiento de WordPress o permitir accesos innecesarios.

---

## 2. Preguntas finales de reflexión

**1. ¿Qué diferencia hay entre observar una aplicación desde sus logs y observarla desde el kernel?**

Los logs muestran información que registra la propia aplicación, mientras que la observación del kernel permite analizar eventos relacionados con procesos, llamadas al sistema, red, almacenamiento y planificación.

**2. ¿Por qué eBPF es útil en ambientes con contenedores?**

Porque permite instrumentar eventos del kernel y obtener información sobre el comportamiento del sistema sin depender únicamente de los registros de cada aplicación. Es importante considerar desde qué kernel se ejecutan las herramientas de observación.

**3. ¿Qué eventos del laboratorio corresponden a procesos?**

La ejecución de programas mediante `sched_process_exec` y los cambios de contexto mediante `sched_switch`.

**4. ¿Qué eventos corresponden a red TCP/IP?**

Las operaciones de conexión y comunicación mediante llamadas al sistema relacionadas con sockets, además de la información de red obtenida con `ss` y `docker network inspect`.

**5. ¿Qué eventos corresponden a almacenamiento?**

Los eventos del subsistema de bloque, como `block_rq_issue` y `block_rq_complete`.

**6. ¿Qué eventos corresponden al planificador de CPU?**

Los cambios de contexto registrados mediante `sched_switch`.

**7. ¿Qué información sensible podría exponerse mediante trazas eBPF?**

Se podrían exponer nombres de procesos, rutas de archivos, identificadores de usuario, información de conexiones y otros datos internos del sistema.

**8. ¿Cómo se relaciona este laboratorio con los temas de procesos, memoria, I/O, red y seguridad del sistema operativo?**

El laboratorio permitió relacionar el funcionamiento de los procesos con las llamadas al sistema, la planificación de CPU, las operaciones de almacenamiento, la comunicación de red y los permisos de los usuarios. También permitió reconocer los límites de observabilidad que se presentan al utilizar WSL2 y Docker Desktop.

---

## 3. Evidencias

> Sustituir cada nombre de imagen por la captura correspondiente. Las imágenes deben estar en una carpeta llamada `img`, ubicada junto a este archivo Markdown. Se incluyen únicamente evidencias que se realizaron o verificaron durante el laboratorio; no se deben agregar capturas de pruebas que no se ejecutaron.

### 3.1 Preparación del ambiente

**Sistema operativo y versión del kernel WSL2:**

![Sistema operativo y kernel WSL2](img/T3_01_Verificacion_Docker.png)

**Verificación de Docker y Docker Compose:**

![Verificación de Docker](img/T3_01_Verificacion_Docker.png)

**Verificación de eBPF, BTF y tracepoints disponibles:**

![Verificación de eBPF](img/T3_03_Verificacion_eBPF.png)

### 3.2 Verificación de WordPress de alta disponibilidad

**Estado de los cinco contenedores y configuración del entorno:**

![Contenedores del laboratorio](img/T3_04_Contenedores_y_Balanceo.png)

**Prueba de balanceo entre los servidores web:**

![Balanceo entre web1 y web2](img/T3_04_Contenedores_y_Balanceo.png)

**Estadísticas de HAProxy:**

![Estadísticas de HAProxy](img/T3_16_Verificacion_Final.png)

### 3.3 Práctica 1: contenedores y procesos reales

**PID, estado e imagen de cada contenedor, junto con la información del sistema:**

![Procesos y contenedores](img/T3_06_Procesos_Namespaces.png)

**Continuación de la información de procesos y namespaces:**

![Detalle de procesos y namespaces](img/T3_Evidencia_Pagina_12.png)

### 3.4 Práctica 2: creación y ejecución de procesos

**Traza del evento `exec` mediante `bpftrace`:**

![Eventos exec](img/T3_07_Eventos_Exec.png)

### 3.5 Práctica 3: llamadas al sistema

**Conteo de llamadas al sistema por proceso:**

![Conteo de syscalls](img/T3_08_Conteo_Syscalls.png)

### 3.6 Práctica 4: apertura de archivos

**Eventos `openat` observados desde Ubuntu WSL2:**

![Eventos openat](img/T3_09_Openat.png)

### 3.7 Práctica 5: `strace` y eBPF

**Resumen de llamadas al sistema y apertura de archivos con `strace`:**

![Pruebas de strace](img/T3_10_Analisis_Strace.png)

### 3.8 Práctica 6: conexiones TCP y red

**Sockets visibles desde WSL2, red Docker y conectividad hacia HAProxy:**

![Red y conectividad](img/T3_11_Red_y_Conectividad.png)

### 3.9 Práctica 7: sesiones PHP con Redis

**Tres solicitudes con el mismo identificador de sesión y contador incremental:**

![Sesiones PHP con Redis](img/T3_12_Sesiones_Redis.png)

### 3.10 Práctica 8: actividad de disco

**Tracepoints de bloque disponibles y conteo de eventos observado en WSL2:**

![Actividad de disco y generación de escrituras](img/T3_13_Actividad_Disco.png)

**Tracepoints y campos de los eventos de bloque:**

![Tracepoints de bloque](img/T3_Evidencia_Pagina_20.png)

**Verificación de las operaciones realizadas en WordPress, Redis y MariaDB:**

![Verificación de escrituras](img/T3_Evidencia_Pagina_22.png)

### 3.11 Práctica 9: planificación de CPU

**Cambios de contexto observados mediante `sched_switch`:**

![Planificación de CPU](img/T3_Evidencia_Pagina_23.png)

**Estadísticas de CPU y memoria de los contenedores y del sistema:**

![Docker stats y vmstat](img/T3_14_Planificacion_CPU.png)

### 3.12 Práctica 10: UID/GID y permisos

**Identificación de `www-data`, procesos de Apache y permisos de WordPress:**

![UID GID y permisos](img/T3_15_UID_GID_Permisos.png)

### 3.13 Verificación final del laboratorio

**Estado final de los contenedores, respuesta HTTP de WordPress y estadísticas de HAProxy:**

![Verificación final](img/T3_16_Verificacion_Final.png)

---

## 4. Conclusiones

El desarrollo del laboratorio permitió implementar y verificar una plataforma WordPress de alta disponibilidad compuesta por HAProxy, dos servidores web, Redis y MariaDB. Se comprobó que los cinco contenedores permanecieron activos y que HAProxy distribuyó las solicitudes entre `web1` y `web2`.

También se verificó el funcionamiento de herramientas de observabilidad como `bpftrace` y `strace` en Ubuntu WSL2. Se observaron eventos de ejecución de procesos, llamadas al sistema, apertura de archivos, operaciones de bloque y cambios de contexto. Además, se utilizaron `docker stats`, `vmstat`, `ss` y `docker network inspect` para complementar la información obtenida.

Una de las comprobaciones más importantes fue el uso de Redis para almacenar las sesiones PHP. Las solicitudes realizadas a través de HAProxy conservaron el mismo identificador de sesión y aumentaron el contador de forma consecutiva, aunque fueran atendidas por servidores web diferentes.

Finalmente, se identificó que el uso de Docker Desktop junto con WSL2 introduce una separación entre el kernel observado desde Ubuntu y el entorno Linux donde se ejecutan los contenedores. Por esta razón, algunas trazas no permiten atribuir directamente los eventos a los procesos internos de los contenedores. Esta limitación se tuvo en cuenta al interpretar los resultados y documentar las evidencias.
