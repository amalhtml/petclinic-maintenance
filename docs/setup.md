# Setup and System Overview

## Selected system and overview
- Name: Spring PetClinic
- Upstream repository: https://github.com/spring-projects/spring-petclinic
- Group repository: https://github.com/amalhtml/petclinic-maintenance
- Developer: Spring Projects community (original open-source project)
- Licence: Apache License 2.0 (LICENSE.txt)
- Number of classes: 25 Java source files in src/main/java (excluding the 5 package-info.java files and excluding tests); 3 of them are interfaces (the repositories)
  (JaCoCo reports 22 analysed bytecode classes because the 3 repository interfaces contain no executable code)
  (JaCoCo reports 22 analysed bytecode classes; it does not count interfaces without code, such as the repository interfaces)

## Environment
- Java: 17.0.12 (Oracle JDK 17 LTS); project requires Java 17 (java.version in pom.xml) 
- Build tool: Maven (Maven Wrapper, ./mvnw)
- Framework: Spring Boot 4.1.0 (Spring Framework 7.0.8)
- Web server: embedded Apache Tomcat 11.0.22, port 8080
- ORM: Hibernate ORM 7.4.1.Final, Spring Data JPA, HikariCP connection pool
- Database: H2 2.4.240 in-memory (default); MySQL and PostgreSQL profiles available
- View layer: Thymeleaf
- Other dependencies: Spring Web MVC, Validation, Cache, Actuator (13 endpoints exposed), Spring Boot DevTools, JaCoCo 0.8.15 (test coverage)

## Build and run
1. Open the project folder (the one containing pom.xml) in VS Code.
2. Build and test: ./mvnw clean package
3. Run: ./mvnw spring-boot:run (or run PetClinicApplication.java from VS Code)
4. Open http://localhost:8080
- If port 8080 is busy: ./mvnw spring-boot:run "-Dspring-boot.run.arguments=--server.port=8081"

## Baseline (before any changes)
- Date: 24 Nov 2026
- Command: ./mvnw clean package
- Result: BUILD SUCCESS
- Tests run: 79, Failures: 0, Errors: 0, Skipped: 2
- Skipped tests: the MySQL and PostgreSQL integration tests (MySqlIntegrationTests, PostgresIntegrationTests). They use Testcontainers and skip themselves when Docker is not available. Docker is not installed or running on the test machine.
- Application startup: 6.68 seconds, H2 in-memory database, no startup errors.

## Issues encountered
1. Maven build failed with UnsupportedClassVersionError (class file version 61.0 vs 52.0).
   - Cause: Maven was running on Java 8. The system JAVA_HOME variable pointed to JRE 1.8.0_471, but the project needs Java 17.
   - Fix: installed JDK 17 and set JAVA_HOME (user environment variable) to the JDK 17 folder, then restarted VS Code. Verified with java -version (17.0.12).
2. The first JAVA_HOME value was entered incorrectly (it included PowerShell syntax, $env:JAVA_HOME = "..."), so it was ignored. Fix: the variable must contain only the folder path.
3. The application logged a stack trace (CrashController.triggerException) after the Error page was opened. This is intentional: PetClinic includes the Error page to demonstrate exception handling, so it is not a defect.

## System overview
- Purpose: sample veterinary clinic management application.
- Intended users: clinic staff (receptionists and vets).
- Major functions: find owners by last name; add and edit owners; add and edit pets (with pet types); record visits; list veterinarians and their specialties.
- Structure: Spring MVC web application with server-rendered Thymeleaf views.
  - Packages: owner (Owner, Pet, PetType, Visit, their controllers and repositories, validator and formatter), vet (Vet, Specialty, Vets, VetController, VetRepository), model (BaseEntity, NamedEntity, Person), system (configuration, WelcomeController, CrashController).
  - Layers: Controller -> Repository (Spring Data JPA) -> Entity -> database. There is no separate service layer.
  - Entry point: PetClinicApplication.java.
- Tests: 20 test files under src/test (unit tests, MVC controller tests, integration tests).