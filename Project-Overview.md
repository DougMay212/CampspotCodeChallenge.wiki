# Campspot Code Challenge

## An Overview of My Approach

This is where I will describe my approach.

## Building and Running the code

This project leverages the Gradle build tool, so in order to build the code or run the test cases you will need to install Gradle or install the Gradle plugin for your IDE of choice.

### Running the code via Gradle
1. Configure which JSON file is to serve as input to the program by editing the "gradle.properties" file in the top level directory of the project.
2. You can then run the program via the gradle task "determineAvailableCampsites" (`./gradlew determineAvailableCampsites` from the commandline)

### Running the tests via Gradle
You may simply run the gradle task "test" (`./gradlew test` from the commandline)

### Building and running an executable JAR file
Instead of using Gradle to run the code, you could also compile and run an executable JAR file.
1. Compile the JAR file using the gradle task "jar" (`./gradlew jar` from the commandline)
2. Access the JAR file in the newly created "build/libs/" folder.
3. Execute the program from the commandline by passing the JSON input file's location as the only parameter (Eg. `java -jar build/libs/DougMayCampspotCodeChallenge-1.0.jar src/test/resources/test-case.json`
