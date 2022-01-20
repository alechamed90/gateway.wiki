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

Aquí vemos que el servidor está listo para recibir peticiones.

El siguiente paso será abrir una pestaña del navegador y poner la dirección localhost:9090 ya que en 
application.yml de prometheus se indicaba que esa era la dirección en la que se iba a lanzar.

