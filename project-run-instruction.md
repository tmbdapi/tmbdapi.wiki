1. Install Java(version 8) and Maven on local machine.
2. Install Lombok project in IDE(as a plugin or program).
3. Clone the repo from the main fork.
4. create an application.properties file for spring boot project as specified in example file.
5. Migrate database to db following maven command - `mvn -Dflyway.configFiles=src/main/resources/application.properties flyway:migrate`
6. then run `mvn spring-boot:run`