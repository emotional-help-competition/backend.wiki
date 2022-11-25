## To run project locally:

- clone the repo and go to root folder

- `mvn clean build`

- `java -jar -Dspring.profiles.active=dev target/*.jar`

Local server is going to deploy on 8080 port of localhost

If you specify profile=prod, the application should start on MySql DB,

else the application should start on h2 database by default (profile=dev)

## Check the controller response:

Send GET method to localhost:8080/hello

You should get a text response