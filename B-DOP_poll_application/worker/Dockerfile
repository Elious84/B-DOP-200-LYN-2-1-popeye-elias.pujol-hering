FROM maven:3.9.6-eclipse-temurin-21-alpine as builder
WORKDIR /app
COPY pom.xml .
COPY src /app/src
RUN mvn dependency:resolve
RUN mvn package
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/worker-jar-with-dependencies.jar /app/worker.jar
CMD ["java", "-jar", "/app/worker.jar"]
