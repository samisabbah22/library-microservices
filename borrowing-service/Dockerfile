FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY . .
RUN ./mvnw -q -DskipTests package || mvn -q -DskipTests package
EXPOSE 8083
CMD ["java","-jar","target/borrowing-service-0.0.1-SNAPSHOT.jar"]
