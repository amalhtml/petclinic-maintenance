# AI-Assisted Program Comprehension: Spring PetClinic

Course: SWE4351 / SSW4351 | Assignment 1, Task 3
System: Spring PetClinic (Java 17, Spring Boot 4.1.0), baseline tag `v0-baseline`

| Section | Task | Owner |
|---|---|---|
| 2, 3 | Main functionalities and major components | Amal |
| 4 | Important classes and responsibilities | <Zeti> |
| 5 | Execution path (Find Owner) | <Alia> |
| 6 | Relationships and dependencies | Nureen |
| 7 | Architecture overview | <Nabilah> |
| 8, 9, 10 | Verification, AI error, AI usage record | everyone |

---

## 1. Approach
AI tool(s) used: GitHub CoPilot. Each AI statement was checked against the source code (file and method) and, where possible, against runtime behaviour (running the app, breakpoints). Unverified statements were removed. All prompts and answers are in section 9.

## 2. Main functionalities (owner: Amal)
| Functionality | URL (method) | Handler | Verified |
|---|---|---|---|
| Welcome page | GET `/` | `WelcomeController.welcome()` | [ ] |
| Find owners form | GET `/owners/find` | `OwnerController.initFindForm()` | [ X] |
| Search owners by last-name prefix; blank search lists owners (5 per page) | GET `/owners?lastName={prefix}&page={n}` | `OwnerController.processFindForm()` | [ ] |
| Add owner | GET, POST `/owners/new` | `OwnerController.initCreationForm()`, `processCreationForm()` | [X] |
| View owner, pets, and visit history | GET `/owners/{ownerId}` | `OwnerController.showOwner()` | [X] |
| Edit owner | GET, POST `/owners/{ownerId}/edit` | `OwnerController.initUpdateOwnerForm()`, `processUpdateOwnerForm()` | [X] |
| Add pet to an owner | GET, POST `/owners/{ownerId}/pets/new` | `PetController.initCreationForm()`, `processCreationForm()` | [X] |
| Edit an owner's pet | GET, POST `/owners/{ownerId}/pets/{petId}/edit` | `PetController.initUpdateForm()`, `processUpdateForm()` | [X] |
| Record a visit for a pet | GET, POST `/owners/{ownerId}/pets/{petId}/visits/new` | `VisitController.initNewVisitForm()`, `processNewVisitForm()` | [ ] |
| List veterinarians (paged HTML) | GET `/vets.html?page={n}` | `VetController.showVetList()` | [X] |
| Retrieve veterinarians as a response body | GET `/vets` | `VetController.showResourcesVetList()` | [X] |
| Deliberate error-handling demonstration | GET `/oups` | `CrashController.triggerException()` | [X] |
| Change display language (remembered in session) | Any URL with `?lang={locale}` | `WebConfiguration.localeChangeInterceptor()` | [X] |

Intended users are clinic staff. The app supports owner, pet, and visit record management, plus viewing veterinarian information.

Key source: [`OwnerController`](src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java), [`PetController`](src/main/java/org/springframework/samples/petclinic/owner/PetController.java), [`VisitController`](src/main/java/org/springframework/samples/petclinic/owner/VisitController.java), [`VetController`](src/main/java/org/springframework/samples/petclinic/vet/VetController.java), and [`WelcomeController`](src/main/java/org/springframework/samples/petclinic/system/WelcomeController.java). Views: [`owners/`](src/main/resources/templates/owners/) and [`vets/`](src/main/resources/templates/vets/).

## 3. Major components (owner: Amal)
Base package: `org.springframework.samples.petclinic`

| Package / area | Main contents | Responsibility | Verified |
|---|---|---|---|
| Root package | `PetClinicApplication`, `PetClinicRuntimeHints` | Starts Spring Boot and registers runtime hints for native-image resource/reflection access. |[X] |
| `model` | `BaseEntity`, `NamedEntity`, `Person` | Shared persistence and validation fields inherited by domain entities (ID, name, first/last name). | [X] |
| `owner` | `Owner`, `Pet`, `PetType`, `Visit`; `OwnerController`, `PetController`, `VisitController`; `OwnerRepository`, `PetTypeRepository`; `PetValidator`, `PetTypeFormatter` | Owner/pet/visit domain and web workflows, persistence access, and pet form binding/validation. Controllers call repositories directly; there is no production service layer. | [X] |
| `vet` | `Vet`, `Specialty`, `Vets`; `VetController`; `VetRepository` | Veterinarian and specialty data; paged HTML listing and a serialized vets endpoint. Repository results use the `vets` cache. | [X]|
| `system` | `WelcomeController`, `CrashController`, `CacheConfiguration`, `WebConfiguration` | Home page, intentional error demonstration, cache setup, and locale configuration. | [X] |
| `src/main/resources` | `templates/`, `db/`, `messages/`, `static/`, application properties | Thymeleaf views, database schema/seed scripts and profile settings, translations, and static assets. |[X] |

## 4. Important classes and responsibilities (owner: <name>)
| Class | Responsibility | Verified |
|---|---|---|
| PetClinicApplication | Spring Boot main class, starts the app | [ ] |
| OwnerController | Owner CRUD and search; calls OwnerRepository directly | [ ] |
| PetController | Add and edit pets; uses PetTypeRepository, PetValidator | [ ] |
| VisitController | Add a visit to a pet | [ ] |
| VetController | Vet list (paged HTML and data endpoint) | [ ] |
| OwnerRepository | Spring Data JPA: findByLastNameStartingWith (paged), findById | [ ] |
| VetRepository | Vet queries, annotated @Cacheable("vets") | [ ] |
| Owner, Pet, Visit, Vet | JPA entities (tables owners, pets, visits, vets) | [ ] |
| PetValidator | Validates pet name (required, max 30), type, birth date | [ ] |
| PetTypeFormatter | Converts between PetType and text in forms | [ ] |
| CacheConfiguration | Enables caching and creates the "vets" cache | [ ] |
| WebConfiguration | Session locale resolver and ?lang interceptor | [ ] |
| CrashController | Throws an exception on purpose (/oups) | [ ] |

## 5. Execution path: Find Owner (owner: Zeti )
1. `GET /owners/find` calls `OwnerController.initFindForm()` and renders `owners/findOwners`.
2. The form submits `GET /owners`, which calls `OwnerController.processFindForm(...)`.
3. It reads `lastName` (null becomes empty string, whitespace stripped).
4. `findPaginatedForOwnersLastName(page, lastName)` builds a `PageRequest` (page size 5) and calls `OwnerRepository.findByLastNameStartingWith(lastName, pageable)`.
5. Spring Data JPA runs the query on the H2 database and returns `Page<Owner>`.
6. Outcomes:
   - invalid page number: redirect to page 1;
   - no result: rejects the field `lastName` with "not found" and returns to `owners/findOwners`;
   - exactly one result: `redirect:/owners/{id}`, which shows the owner details view;
   - several results: `addPaginationModel` adds `listOwners`, `currentPage`, `totalPages`, `totalItems` and renders `owners/ownersList`.
7. Thymeleaf renders the HTML and it is returned to the browser.

Runtime evidence: breakpoint in `processFindForm`, search "Davis". Screenshot: <attach>.

## 6. Relationships and dependencies (owner: Nureen)
- Controller -> Repository -> Entity -> Database (no service layer).
- Entity inheritance: `Owner` and `Vet` extend `Person`; `Person`, `Visit` extend `BaseEntity`; `Pet`, `PetType`, `Specialty` extend `NamedEntity`; `NamedEntity` extends `BaseEntity`.
- Entity associations: `Owner` has many `Pet` (OneToMany); `Pet` has one `PetType` (ManyToOne) and many `Visit` (OneToMany); `Vet` has many `Specialty` (ManyToMany via `vet_specialties`).
- `PetController` depends on `OwnerRepository`, `PetTypeRepository`, `PetValidator`.
- `VetRepository` results are cached ("vets") through `CacheConfiguration`.
- External: Spring MVC, Spring Data JPA, Hibernate, Thymeleaf, H2, Actuator, JaCoCo.
Verify each by opening the class (F12 on the type, Shift+F12 for references).

## 7. Architecture overview (owner: <name>)
```mermaid
flowchart LR
  B[Browser] --> C[Controllers: Owner, Pet, Visit, Vet, Welcome, Crash]
  C --> R[Repositories: Owner, PetType, Vet]
  R --> E[Entities: Owner, Pet, Visit, Vet...]
  E --> D[(H2 database)]
  C --> V[Thymeleaf templates]
```
Style: layered Spring MVC application (presentation, data access, domain). Entry point: `PetClinicApplication`.

## 8. Prompts used (summary; full answers in section 9)
1. Explain what this application does and list its major components.

2. List the important classes and each class's responsibility.
3. Trace the Find Owner flow from request to database and back. Name every class and method.
4. Which components depend on which? Describe the architecture and layers.

## 9. AI usage record
| # | Tool | Purpose | Prompt | AI Answer (Summary) | How Verified | Corrections |
|---|---|---|---|---|---|---|
| 1 | GitHub Copilot Chat | Identify application functionalities and URLs | Explain what this application does and list its main functionalities with their URLs. | Identified the main functionalities, including owner management, pet management, visit registration, veterinarian listing, and language switching. | Checked the controller mappings in `OwnerController.java`, `PetController.java`, `VisitController.java`, `VetController.java`, and `WelcomeController.java`. | Pending source-code verification. |
| 2 | GitHub Copilot Chat | Identify major packages and components | List the major packages and components and explain each one's responsibility. | Identified the main packages: root, `model`, `owner`, `vet`, and `system`, together with their responsibilities. | Checked the `package-info.java` files and the corresponding Java classes. | Pending verification of package contents and resource folders. |

## 10. AI error found and corrected
Only fill this with something that actually happened.
- AI said:
- How we found it (file, method, line; runtime check):
- What the code actually does:
- Corrected statement:

Candidates to test: the AI claims a service layer exists (there is none in `src/main`; a `service` package exists only in `src/test` as `ClinicServiceTests`); wrong package for Visit or PetType (both are in `owner`); wrong default database (it is H2 in-memory).

## 11. Individual contributions
| Member | Sections | PR |
|---|---|---|
| Amal | 2, 3, 8-10 | |