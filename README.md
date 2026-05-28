# Library Microservices System

Advanced Software Engineering running project implemented using Spring Boot microservices.

## Services
- API Gateway: `8080`
- User Service: `8081`
- Book Service: `8082`
- Borrowing Service: `8083`
- Catalog Service: `8084`
- Notification Service: `8085`

## Requirements
- Java 17+
- Maven
- MySQL 8+
- Docker Desktop (for deployment demo)

## Local MySQL Databases
Create these databases before running locally:
```sql
CREATE DATABASE library_users;
CREATE DATABASE library_books;
CREATE DATABASE library_borrowing;
CREATE DATABASE library_catalog;
CREATE DATABASE library_notifications;
```
Default username/password in `application.properties` is `root/root`. Change it if your MySQL password is different.

## Run Locally
Open each service folder in terminal and run:
```bash
mvn spring-boot:run
```
Start order:
1. user-service
2. book-service
3. catalog-service
4. notification-service
5. borrowing-service
6. api-gateway

## Docker Deployment
To run MySQL and all microservices with Docker:
```bash
docker compose up --build
```

## Main APIs through API Gateway
- Users: `http://localhost:8080/users`
- Books: `http://localhost:8080/books`
- Borrowing: `http://localhost:8080/borrows`
- Catalog: `http://localhost:8080/catalog`
- Notifications: `http://localhost:8080/notifications`

## Sample Workflow
1. Create a user.
2. Add a book.
3. Search catalog.
4. Borrow the book.
5. Return the book.
6. Check notifications.