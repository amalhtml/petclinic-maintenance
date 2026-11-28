# Spring PetClinic: Add New Owner Execution Flow

## Execution flow

**There is no service layer in this operation.** `OwnerController` constructor-injects `OwnerRepository` and calls it directly.

1. **The user starts from Find Owners.** The page has an **Add Owner** link to `/owners/new` in [findOwners.html](src/main/resources/templates/owners/findOwners.html#L29).

2. **The GET request displays the form.** `OwnerController.initCreationForm()` handles `GET /owners/new` and returns the view name `owners/createOrUpdateOwnerForm` ([OwnerController.java](src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java#L72)). Before the handler runs, the controller’s `@ModelAttribute("owner")` method, `findOwner()`, creates a new `Owner` because this URL has no `ownerId` ([OwnerController.java](src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java#L64)).

3. **The user enters and submits the details.** The Thymeleaf form binds to `${owner}`, uses `method="post"`, and provides fields for first name, last name, address, city, and telephone ([createOrUpdateOwnerForm.html](src/main/resources/templates/owners/createOrUpdateOwnerForm.html#L8)). Its field fragment binds each input to the corresponding owner property ([inputField.html](src/main/resources/templates/fragments/inputField.html#L13)). There is no explicit form action, so the browser submits to the current URL: `POST /owners/new`.

4. **Spring binds and validates the submitted values.** The same `findOwner()` model-attribute method supplies a new `Owner` for the POST; Spring binds the request fields to it and passes it to `processCreationForm()`. The controller’s `@InitBinder` disallows binding `id` and nested IDs ([OwnerController.java](src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java#L59)). The handler uses `@Valid` and `BindingResult` to check constraints. `Person` requires first and last names, each up to 30 characters ([Person.java](src/main/java/org/springframework/samples/petclinic/model/Person.java#L28)); `Owner` requires an address, city, and a 10-digit telephone number, with field size limits ([Owner.java](src/main/java/org/springframework/samples/petclinic/owner/Owner.java#L48)).

   If validation fails, `processCreationForm()` sets an error flash attribute and returns the form view; the field errors are rendered by the Thymeleaf input fragment. It does **not** call `save()` on this path ([OwnerController.java](src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java#L77)).

5. **The repository saves a valid owner.** On success, `processCreationForm()` calls `this.owners.save(owner)` directly ([OwnerController.java](src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java#L84)). `OwnerRepository` extends `JpaRepository<Owner, Integer>`, so the save implementation is supplied by Spring Data JPA; this repository interface has no hand-written save method ([OwnerRepository.java](src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java#L36)).

   `Owner` is a JPA entity mapped to the `owners` table. Its ID is inherited through `Person` from `BaseEntity`, where it is generated using `GenerationType.IDENTITY` ([Owner.java](src/main/java/org/springframework/samples/petclinic/owner/Owner.java#L48), [Person.java](src/main/java/org/springframework/samples/petclinic/model/Person.java#L28), [BaseEntity.java](src/main/java/org/springframework/samples/petclinic/model/BaseEntity.java#L32)). The default configuration selects H2 ([application.properties](src/main/resources/application.properties#L2)); its schema defines the `owners` table and identity-generated primary key ([schema.sql](src/main/resources/db/h2/schema.sql#L36)).

6. **The application redirects to the saved owner.** After saving, the controller adds the `"New Owner Created"` flash message and returns `redirect:/owners/{id}` using `owner.getId()` ([OwnerController.java](src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java#L84)). The resulting GET is handled by `showOwner()`, which loads the owner with `owners.findById()` and returns the `owners/ownerDetails` view ([OwnerController.java](src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java#L178)). That view displays the flash message and owner details ([ownerDetails.html](src/main/resources/templates/owners/ownerDetails.html#L9)).

## Program flow

```mermaid
flowchart TD
    U[User] --> F[Find Owners page]
    F -->|Click Add Owner| G[GET /owners/new]
    G --> M[findOwner creates new Owner]
    M --> C[initCreationForm returns form view]
    C --> T[Thymeleaf owner form]
    T -->|POST /owners/new| B[Bind submitted fields to Owner]
    B --> V[processCreationForm validates Owner]
    V --> D{Validation errors?}
    D -->|Yes| R[Return form with validation errors]
    D -->|No| S[OwnerRepository.save]
    S --> DB[(owners table)]
    DB --> A[Add success flash message and redirect]
    A --> H[GET /owners/id]
    H --> I[showOwner loads owner with findById]
    I --> O[Render ownerDetails]
```