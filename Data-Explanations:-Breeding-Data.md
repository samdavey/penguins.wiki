# BoxBreedingData_Visit
Observations are taken fortnightly.
* **Date**: Date of observation
* **Day**: Day of date of observation
* **Month**: Month of date of observation
* **Year**: Year of date of observation
* **BreadingSeas**: Breeding season. Same as Year
* **NestID**: ID number of the nest
* **ActivityStatus**:
 * 1: Nesting activity occurring, but no evidence of eggs
 * 2: >=1 egg observed
 * 3: Evidence of moulting adult
 * NA: Nest collapsed
* **Adult**: NUmber of adults in the nest at observation
* **Clutch**: Whether it is the first (1) or second (2) clutch
* **Eggs**: Number of eggs observed
* **ChicksAlive**: Number of alive chicks observed
* **ChicksDead**: Number of chick corpses observed or missing chicks less than 35 days old.
* **ChicksAge**: Age is days of an observed chick. Where there are two chicks, they are assumed to be the age of the eldest.
* **ChicksFledge**: The number of chicks that reached 35 days of age without being later observed dead.
* **ChicksMissing**: Number of eggs less the number of observed chicks < 35 days old. If >0, this indicates that the ChicksDead was due to a missing chick rather than a chick corpse.
* **ContentsNotVisible**: Failed observation. These records should be safe to ignore (if the chicks are seen again in a subsequent observation i.e. before fledging). If this is the last observation before fledging, then the nest should be removed from fledging success studies.
* **EggLayDate**: Estimated lay date based on the estimated age of the chick on first observation. Eggs incubate for 35 days. Calculation is `EggLayDate = [Observation date] - [Estimated age of chick] - [35 days incubation period]`. If the eggs did not hatch, the EggLayDate is the date of first egg observation.
* **COMMENTS**: 
* **IDChick1**: (Nest boxes only) Microchip number
* **MassChick1**: Weight of chick in grams
* **IDChick2**: (Nest boxes only) Microchip number
* **MassChick2**: Weight of chick in grams

# BoxUseSummary
* **Year**: Breeding year
* **NestID**: Nest ID
* **NestingActivity**: Evidence of nesting
* **BreedingActivity**: Evidence of breeding
* **MoultingActivity**: Evidence of Moulting
* **NestAttempt**: Either nesting or breeding activity was observed

# BoxBreedingData_YEARLY Summary
Not required - this is a summary of the VISIT data