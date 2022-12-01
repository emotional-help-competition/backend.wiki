## How to run backend application locally?

### Initial set up:
Download and setup java on your PC:
   -  check it by running `java --version` command in cmd

### Run steps:
1. Open CLI using cmd:
   -  go to the folder where you downloaded .jar archive
   - `java -jar {folder_path}/{archive_name}.jar`

2. Verify that backend application is working:
   -  Open your browser and go to http://localhost:8080/actuator/health
   -  your status should be UP

Local server is going to deploy on 8080 port of localhost.

### Notes:
See [How to Install JDK in Windows 11?](https://makeuseof.com/windows-11-install-java-jdk/) for more details.