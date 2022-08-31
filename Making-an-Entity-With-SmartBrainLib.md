It's surprisingly easy to get an entity working on SmartBrainLib - that being one of the main points of the mod.
No longer do you need to have an entire additional class for the mob's AI, or weird long chains of methods and immutable lists.

Now we can do it all neatly in the entity class!

NOTE: Only entities that extend LivingEntity can use the brain system. This is an inherent limitation of the vanilla system, which SBL tries to maintain compatibility with.

### Setup
Firstly, we'll implement SmartBrainOwner on our entity:
```java
public class MyMob extends LivingEntity implements SmartBrainOwner<MyMob>
```

Then we'll need to return the SmartBrainProvider for our entity, functionally replacing the vanilla system:
```java
@Override
protected Brain.Provider<?> brainProvider() {
	return new SmartBrainProvider<>(this);
}
```

And lastly, tick our brain so it can function. If you're extending Mob you can use customServerAiStep, otherwise use serverAiStep:
```java
@Override
protected void customServerAiStep() {
    tickBrain(this);
}
```