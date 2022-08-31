It's surprisingly easy to get an entity working on SmartBrainLib - that being one of the main points of the mod.
No longer do you need to have an entire additional class for the mob's AI, or weird long chains of methods and immutable lists.

Now we can do it all neatly in the entity class!

NOTE: Only entities that extend `LivingEntity `can use the brain system. This is an inherent limitation of the vanilla system, which SBL tries to maintain compatibility with.

### Examples
Here's a couple examples of entities using SmartBrainLib:
* [AoA Elite Smash](https://github.com/Tslat/Advent-Of-Ascension/blob/1.19/source/content/entity/boss/smash/EliteSmashEntity.java) - A complex boss monster with phases, multiple attack patterns and reactive AI
* [SBLSkeleton](https://github.com/Tslat/SmartBrainLib/blob/1.19-forge/src/main/java/net/tslat/smartbrainlib/example/SBLSkeleton.java) - A faithful recreation of the vanilla Skeleton, using SmartBrainLib

## Setup
Firstly, we'll implement `SmartBrainOwner `on our entity:
```java
public class MyMob extends LivingEntity implements SmartBrainOwner<MyMob>
```

Then we'll need to return the `SmartBrainProvider `for our entity, functionally replacing the vanilla system:
```java
@Override
protected Brain.Provider<?> brainProvider() {
	return new SmartBrainProvider<>(this);
}
```

And lastly, tick our brain so it can function. If you're extending Mob you can use `customServerAiStep`, otherwise use `serverAiStep`:
```java
@Override
protected void customServerAiStep() {
    tickBrain(this);
}
```

And that's it! Your entity is now running on the SmartBrain system. This doesn't really mean a lot yet however, since we haven't actually given the brain anything to do.
So now we can give it some behaviours and sensors.

## Adding sensors
Sensors are the 'senses' of your entity. They're the continually-running tasks that pick up external input and save it into the brain of the entity, for use in behaviours. By default, most sensors run once per second, but this can be configured on any `ExtendedSensor`. We can run sensors much less frequently than traditional goals here, because we're storing full objects, not just references, so we can just use the stored objects to get up-to-date positions and data later as-needed.

To add sensors to our entity, we'll override the `getSensors`
```java
@Override
public List<ExtendedSensor<MyMob>> getSensors() {

}
```

Let's add a couple basic sensors. For most basic entities, you'll only need two:
```java
@Override
public List<ExtendedSensor<MyMob>> getSensors() {
    return ObjectArrayList.of(
        new NearbyLivingEntitySensor<>(), // This tracks nearby entities
        new HurtBySensor()                // This tracks the last damage source and attacker
    );
}
```
