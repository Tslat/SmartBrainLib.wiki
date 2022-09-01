SmartBrainLib comes pre-packaged with a number of ExtendedSensor implementations for use.

## Base Sensor Classes
These are the base classes for SBL Sensors. These don't do anything on their own, and are just abstract superclasses for actual sensors.

| Class Name | Description |
| ------------- | ------------- |
| ExtendedSensor | Base sensor class for all SBL Sensors. |
| PredicateSensor | A sensor implementation that makes use of a predicate, in some way. |
| EntityFilteringSensor | A sensor that sets memories based on the contents of the NEAREST_VISIBLE_LIVING_ENTITIES memory contents. |

## Vanilla Sensor Replications
These are replications of vanilla sensor classes, but using ExtendedSensor and optimised. Because SBL can only use ExtendedSensor implementations, these were included so that users can use the vanilla sensors if wanted


| Class Name | Vanilla Class Name | Description |
| ------------- | ------------- | ------------- |
| AxolotlSpecificSensor | AxolotlAttackablesSensor | Sensor specific to Axolotls. Handles hostility and targets |
| FrogSpecificSensor |  |  |
| HoglinSpecificSensor |  |  |
| HurtBySensor |  |  |
| InWaterSensor |  |  |
| ItemTemptingSensor |  |  |
| NearbyAdultSensor |  |  |
| NearbyGolemSensor |  |  |
| NearbyHostileSensor |  |  |
| NearbyLivingEntitySensor |  |  |
| NearbyPlayersSensor |  |  |
| NearestHomeSensor |  |  |
| NearestItemSensor |  |  |
| PiglinBruteSpecificSensor |  |  |
| PiglinSpecificSensor |  |  |
| SecondaryPoiSensor |  |  |
| WardenSpecificSensor |  |  |