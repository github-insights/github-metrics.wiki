# Overview

As of this moment the Java application is deployed through the AWS App Runner, which means its deployed as a container. This containerized service then shares its data with a Prometheus database which then in turn shares the data with Grafana. The grafana instance will be hosted by [Grafana Cloud](https://grafana.com).

## Building the Image

The docker image is very simple built from the `openjdk:21` image, inserting the application jar as well as the `application.yaml`. Its then run with a parameter so that the `application.yaml` is correctly picked up by the jar.

Currently I have found no way to have the App Runner run images from other places except AWS CR. This in combination with the fact that 

```Dockerfile
FROM openjdk:21-jdk
LABEL org.opencontainers.image.source=https://github.com/github-insights/github-metrics
VOLUME /tmp
ARG JAR_FILE
COPY app/config/application.yml application.yml
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar", "-Dspring.config.location=/application.yml", "/app.jar"]
```

