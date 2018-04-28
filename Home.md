# Overview
The project is a Spring-Maven-Webapp, designed to demonstrate various features of Spring Boot 2 and Spring 5, in the guise of a web application that manages recipes. 

The project demos some simple CRUD functionality, using the following tech stack:

The project's tech stack includes:
* Spring Boot 2
* Spring 5
* Maven
* JPA
* Hibernate
* Spring Data
* Spring MVC
* ThymeLeaf
* H2 (embedded spring boot database)
* MySQL
* Tomcat (embedded spring boot server)
* Lombok
* Bootstrap
* JUnit
* Mockito

# System Requirements
* Maven
* Java 8

# How To Run
As a maven project, you simply need to execute the maven goal spring-boot:run, then navigate to localhost:8080 in your web browser.

If using an IDE, it is helpful to install plugins that support [Project Lombok](https://projectlombok.org/setup/overview) and [Spring Boot](https://spring.io/tools). 

### Database
By default, the application will run with a H2 in memory database. Hibernate, also by default, is configured with ddl-auto:create-drop, so the schema will be generated automatically on start-up.

The project is also configured to run with MySQL. You will find the scripts for creating the MySQL database in scr/main/scripts directory. You must manually install MySQL (either locally, or in a Docker container) and run the provided scripts as the root user.

To run the spring-boot application with MySQL, you must run it with an active profile of "dev" or "prod". From the command line, this would look like:

`mvn spring-boot:run -Dspring-boot.run.profiles=dev`

From an IDE with a spring-boot plugin, you should see an option to configure the profile when running the project as a spring-boot application.

The database connection parameters are defined in src/main/resources/application-dev.yml and application-prod.yml. I run MySQL in a docker container with IP 192.168.99.100, but if you are running a local installation, you may need to change the connection parameters to use "localhost".
