If none of the existing behaviour implementations work for you, you can always make another one!

### Design Philosophy
While making a new behaviour, it's important to note the design philosophy of the brain system itself. Failing to do so starts to erode many of the benefits of the brain system.

1. A behaviour should be designed to fill one function only.
2. A behaviour should only make use of information in existing memory modules, or information not suitable for sensors to gather. If gathering external (in-world) information, consider using a sensor and a memory module
3. An SBL-behaviour should make its configurable options handled via stored variables instead of being hardcoded.

### Sharing
If your behaviour is generic enough that it could be feasibly used on different entities or by other people, consider sharing it to SBL so that it can be bundled and other people who use SBL can make use of it!
Either make a [PR](https://github.com/Tslat/SmartBrainLib/pulls) with the new behaviour, or create an [issue](https://github.com/Tslat/SmartBrainLib/issues) linking to its source in your mod with permission to use it.

The more we build up the library, the better!

### Making a Behaviour
Behaviours are very simple to create, and only have a single component; the behaviour class itself.

All behaviours should extend one of the base `ExtendedBehaviour` classes [SBL provides](https://github.com/Tslat/SmartBrainLib/tree/1.19.3/Common/src/main/java/net/tslat/smartbrainlib/api/core/behaviour).

You can see what each of the base behaviour classes do on the [builtin behaviours page](https://github.com/Tslat/SmartBrainLib/wiki/Builtin-Behaviours)

Let's make a new behaviour that sets a random attack target based on nearby entities:
```java
public class SetRandomAttackTarget<E extends LivingEntity> extends ExtendedBehaviour<E> {
    // The generic type E here represents the minimum entity type of the entities that could use this behaviour. Other examples might be Mob, or PathfinderMob

    private static final List<Pair<MemoryModuleType<?>, MemoryStatus>> MEMORY_REQUIREMENTS = ObjectArrayList.of(Pair.of(MemoryModuleType.ATTACK_TARGET, MemoryStatus.VALUE_ABSENT), Pair.of(MemoryModuleType.NEAREST_VISIBLE_LIVING_ENTITIES, MemoryStatus.VALUE_PRESENT));
    // We declare that the entity shouldn't have an attack target already, and that the NEAREST_VISIBLE_LIVING_ENTITIES memory has something before this behaviour can start

    protected Predicate<? extends LivingEntity> targetPredicate = entity -> true; // Predicate that determines an applicable target
    protected Predicate<E> canTargetPredicate = entity -> true; // Predicate that determines whether our entity is ready to target or not

    // Allow for setting the target predicate dynamically
    public SetRandomAttackTarget<E> targetPredicate(Predicate<? extends LivingEntity> predicate) {
        this.targetPredicate = predicate;

        return this;
    }

    // Allow for setting the can attack predicate dynamically
    public SetRandomAttackTarget<E> canTargetPredicate(Predicate<E> predicate) {
        this.canTargetPredicate = predicate;

        return this;
    }

    @Override
    protected List<Pair<MemoryModuleType<?>, MemoryStatus>> getMemoryRequirements() {
        return MEMORY_REQUIREMENTS; // Return our static memory requirements here. Can also be non-static if required, but that's less performant
    }

    @Override // Use our can target predicate here to see if we should run the behaviour
    protected boolean checkExtraStartConditions(ServerLevel level, E entity) {
        return this.canTargetPredicate.test(entity);
    }

    @Override // Actually handle the function of the behaviour here
    protected void start(E entity) {
        NearestVisibleLivingEntities nearbyEntities = BrainUtils.getMemory(entity, MemoryModuleType.NEAREST_VISIBLE_LIVING_ENTITIES); // Get the nearby entities memory
        LivingEntity target = nearbyEntities.findRandom(target -> this.canTargetPredicate.test(target).orElse(null); // Find a random target that our predicate passes

        if (target == null) { // No valid target, we'll make sure the entity isn't still targeting anything
            BrainUtils.clearMemory(entity, MemoryModuleType.ATTACK_TARGET);
        }
        else { // Target found, set the target in memory, and reset the unreachable target timer
            BrainUtils.setMemory(entity, MemoryModuleType.ATTACK_TARGET, target);
            BrainUtils.clearMemory(entity, MemoryModuleType.CANT_REACH_WALK_TARGET_SINCE);
        }
    }
}
```

We can then use the new behaviour in our entity! See the [Making an Entity With SmartBrainLib](https://github.com/Tslat/SmartBrainLib/wiki/Making-an-Entity-With-SmartBrainLib) page for instructions on that.