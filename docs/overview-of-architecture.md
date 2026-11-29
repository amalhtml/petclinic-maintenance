# Preliminary Software Architecture and Module Structure

## Scope and architectural style

This project is a server-rendered Spring Boot application based on Spring PetClinic. Its Java code is organized primarily by business feature (owner/pet/visit and veterinarian), rather than as a strict set of application-wide controller, service, and persistence packages. Within those feature packages, MVC controllers, JPA domain entities, and Spring Data repository interfaces are colocated.

The application has recognizable presentation, domain, and persistence responsibilities, but the separation is lightweight: controllers commonly call repositories directly. There is no dedicated service package in `src/main/java` in the inspected source tree. Spring Boot supplies dependency injection and MVC/JPA integration.

## Architectural layers

### Web and presentation layer

Spring MVC controllers accept HTTP requests, bind form values, perform request-level validation and navigation, and either populate a model for a Thymeleaf page or return a redirect/response body. The owner workflows are handled by `OwnerController`, `PetController`, and `VisitController`; veterinarian pages and the JSON-style `/vets` resource are handled by `VetController`. General routes include `WelcomeController` and `CrashController`.

Thymeleaf templates are under `src/main/resources/templates`, grouped into `owners`, `pets`, and `vets`, with shared fragments under `templates/fragments`. Static CSS, images, and fonts are under `src/main/resources/static`. Localized message bundles are under `src/main/resources/messages`.

### Domain and validation layer

JPA entities model the clinic concepts and their relationships. `Owner` extends the shared `Person` model and contains a collection of pets. `Pet` has a `PetType` and a collection of visits. `Visit` represents a dated visit associated with a pet through the pet's collection. `Vet` extends `Person` and has specialties. These relationships and table mappings are expressed through Jakarta Persistence annotations.

`model` supplies mapped superclasses: `BaseEntity` provides an identity and new-entity check; `NamedEntity` adds a name; and `Person` adds first and last names. Jakarta Bean Validation annotations on entities and `PetValidator` enforce input rules. `PetTypeFormatter` converts between submitted pet-type values and domain objects for MVC binding.

### Persistence layer

Repository interfaces use Spring Data. `OwnerRepository` extends `JpaRepository` and declares owner search by last-name prefix; `PetTypeRepository` supplies pet types; `VetRepository` uses Spring Data's `Repository` abstraction and declares veterinarian list queries. Spring Data JPA implements these interfaces at runtime. The controllers use repositories directly, and entity mappings describe persistence relationships.

SQL schema and seed data are supplied under `src/main/resources/db/h2`, `db/mysql`, and `db/postgres`. The default configuration selects H2; MySQL and PostgreSQL configurations are available through Spring profiles and their respective `application-*.properties` files.

### Configuration and cross-cutting concerns

`PetClinicApplication` is the Spring Boot entry point and enables component scanning/autoconfiguration from the application package. `PetClinicRuntimeHints` provides runtime hints for supported native-image processing. The `system` package contains `WebConfiguration` for locale resolution and language switching, and `CacheConfiguration` for enabling/configuring the JCache-backed `vets` cache. `VetRepository` marks veterinarian reads as read-only transactions and caches its list queries.

## Package and module breakdown

| Package or area | Main responsibilities and representative components |
| --- | --- |
| `org.springframework.samples.petclinic` | Application bootstrap (`PetClinicApplication`), runtime hints, and root package metadata. |
| `...model` | Shared mapped superclasses: `BaseEntity`, `NamedEntity`, and `Person`. |
| `...owner` | Owner, pet, pet type, and visit domain; owner/pet/visit controllers; owner and pet-type repositories; pet validation and type formatting. |
| `...vet` | Veterinarian and specialty domain; `VetController`, `VetRepository`, and `Vets` response wrapper. |
| `...system` | Welcome and crash endpoints; MVC localization and caching configuration. |
| `src/main/resources/templates` | Server-rendered Thymeleaf views and reusable page fragments. |
| `src/main/resources/static` and `src/main/scss` | Browser assets and SCSS sources (with generated CSS in static resources). |
| `src/main/resources/db` and root properties | Database schemas/seed data and H2/MySQL/PostgreSQL runtime settings. |
| `src/test/java` and `src/test/jmeter` | Unit, MVC, integration/concurrency tests, and a JMeter plan. |
| `k8s`, `docker-compose.yml` | Containerized database and Kubernetes deployment configuration. |

## Component dependencies and representative flows

At startup, `PetClinicApplication` initializes the Spring context. Component scanning discovers controllers, repositories, and configuration. Spring MVC dispatches requests to controllers; Thymeleaf renders view names returned by page controllers.

For owner workflows, `OwnerController` depends on `OwnerRepository`. `PetController` depends on `OwnerRepository` and `PetTypeRepository`, while `VisitController` depends on `OwnerRepository`. These controllers load and update the owner aggregate and its associated pets/visits; repository calls persist changes through Spring Data JPA. The view layer then displays owner details or the relevant forms/results.

For veterinarian listings, `VetController` depends on `VetRepository`. The repository reads `Vet` entities, and its cache annotations use the `vets` cache configured by `CacheConfiguration`. The controller returns either the `vets/vetList` Thymeleaf view or a `Vets` wrapper as a response body.

The broad dependency direction is therefore: browser/request → MVC controller → repository interface → Spring Data JPA/JPA mapping → selected relational database; responses return through a Thymeleaf template or serialized response object. Controllers also depend on domain types and validation/binding helpers. Shared model classes are inherited by feature entities. Configuration supports the framework mechanisms but is not a business-service layer.

## Build and runtime context

The repository includes both Maven and Gradle build definitions and wrapper scripts. The source targets Java 17 and uses Spring Boot. The application is configured for server-rendered HTML, with H2 as the default database and profile-specific MySQL/PostgreSQL options. `docker-compose.yml` and `k8s/` support local database/container and deployment workflows.

## Preliminary observations

This is a compact, feature-oriented monolithic application with conventional Spring MVC and Spring Data JPA components. Its package boundaries make the owner and veterinarian features easy to locate, while common persistence fields are centralized in `model`. Because controllers call repositories directly, request coordination and some application behavior reside in controllers; the inspected structure does not show a separate service layer. This description is a source-structure overview, not a runtime or test assessment.
