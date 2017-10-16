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
