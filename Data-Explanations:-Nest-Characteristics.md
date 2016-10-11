# Static
* **NestID**: Nest ID
* **DistBoardwalk**: Distance in metres from boardwalk to nest
* **DistVeg**: Distance in metres from vegetation line to the nest
* **DistLandFall**: Distance in metres from nest to nearest major landfall site (where penguins come ashore)
* **EntranceBearing**: Compass bearing that the entrance faces
* **EntDirection**: Not required
* **BoxHeight**: Height of box in mm
* **BoxLength**: Length of box in mm
* **BoxWidth**: Width of box in mm
* **BoxWall**: Thickness of the box wall in mm
* **EntranceHeight**: Height of entrance in mm
* **EntranceWidth**: Width of entrance in mm
* **EntranceLenght**: Length of entrance in mm
* **BoxLid**: Thickness of the box lid in mm
* **VENTS**: Has vents 1:Yes, 0:No
* **BoxVol**: Not populated (volume of the box in litres)
* **BoxArea**: Not populated (floor area of the box in cm^2) 
* **TUNNEL**: The box has a tunnel entrance (as opposed to a hole in the box wall). 1:Yes 0:No
* **NestType**: Nest type: New box, old box, buried tunnel
* **SHAPE**: Shape of the box
* **ELEVATION**: (not currently populated) Elevation in metres above sea level
* **EASTING**: 
* **NORTHING**: 
* **ASPECT**: Compass bearing of the direction that the slope faces
* **SLOPE**: Slope gradient in degrees
* **DurInsolation**: Duration of direct sun in hours per day
* **COMMENT**: 

# GroundCover (New)
* **NestID**: Nest id
* **YEAR**: Year / breeding year
* **GroundCover**: % of green ground covered, expressed as a decimal 0-1 (e.g. 0.50). Measured by taking a photo from a 5m pole, giving a 3-4m area around the nest. The % of green in the photo is the ground cover %.

# BoxData_SEAS(onal)
Recorded for old boxes and natural nests. New boxes were an experiment in different building methods and their effect on box temperature. These will be excluded from the 
* **NestID**: 
* **BoxSeasYear**: 
* **DATE**: 
* **DATE**: 
* **MONTH**: 
* **YEAR**: 
* **SEASON**: SPRING, SUMMER, AUTUMN, WINTER
* **BoxCoverTotal**: % of vegetation coverage of the box lid itself. Based on the Braun-Blanquet classification
 * 0: 0% cover
 * 1: < 5% cover
 * 2: 5-25% cover
 * 3: 25-50% cover
 * 4: 50-75% cover
 * 5: 75-100% cover
* **BoxCoverDead**: % of total coverage of the box lid itself that is dead vegetation. Based on same scale.
* **BoxWood**: (will not use)
* **BoxWoodDead**: (will not use)
* **BoxVeg**: (will not use)
* **BoxVegDead**: (will not use)
* **QuadCoverTotal**: % of vegetation coverage in a 1.2m circular quadrat (centred on the nest). Based on same scale.
* **QuadCoverDead**:  % of total coverage in a 1.2m circular quadrat (centred on the nest) that is dead vegetation. Based on same scale.
* **QuadWood**: (will not use)
* **QuadWoodDead**: (will not use)
* **QuadVeg**: (will not use)
* **QuadVegDead**: (will not use)
* **COMMENTS**: (will not use)
* **NestDomeCover**: For natural nests only. Photo taken from the centre of the nest bowl facing upward. % of cover (dead, alive, anything blocking the sun).
