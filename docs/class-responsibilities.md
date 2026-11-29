# Important Classes and Responsibilities

## 1. Introduction

This document describes the important classes in the Spring PetClinic application and their respective responsibilities. It explains the main purpose of each class, its functionality, important methods, and interactions with other classes. These classes work together to support the application's main features, including owner management, pet management, visit recording, and veterinarian information.

## 2. Application Entry Point

### 2.1 `PetClinicApplication`

1. **Main purpose:** Serves as the main entry point for starting the Spring Boot application.
2. **What it does:** Enables Spring Boot auto-configuration and component scanning. It also imports runtime hints required for native-image support.
3. **Important method:**
   - `main(String[] args)`: Calls `SpringApplication.run(...)` to launch the application.
4. **Interactions:** Uses `PetClinicRuntimeHints` to register runtime hints and starts the Spring Boot application.

**Source:** `PetClinicApplication.java`

## 3. Controllers

Controllers handle incoming web requests and manage the application's main operations.

### 3.1 `OwnerController`

1. **Main purpose:** Handles owner-related operations in the application.
2. **What it does:** Allows users to create owners, edit owner information, search for owners by last name, and view owner details.
3. **Important methods:**
   - `findOwner(...)`: Loads an existing owner or creates a new owner when no owner ID is provided.
   - `processCreationForm(...)`: Handles the submission and saving of a new owner's information.
   - `processFindForm(...)`: Processes owner searches and handles paginated results.
   - `processUpdateOwnerForm(...)`: Handles updating existing owner information.
   - `showOwner(...)`: Retrieves and displays an owner's details.
4. **Interactions:** Uses `OwnerRepository` to retrieve and save owner information. It also passes `Owner` objects to Thymeleaf templates for displaying web pages.

**Source:** `OwnerController.java`

### 3.2 `PetController`

1. **Main purpose:** Handles adding and editing pets belonging to an owner.
2. **What it does:** Retrieves available pet types, loads owner and pet information, validates submitted pet details, and saves changes.
3. **Important methods:**
   - `populatePetTypes()`: Retrieves available pet types for the pet form.
   - `findOwner(...)`: Retrieves the owner associated with the pet.
   - `findPet(...)`: Retrieves an existing pet or returns a new `Pet` object when no pet ID is provided.
   - `initPetBinder(...)`: Registers `PetValidator` for validating pet form submissions.
   - `processCreationForm(...)`: Handles adding a new pet to an owner.
   - `processUpdateForm(...)`: Handles updating an existing pet.
   - `updatePetDetails(...)`: Updates the existing pet's name, birth date, and type.
4. **Interactions:** Uses `OwnerRepository` and `PetTypeRepository` for data access. It also uses `PetValidator` for pet validation. `PetTypeFormatter` supports the conversion of pet type values during form binding.

**Source:** `PetController.java`

### 3.3 `VisitController`

1. **Main purpose:** Handles recording visits associated with pets.
2. **What it does:** Retrieves the owner and pet information, prepares a new visit, validates the submitted visit details, and saves the visit.
3. **Important methods:**
   - `loadPetWithVisit(...)`: Loads the owner and pet, creates a new `Visit`, and associates it with the pet.
   - `minVisitDate()`: Provides tomorrow's date as the minimum selectable date in the visit form.
   - `initNewVisitForm()`: Displays the form for recording a new visit.
   - `processNewVisitForm(...)`: Processes the submitted visit information, checks the visit date, and saves the changes.
4. **Interactions:** Uses `OwnerRepository` to retrieve and save owner information. It also works with `Owner`, `Pet`, and `Visit` entities.

**Source:** `VisitController.java`

### 3.4 `VetController`

1. **Main purpose:** Handles displaying veterinarian information.
2. **What it does:** Provides a paginated HTML list of veterinarians and a separate endpoint that returns veterinarian information as a response body.
3. **Important methods:**
   - `showVetList(...)`: Handles `GET /vets.html` and displays five veterinarians per page.
   - `findPaginated(...)`: Creates the page request for retrieving veterinarian records.
   - `showResourcesVetList(...)`: Handles `GET /vets` and returns veterinarian information through a `Vets` wrapper.
4. **Interactions:** Uses `VetRepository` to retrieve veterinarian records and passes the results to Thymeleaf views or the response body for serialization.

**Source:** `VetController.java`

### 3.5 `CrashController`

1. **Main purpose:** Demonstrates the application's error-handling behaviour.
2. **What it does:** Deliberately triggers a runtime exception to demonstrate how the application handles an unexpected error.
3. **Important method:**
   - `triggerException()`: Handles `GET /oups` and deliberately throws a `RuntimeException`.
4. **Interactions:** Does not directly interact with other application controllers or repositories. The exception is handled by the application's error-handling mechanism.

**Source:** `CrashController.java`

## 4. Repositories

Repositories provide access to application data stored in the database.

### 4.1 `OwnerRepository`

1. **Main purpose:** Provides database access for owner records.
2. **What it does:** Retrieves owner information, searches owners by last-name prefix, and supports saving and updating owner records.
3. **Important methods:**
   - `findByLastNameStartingWith(...)`: Retrieves owners whose last names begin with the specified text, with pagination support.
   - `findById(...)`: Retrieves an owner using their ID and returns an `Optional<Owner>`.
   - `save(...)`: Saves an owner record.
   - `saveAndFlush(...)`: Saves an owner and immediately flushes the changes to the database.
4. **Interactions:** Used by `OwnerController`, `PetController`, and `VisitController` to access and manage owner-related data. It extends Spring Data JPA's `JpaRepository`.

**Source:** `OwnerRepository.java`

### 4.2 `VetRepository`

1. **Main purpose:** Provides database access for veterinarian records.
2. **What it does:** Retrieves veterinarian information, either as a complete list or as paginated results.
3. **Important methods:**
   - `findAll()`: Retrieves all veterinarian records.
   - `findAll(Pageable)`: Retrieves veterinarian records according to the requested page.
4. **Interactions:** Used by `VetController` to retrieve veterinarian information. Both methods are configured as read-only transactions and use the `@Cacheable("vets")` annotation to cache their results.

**Source:** `VetRepository.java`

## 5. Form and Configuration Classes

These classes support form validation, data conversion, caching, and web configuration.

### 5.1 `PetValidator`

1. **Main purpose:** Validates submitted `Pet` objects.
2. **What it does:** Checks that the pet name is not blank, does not exceed 30 characters, that a pet type is provided for new pets, and that a birth date is entered.
3. **Important methods:**
   - `validate(...)`: Performs validation on the submitted pet information.
   - `supports(...)`: Determines whether the validator supports the `Pet` class and its compatible subclasses.
4. **Interactions:** Registered through `PetController.initPetBinder(...)` to validate pet information submitted through forms.

**Source:** `PetValidator.java`

### 5.2 `PetTypeFormatter`

1. **Main purpose:** Converts between `PetType` objects and text values used in forms.
2. **What it does:** Displays a pet type as text and converts submitted text into the corresponding `PetType` object.
3. **Important methods:**
   - `print(...)`: Returns the name of a pet type for display.
   - `parse(...)`: Searches for a matching pet type using the submitted text and returns the corresponding object.
4. **Interactions:** Uses `PetTypeRepository` to retrieve pet types and supports Spring MVC form data binding.

**Source:** `PetTypeFormatter.java`

### 5.3 `CacheConfiguration`

1. **Main purpose:** Enables and configures application caching.
2. **What it does:** Creates a JCache cache named `vets` and enables cache statistics.
3. **Important methods:**
   - `petclinicCacheConfigurationCustomizer()`: Customises the cache configuration and creates the `vets` cache.
   - `cacheConfiguration()`: Provides the cache configuration with statistics enabled.
4. **Interactions:** Supports the caching functionality used by `VetRepository` through the `@Cacheable("vets")` annotation.

**Source:** `CacheConfiguration.java`

### 5.4 `WebConfiguration`

1. **Main purpose:** Configures language selection and locale management for the application.
2. **What it does:** Stores the selected language in the user's session and allows the language to be changed through the `lang` request parameter.
3. **Important methods:**
   - `localeResolver()`: Creates a session-based locale resolver with English as the default language.
   - `localeChangeInterceptor()`: Configures the interceptor that detects language changes through the `lang` parameter.
   - `addInterceptors(...)`: Registers the locale-changing interceptor for application requests.
4. **Interactions:** Uses Spring MVC's locale resolver and interceptor mechanisms to manage language selection across the application.

**Source:** `WebConfiguration.java`

## 6. Domain Entities

Domain entities represent the main data objects managed by the Spring PetClinic application.

### 6.1 `Owner`

1. **Main purpose:** Represents a clinic customer or pet owner.
2. **What it does:** Stores the owner's personal and contact information, including address, city, and telephone number. It also maintains a collection of pets belonging to the owner.
3. **Important methods:**
   - `addPet(...)`: Adds a pet to the owner's collection while preventing duplicate pets.
   - `getPet(...)`: Retrieves a pet using its ID or name.
   - `addVisit(...)`: Adds a visit to a particular pet belonging to the owner.
4. **Interactions:** Contains a one-to-many relationship with `Pet`. Owner records are retrieved and saved through `OwnerRepository`.

**Source:** `Owner.java`

### 6.2 `Pet`

1. **Main purpose:** Represents a pet belonging to an owner.
2. **What it does:** Stores pet information, including its name, birth date, pet type, and visit history.
3. **Important methods:**
   - `getBirthDate()` and `setBirthDate(...)`: Retrieve and update the pet's birth date.
   - `getType()` and `setType(...)`: Retrieve and update the pet's type.
   - `getVisits()`: Retrieves the pet's visit history.
   - `addVisit(...)`: Adds a new visit to the pet's visit collection.
4. **Interactions:** Belongs to an `Owner`, has a relationship with `PetType`, and maintains a collection of `Visit` records.

**Source:** `Pet.java`

### 6.3 `Visit`

1. **Main purpose:** Represents a visit associated with a pet.
2. **What it does:** Stores information about a pet's visit, including the visit date and description. Its default constructor sets the visit date to tomorrow.
3. **Important methods:**
   - `getDate()` and `setDate(...)`: Retrieve and update the visit date.
   - `getDescription()` and `setDescription(...)`: Retrieve and update the visit description.
4. **Interactions:** Associated with a `Pet` through a one-to-many relationship, allowing each pet to maintain multiple visit records.

**Source:** `Visit.java`

### 6.4 `Vet`

1. **Main purpose:** Represents a veterinarian in the clinic.
2. **What it does:** Stores veterinarian information and maintains their professional specialties.
3. **Important methods:**
   - `getSpecialties()`: Retrieves the veterinarian's specialties.
   - `getNrOfSpecialties()`: Returns the number of specialties associated with the veterinarian.
   - `addSpecialty(...)`: Adds a specialty to the veterinarian.
4. **Interactions:** Retrieved through `VetRepository` and used by `VetController` to display veterinarian information. It also has a many-to-many relationship with `Specialty`.

**Source:** `Vet.java`

## 7. Summary

The important classes in Spring PetClinic work together to support the application's main functionalities. Controllers handle incoming requests and application operations, repositories provide database access, and domain entities represent the data managed by the system. Supporting classes such as validators, formatters, and configuration classes provide additional functionality for data validation, form processing, caching, and language selection.

Together, these classes form the foundation of the Spring PetClinic application.