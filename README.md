# Spring Boot + Docker Beginner Cheat Sheet

# ================================

# 1. JAR & SPRING BOOT BASICS

# ================================

# JAR = Java ARchive

# A single runnable file that contains:

# - Your compiled Java code

# - Spring Boot framework

# - Embedded Tomcat

# - All dependencies

# Build JAR using Maven

mvn clean package   # Compiles code and creates JAR inside /target

# Run Spring Boot JAR locally

java -jar target/dt-app-0.0.1-SNAPSHOT.jar   # Starts the app

# ================================

# 2. APPLICATION.PROPERTIES

# ================================

spring.application.name=dt-app   # Name of the Spring Boot application

# Disable DB auto-config (use when DB is not needed)

spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration

server.port=8000   # Port where Spring Boot runs INSIDE the container

# ================================

# 3. DOCKERFILE (SIMPLE)

# ================================

FROM eclipse-temurin:17-jre       # Base image with Java 17 (runtime only)

WORKDIR /app                     # Set working directory inside container

COPY target/*.jar app.jar        # Copy built JAR into container

EXPOSE 8000                      # Document the port the app listens on

ENTRYPOINT ["java", "-jar", "app.jar"]  # Command to start Spring Boot

# ================================

# 4. DOCKER BUILD & RUN

# ================================

# Build Docker image

docker build -t dt-app .          # Creates Docker image named dt-app

# Run container (same host & container port)

docker run -d --name dt-app-con -p 8000:8000 dt-app

# hostPort:containerPort

# Run container (different host port)

docker run -d --name dt-app-con -p 9000:8000 dt-app

# Access via [http://localhost:9000](http://localhost:9000)

# ================================

# 5. PORT MAPPING RULE (IMPORTANT)

# ================================

# server.port = containerPort

# docker -p hostPort:containerPort

# Example:

# server.port=8000

# docker -p 9000:8000

# ================================

# 6. DOCKER COMMANDS (DAILY USE)

# ================================

docker images        # List Docker images

docker ps            # List running containers

docker ps -a         # List all containers

docker logs dt-app-con   # View application logs inside container

docker stop dt-app-con   # Stop container

docker rm dt-app-con     # Remove container

# ================================

# 7. DEBUG CHECKLIST

# ================================

# If app not accessible:

# 1. docker ps  -> container running?

# 2. docker logs <container> -> which port is Tomcat using?

# 3. server.port matches EXPOSE?

# 4. docker -p mapping correct?

# ================================

# 8. GOLDEN RULES (MEMORIZE)

# ================================

# 1. Docker runs JAR files, not source code

# 2. server.port must match container port

# 3. hostPort can be anything

# 4. EXPOSE is documentation, not port opening

# 5. Logs = docker logs
