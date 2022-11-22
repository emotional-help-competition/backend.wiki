## To run project locally:

- clone the repo and go to root folder

- `mvn build`

- `java -jar -Dspring.profiles.active=dev target/*.jar`

local server is going to deploy on 8080 port of localhost

## Check the controller response:

Send GET method to localhost:8080/hello

You should get a text response