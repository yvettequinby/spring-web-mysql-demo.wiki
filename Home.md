# Overview
The project is a Spring-Maven-Webapp, designed to demonstrate various features of Spring Boot 2 and Spring 5, in the guise of a web application that manages recipes. 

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

# TODO
This project was coded as part of an [online course](https://www.udemy.com/spring-framework-5-beginner-to-guru) I took to refresh and get updated on the latest version of Spring and Hibernate. I largely followed along with the coding convention and structure used in the course, to stay in sync as the course progressed. But there are some things I would otherwise probably have done differently. For instance:
### Command Objects
The course directed that POJO objects be created and named "commands", inline with Spring MVC naming conventions and placed in the com.xxx.recipewebapp.command.* package. _I'd usually refer to them as DTOs and package them accordingly._
### Converters
The project uses a number of hand-coded converters to convert command objects to domain (JPA entity) objects (and vice versa). _I would usually use Dozer (or a similar tool) for such conversions._

### Bootstrap
The project is using a pretty crummy bootstrap template, so the web UI layout isn't very pretty. A beautiful UI isn't the focus of this project, so I haven't yet spent any time finding a nicer template and rewriting the HTML to use it.
