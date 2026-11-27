
# System Overview

## 1. System Introduction

Spring PetClinic is an open-source, Java-based web application developed by the Spring community. It is a sample veterinary clinic management system built using the Spring Boot framework.

The application demonstrates how a veterinary clinic can manage information about pet owners, pets, veterinarians, and pet visits through a web-based interface.

It also serves as a reference application for developers who want to understand and learn how to build Java web applications using the Spring ecosystem.

## 2. System Purpose

The main purpose of Spring PetClinic is to demonstrate a digital approach to managing veterinary clinic information and operations.

The system aims to simplify the management of pet owners, their pets, veterinarians, and medical visit records by organising the information within a centralised application.

Additionally, it demonstrates the implementation of common software development practices, including Spring Boot, database integration, object-relational mapping, and web application development.

## 3. Major Functionalities

Spring PetClinic provides several functionalities to support veterinary clinic management.

| No. | Functionality | Description |
|---|---|---|
| 1 | Owner Management | Allows users to register, search, view, and update pet owner information. |
| 2 | Pet Management | Allows users to register and manage pet information associated with their owners. |
| 3 | Veterinarian Management | Displays veterinarian information and their respective specialties. |
| 4 | Visit Management | Allows users to record and manage visit information for pets. |
| 5 | Pet Type Management | Manages different categories or types of pets. |
| 6 | Owner and Pet Search | Allows users to search for owners and access their associated pet information. |

## 4. Intended Users

Spring PetClinic is primarily intended to demonstrate how veterinary clinic staff can manage clinic-related information.

The potential users include:

| User | Description |
|---|---|
| Veterinary Clinic Staff | Manage pet owner records, register pets, and handle clinic information. |
| Veterinarians | Access pet information and view recorded visit details. |
| Clinic Administrators | Manage and maintain the information required for clinic operations. |

Note: These are the potential user groups based on the application's functionality. The application should not be assumed to provide separate authenticated user roles unless verified in the source code.

## 5. Basic System Structure

Spring PetClinic follows a Spring Boot-based web application structure. Its main components are organised into different packages and resources, each responsible for specific application operations.

The major components include:

| Component | Responsibility |
|---|---|
| Web Controllers | Handle incoming web requests and coordinate application operations related to owners, pets, veterinarians, and visits. |
| Model / Domain Classes | Represent the main entities and information managed by the application, such as Owner, Pet, Vet, and Visit. |
| Repository Components | Handle database operations, including retrieving and saving application data. |
| System Configuration | Manages application-wide configurations and settings. |
| View Templates | Provide the user interface using Thymeleaf templates to display information and handle user interactions. |
| Database | Stores application information using the configured database system. |

These components work together to process user requests, manage application data, and display the appropriate information through the web interface.

## 6. Technology and Development Environment

The following technologies and tools are used in the development and execution of Spring PetClinic:

| Item | Details |
|---|---|
| Programming Language | Java |
| Framework | Spring Boot |
| Java Version | Java 17 or newer |
| Build Tools | Maven and Gradle |
| Frontend Template Engine | Thymeleaf |
| Database | H2 (default), MySQL, and PostgreSQL |
| Data Access Technology | Spring Data JPA |
| IDE | Visual Studio Code |
| Version Control | Git and GitHub |

## 7. Source Code Repository and Licence

- Original Repository: https://github.com/spring-projects/spring-petclinic
- Group Repository: https://github.com/amalhtml/petclinic-maintenance
- Original Developer: Spring community / Spring team
- Software Licence: Apache License 2.0
