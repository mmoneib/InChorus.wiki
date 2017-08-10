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