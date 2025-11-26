# Improved Dockerfile to place jar at a stable path and allow overriding the jar name
FROM openjdk:22-jdk-slim

WORKDIR /app

ARG JAR_FILE=target/feedback-service-application-1.0.0.jar
COPY ${JAR_FILE} /app/app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
