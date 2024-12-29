SmartBrainLib comes pre-packaged with a number of ExtendedSensor implementations for use.

## Base Sensor Classes
These are the base classes for SBL Sensors. These don't do anything on their own, and are just abstract superclasses for actual sensors.

| Class Name | Description |
| ------------- | ------------- |
| ExtendedSensor | Base sensor class for all SBL Sensors. |
| PredicateSensor | A sensor implementation whose function utilises a predicate, in some way. |
| EntityFilteringSensor | A sensor that sets memories based on the contents of the `NEAREST_VISIBLE_LIVING_ENTITIES` memory contents. |

## Vanilla Sensor Replications
These are replications of vanilla sensor classes, but using ExtendedSensor and optimised. Because SBL can only use ExtendedSensor implementations, these were included so that users can use the vanilla sensors if wanted


| Class Name | Vanilla Class Name | Description |
| ------------- | ------------- | ------------- |
| AxolotlSpecificSensor | AxolotlAttackablesSensor | Specific to Axolotls. Handles hostility and targets |
| FrogSpecificSensor | FrogAttackablesSensor | Specific to Frogs. Handles frog hunting status and tongue targets |
| HoglinSpecificSensor | HoglinSpecificSensor | Specific to Hoglins. Handles most of Hoglin's memories |
| HurtBySensor | HurtBySensor | Sets the `HURT_BY` and `HURT_BY_ENTITY` memory modules on damage taken |
| InWaterSensor | IsInWaterSensor | Sets the `IS_IN_WATER` memory module based on whether the entity is in  |
| ItemTemptingSensor | TemptingSensor | Finds the nearest player holding a tempting item and sets the `TEMPTING_PLAYER` memory |
| NearbyAdultSensor | AdultSensor | Sets the `NEAREST_VISIBLE_ADULT` memory by checking the `NEAREST_VISIBLE_LIVING_ENTITIES ` memory contents for adult entities |
| NearbyBabySensor | VillagerBabiesSensor | Sets the `VISIBLE_VILLAGER_BABIES` memory by checking the `NEAREST_VISIBLE_LIVING_ENTITIES ` memory contents for baby entities |
| NearbyGolemSensor | GolemSensor | Sets the `GOLEM_DETECTED_RECENTLY` memory by checking the `NEAREST_VISIBLE_LIVING_ENTITIES ` memory contents for iron golems |
| NearbyHostileSensor | VillagerHostilesSensor | Sets the `NEAREST_HOSTILE` memory by checking the `NEAREST_VISIBLE_LIVING_ENTITIES ` memory contents for entity types normally hostile to villagers |
| NearbyLivingEntitySensor | NearestLivingEntitySensor | Sets the `NEAREST_LIVING_ENTITIES` and `NEAREST_VISIBLE_LIVING_ENTITIES` memories based on nearby live entities |
| NearbyPlayersSensor | PlayerSensor | Sets the `NEAREST_PLAYERS`, `NEAREST_VISIBLE_PLAYER`, and `NEAREST_VISIBLE_ATTACKABLE_PLAYER` memories based on nearby players |
| NearestHomeSensor | NearestBedSensor | Sets the `NEAREST_BED` memory based on `HOME` POIs located nearby |
| NearestItemSensor | NearestItemSensor | Sets the `NEAREST_VISIBLE_WANTED_ITEM` memory based on nearby visible item entities |
| PiglinBruteSpecificSensor | PiglinBruteSpecificSensor | Sets the `NEARBY_ADULT_PIGLINS` memory based on nearby entities |
| PiglinSpecificSensor | PiglinSpecificSensor | Specific to Piglins. Sets just about all the memories Piglins use |
| SecondaryPoiSensor | SecondaryPoiSensor | Specific to Villagers, sets the `SECONDARY_JOB_SITE` memory based on nearby POIs and the villager's profession |
| WardenSpecificSensor | WardenEntitySensor | Sets the `NEAREST_ATTACKABLE` memory based on the `NEAREST_LIVING_ENTITIES` memory contents, prioritising players |

## SBL Sensors
These are sensors added by SBL itself

| Class Name | Description |
| ------------- | ------------- |
| GenericAttackTargetSensor | Sets the `NEAREST_ATTACKABLE` memory based on visible nearby entities. |
| IncomingProjectilesSensor | Detects incoming in-flight projectiles and sets the `INCOMING_PROJECTILES` memory |
| UnreachableTargetSensor | Sets the `TARGET_UNREACHABLE` memory based on how long the entity has been unable to reach its target. |
| NearbyBlocksSensor | Sets the `NEARBY_BLOCKS` memory based on matching blocks within a defined radius |
| NearbyItemsSensor | Sets the `NEARBY_ITEMS` memory based on matching item entities within a defined radius |