# Campspot Code Challenge

## An Overview of My Approach

To determine whether or not a campsite was available during the specified time period, I first confirmed that no existing reservations overlapped with the beginning or end of this range, and then confirmed that no existing reservation started or ended on a day that would violate the provided gap rules for the new range.

### Ensuring no overlap with an existing reservation

Imagining all the possible alignments of potential reservation period `P` and existing reservation period `E` for a given campsite, I developed a simple algorithm that could also be readily applied to a relational database query in a real application. Given all the possible alignments:

   [`Es` --- `Ee`] (`Ps` --- `Pe`)

   [`Es` --- (`Ps` --- `Ee`] --- `Pe`)

   [`Es` --- (`Ps` --- `Pe`) --- `Ee`]

   (`Ps` --- [`Es` --- `Ee`] --- `Pe`)

   (`Ps` --- [`Es` --- `Pe`) --- `Ee`]

   (`Ps` --- `Pe`) [`Es` --- `Ee`]

I realized that the vectors `Pe`->`Es` and `Ps`->`Ee` would always point in the same direction if `E` and `P` did not overlap. So multiplying (`Pe` - `Es`) and (`Ps` - `Ee`) would always create a negative number if and only if existing reservation `E` and potential reservation `P` overlapped.

### Ensuring the search did not violate the provided gap rules

Again in the spirit of using an algorithm that could be easily ported to a relational database query, I used the provided gap rules to compile a list of start times and a list of end times relative to the search that would disqualify a given campsite if it had an offending reservation. I realize that this approach would need to be remedied if the JSON input file was updated to include reservation times in addition to the dates, but that change could be accommodated by simply adding a step that rounds all dates to the nearest midnight.

### Assumptions

For the sake of code simplicity, I made some assumptions about the provided input:
* The `startDate` property will always be less than or equal to the `endDate` property for reservations and the search.
* A gap rule's gap size is very specific, in that it does not prohibit gaps of a smaller size (Eg. a gap rule with a gap size of 2 does not also prohibit gap sizes of 1). 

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
