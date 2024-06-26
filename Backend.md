# Backend

Service oriented to the management of the online data storage system of the Sp4ce Survival videogame.

## Index

- [Desing](#Desing)
- [Structure](#Structure)
- [Endpoints](#Endpoints)
- [How it works](#How-it-works)
- [Tests](#Tests)
- [Author](#Author)

# Desing

## Introduction

This service has been designed using [PostgreSQL](https://www.postgresql.org/) as relational database for storing user related data and using [Spring](https://spring.io/) as _framework_.

The project was created using the [Spring Initializr](https://start.spring.io/) online tool.

## Project setup

The configuration of the project was done using [Gradle](https://gradle.org/).

The following technologies were used:

- [Spring Data](https://docs.spring.io/spring-data/r2dbc/docs/current/reference/html/)
- [Spring Boot](https://spring.io/projects/spring-boot)
- [PostgreSQL](https://www.postgresql.org/)
- [R2DBC](https://r2dbc.io/)
- [Coroutines Kotlin](https://kotlinlang.org/docs/coroutines-overview.html)
- [Serialization Kotlin JSON](https://github.com/Kotlin/kotlinx.serialization)
- [Kotlin-Result](https://github.com/michaelbull/kotlin-result)
- [Dokka](https://github.com/Kotlin/dokka)
- [Swagger-SpringDoc-OpenAPI](https://springdoc.org/v2/)
- [JUnit 5](https://junit.org/junit5/)
- [MockK](https://mockk.io/)

## Database configuration

The database is executed from a [docker](https://www.docker.com/).

The tables are loaded from the corresponding schema.sql file located in [Resources](https://github.com/Mario999X/ProyectoFinalDAM_MarioResa/tree/main/sp4ce-survival_backend/src/main/resources) and the base data is loaded each time the application is run from the main class, doing a reset to the tables if the development docker-compose is launched.

Depending on the application deployment, the database will have the ports exposed.

- If the development docker-compose is run, the database will be exposed and the application can be run from the IDE.
- If the production docker-compose (production) is executed, the database will not be exposed and will work through the exposed ports of the service itself.

## Domain

### User

| Field     | Type      | Description                                |
|-----------|-----------|--------------------------------------------|
| id        | UUID      | Unique identifier.                         |
| username  | String    | Name of the user.                          |
| password  | String    | Password of the user.                      |
| email     | String    | E-mail of the user.                        |
| role      | UserRole  | Role of the user(USER, ADMIN).             |
| createdAt | LocalDate | Date of user creation.                     |

### Score

| Field        | Type      | Description                                  |
|--------------|-----------|----------------------------------------------|
| id           | UUID      | Unique identifier.                           |
| userId       | UUID      | Unique identifier of the related user.       |
| scoreNumber  | Long      | Scoring number.                              |
| dateObtained | LocalDate | Date the score was obtained.                 |

# Structure

## Documentation

The project has been extensively documented in the [PDF file of the project](https://github.com/Mario999X/ProyectoFinalDAM_MarioResa/blob/main/docs/Proyecto_Desarrollo_de_aplicaciones_IES_Luis_Vives-Mario_Resa.pdf) in Spanish, both the decision making in the applied technologies and in the operation of the different classes and methods.

The classes are documented with KDoc in English, and using an external library, Dokka can be visualized in HTML format.

In addition, the endpoints are documented with Swagger, visible from the following [link](https://localhost:6969/swagger-ui/index.html#/) with the application running and in "dev" mode.

## Security

By applying the latest version of [Spring Security V6](https://docs.spring.io/spring-security/reference/index.html), the use of SSL and personal tokens (JWT Auth0), security is ensured in the storage of user data and in the connection and integrity of the service.

# Endpoints

The base route of the service: https://localhost:6969/sp4ceSurvival

## Endpoint table

| Method | Endpoint(*base*)            		      | Auth | Description                                                    		       		          | Status Code(OK) | Return Content |
|--------|-------------------------------------|------|-------------------------------------------------------------------------------------|-----------------|----------------|
| POST   | /register                   		      | NO   | Self-registration of a user.                           		       		          | 201             | JSON           |
| POST   | /create                     		      | JWT  | Creation of a user by an administrator.          		       		          | 201             | JSON           |
| GET 	  | /login                      		      | NO   | Log in using the user name and password.    		       		          | 200             | JSON           |
| GET    | /username?username=X        		      | JWT  | Search for a user using their username.            		       		          | 200             | JSON           |
| GET    | /leaderboard?page=X&size=Y&sortBy=Z | JWT  | Obtaining users with a score and their position according to this score. 		       		          | 200             | JSON           |
| GET    | /me                                 | JWT  | Obtaining a user's own information.    		       		          | 200             | JSON           |
| PUT    | /me/score?scoreNumber=X             | JWT  | Store or update the score obtained by a user.          		  | 200             | JSON           |
| PUT    | /me/password                        | JWT  | Update the current password by a user.		               		         | 200             | JSON           |
| DELETE | /me        				                     | JWT  | Deletion of an account and its possible associated score by a user. | 204             | -       	      |
| GET    | /score			                           | JWT  | Search for a possible score by a user.		                       | 200             | JSON           |

# How it works

To test the operation of the different endpoints it is recommended to use a client that allows to receive and send request-response, for example:

- [Postman](https://www.postman.com/).
- [ThunderClient](https://www.thunderclient.com/) as a plugin in [VSC](https://code.visualstudio.com/).

When development is completed, it will be used from a video game acting as a client.

# Tests

Repositories, service and controller have been tested, using **JUnit 5** and **MockK**.

The endpoints have been tested using **Postman** "E2E"; the exported JSON is attached in the _postman_ folder in the root of the project.

- **WARNING**: The **tokens** used for the various operations have been stored as environment variables, so problems may arise when trying to execute the JSON in ThunderClient.

# Author

[Mario Resa](https://github.com/Mario999X)