# Layered Structure
## 1-Client-Side View
* Using HTML5, CSS3, and AngularJS.
* Communicates with the server-side code using JSON and RESTful web services.

## 2-Server-Side Code
* Using Java, Spring Boot, Spring MVC, and Hibernate.
* Provides Controller classes exposing RESTful services to be accessed by the client-side view.
* DML database processes are done using Hibernate.

## 3-Server-Side Database
* Using MySQL.
* DDL processes are done using SQL scripts.

# File Structure
## /inchorus
#### pom.xml
The InChorus Maven project configuration. It mainly includes all the Maven plugins used for the building of the project, all the libraries on which the project depends, and the project's metadata, like its name, version, and desired method of packaging.

## /inchorus/src/main/webapp

## /inchorus/src/main/web-resources

## /inchorus/src/main/java

## /inchorus/src/main/java/com/moneib/inchorus

## /inchorus/src/main/java/com/moneib/inchorus/domain

## /inchorus/src/main/java/com/moneib/inchorus/service

## /inchorus/src/main/java/com/moneib/inchorus/web

# Dependencies
Libraries referenced by InChorus and which are not part of it. References are added as dependencies in the pom.xml file.

## Spring Boot Official Starters
Official starters are preset libraries for a particular technology as managed by the official release of Spring Boot.

#### spring-boot-starter-web
#### spring-boot-starter-data-jpa
#### spring-boot-starter-test

# Entities
## Project
* **ID:** Unique ID for the project.
* **Title:** Title of the project. This is unique per owner.
* **Description:** Description of the project to be displayed as a summary.
* **Content:** HTML page of the project.
* **Start Date:** The expected start date or the day the first associated artifact is started.
* **End Date:** The expected end date or the day the last associated artifact is started.
* **Status:** One of those specified in the list of project statuses.
* **Category:** One of those specified in the global list of categories.
* **Creation Time:** Metadata specifying the timestamp for the creation of the project on the tool.
* **Modification Time:** Metadata specifying the timestamp for the latest modification of the project on the tool.