# Overview
The project is a Spring-Maven-Webapp, designed to demonstrate various features of Spring Boot 2 and Spring 5, in the guise of a web application that manages recipes. 

The project's tech stack includes:
* Spring Boot 2
* Spring 5
* Maven
* JPA
* Hibernate
* H2
* Spring MVC
* ThymeLeaf
* H2 (embedded spring boot database)
* Tomcat (embedded spring boot server)
* Lombok
* Bootstrap
* JUnit
* Mockito

# How To Run
As a maven project, you simply need to execute the maven goal spring-boot:run, then navigate to localhost:8080 in your web browser.

If using an IDE, you may need to install the Project Lombok plugin. Find your setup guide [here](https://projectlombok.org/setup/overview).

# TODO
This project was coded as part of an [online course](https://www.udemy.com/spring-framework-5-beginner-to-guru) I took to refresh and get updated on the latest version of Spring and Hibernate. I largely followed along with the coding convention and structure used in the course, to stay in sync as the course progressed. But there are some things I would otherwise probably have done differently. For instance:
### Command Objects
The course directed that POJO objects be created and named "commands", inline with Spring MVC naming conventions and placed in the com.xxx.recipewebapp.command.* package. _I'd usually refer to them as DTOs and package them accordingly._
### Domain Objects
The domain JPA entity objects are sometimes passed to the web MVC layer for viewing, whereas the command objects are used for CRUD operations. _I'd usually avoid passing domain JPA entity objects above the service layer and would always convert them to DTOs when passing to the MVC layer._

_**UPDATE:** I refactored the service layer so that domain objects are not passed to the web mvc layer._
### Converters
The project uses a number of hand-coded converters to convert command objects to domain objects (and vice versa). _I would usually use Dozer (or a similar tool) for such conversions._

### Bootstrap
The project is using a pretty crummy bootstrap template, so the web UI layout isn't very pretty. A beautiful UI isn't the focus of this project, so I haven't yet spent any time finding a nicer template and rewriting the HTML to use it.
