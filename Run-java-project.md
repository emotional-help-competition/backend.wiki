### To run project locally:

> See [How to Install JDK in Windows 11?](https://makeuseof.com/windows-11-install-java-jdk/) for more details.

1. Download and setup java on your PC:
   -  check it by running `java --version` command in cmd

2. Open CLI using cmd:
   -  go to the folder where you downloaded .jar archive
   - `java -jar {folder_path}/{archive_name}.jar`

3. Verify that backend application is working:
   -  Open your browser and go to http://localhost:8080/actuator/health
   -  your status should be UP

Local server is going to deploy on 8080 port of localhost.