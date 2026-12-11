# nassab

A lightweight Spring Boot microservice for customer fraud checks, built as a sample project for practicing CI/CD build and test automation with a Jenkins pipeline.

## Tech Stack
- **Java 17** & **Spring Boot 2.7.6** (Spring Web, Spring Data MongoDB, Spring Boot Test)
- **Maven** (with Maven Wrapper `mvnw` / `mvnw.cmd`)
- **MongoDB** (stores fraud-check history)
- **Lombok**

## Project Structure
```
nassab/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/java/com/example/nassab/
    │   ├── NassabApplication.java
    │   ├── NassabController.java            # REST endpoint
    │   ├── CheckIsFraudCustomerService.java # Fraud-check business logic
    │   ├── FraudCheckHistory.java           # MongoDB document model
    │   ├── FraudCheckHistoryRepo.java       # MongoDB repository
    │   └── FraudCheckResponse.java          # API response DTO
    ├── main/resources/application.yml
    └── test/java/com/example/nassab/
```

## API Endpoint
The service runs on port `8081`.

- **`GET /api/v1/fraud/{customerId}`**
  Records a fraud-check entry for the given `customerId` in MongoDB and returns the fraud-check result.

## Build & Run Locally

```bash
cd nassab

# Build the JAR and run tests
./mvnw clean package

# Run the application
./mvnw spring-boot:run
```

*(On Windows cmd, use `mvnw.cmd` instead of `./mvnw`.)*

## CI/CD Usage
Designed to be pulled by a Jenkins pipeline that builds the Maven project (`mvn clean package` / `./mvnw clean package`) inside the `nassab/` directory and produces the runnable JAR artifact.
