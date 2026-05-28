FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY . .
RUN ./mvnw -q -DskipTests package || mvn -q -DskipTests package
EXPOSE 8085
CMD ["java","-jar","target/notification-service-0.0.1-SNAPSHOT.jar"]
