Nos descargamos grafana de: https://grafana.com/grafana/download?platform=windows y lo instalamos.

Nos descargamos prometheus server de: https://prometheus.io/download/ y lo descomprimimos en C:/

Cuando tengamos los dos programas instalados, primero tendremos que ir a prometheus y configurarlo
para que conecte con nuestro microservicio con actuator y prometheus. Para ello, vamos a la
carpeta C:\prometheus-2.32.1.windows-amd64 (donde lo descomprimimos) y abrimos el application.yml.

Una vez abierto, tenemos que añadir las siguientes líneas:

    # Details to connect Prometheus with Spring Boot actuator end point to scrap the data`
    # The job name is added as a label `job=` to any time series scraped from this config.`
    - job_name: 'spring-actuator'
   
    # Actuator end point to collect the data.
    metrics_path: '/actuator/prometheus'

    #How frequently to scape the data from the end point
    scrape_interval: 5s

    #target end point. We are using the Docker, so local host will not work. You can change it with
    #localhost if not using the Docker.
    static_configs:
    - targets: ['localhost:8080']


Como se puede observar, en metrics_path sería el path del microservicio que provee la información.

También se puede ver que en targets se indica la dirección del microservicio.


Una vez guardado el archivo, abrimos un terminal de windows y ejecutamos los siguientes comandos:

    cd C:\prometheus-2.32.1.windows-amd64
    prometheus.exe
![Command windows](https://github.com/alechamed90/gateway/blob/main/capturas/1.jpg)

Aquí vemos que el servidor está listo para recibir peticiones. **IMPORTANTE NO CERRAR EL CMD YA QUE ES EL SERVIDOR**

El siguiente paso será abrir una pestaña del navegador y poner la dirección localhost:9090 ya que en 
application.yml de prometheus se indicaba que esa era la dirección en la que se iba a lanzar.

![Web prometheus](https://github.com/alechamed90/gateway/blob/main/capturas/2.jpg)

Para asegurarnos que prometheus está bien configurado y ve bien al microservicio, que debe estar en ejecución y en el puerto 8080,
vamos a status y targets.

![Status->Target](https://github.com/alechamed90/gateway/blob/main/capturas/3.jpg) 
![Ventana de target](https://github.com/alechamed90/gateway/blob/main/capturas/4.jpg)

Como vemos, ve a localhost:8080/actuator/prometheus.

Ahora vamos a probar a ejecutar una métrica y ver su gráfica, por ejemplo la métrica process_cpu_usage.
Para ello volvemos a la ventana anterior, escribimos esa métrica, pulsamos execute y graph.

![Métrica de prueba](https://github.com/alechamed90/gateway/blob/main/capturas/5.jpg)