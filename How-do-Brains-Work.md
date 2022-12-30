Brains operate in a very different manner to Goals and GoalSelectors. They are also a decent amount more complex and abstract behind the scenes.
Because of this, an entirely different set of understanding.

SmartBrainLib does rework some of how the brain works internally, but for the most part the actual mechanics were kept the same to retain parity with vanilla.

This page will attempt to cover the mechanics of brains as agnostically as possible, but some areas that differ specifically in SmartBrainLib will have to be covered only vaguely so as to support both vanilla and SBL's functionality in one description.

# An Overview
Before we get into that, we need to cover a few specifics of the sub-components of brains:

## Ideology
In general, brains operate in a different fashion to goals. With goals, each individual one handles its own internal variable management, and utilises everything in its own way. This leads to easy to work with classes, because everything is just self-contained and easy to look at.

This has the rather major downside however of goals not being able to share information and actions.

Because they are self-contained, each goal has to re-retrieve and re-process any information required, and with only minimal inter-goal communication (via flags), there's a pretty serious limitation.

Brains do not work like this. All parts of the brain system work together as a whole, to produce the intended result. 

Behaviours have their own compartmentalised function, as do sensors and memories.

It's important to note this because using the brain system like the goals system will ultimately end up wasting most of the system's potential.

## Sensors and SensorTypes
Sensors are the 'sensory input' of the brain system. They are the functional object that serve a specific purpose of gathering information from the world, such as nearby entities, the last entity to hurt the brain owner, nearby players, nearby blocks, and more.
The gathered and processed data is then stored in memories for other sensors or behaviours to act upon.

The sensor ticks much more slowly than behaviours (usually once per second or so), which allows them to put much less computational strain on the server.

SensorTypes are the 'registry object' and factory of sensors. They are simply a registration mechanism and do not serve much purpose beyond containing a poorly implemented factory method.

## Memories and MemoryModuleTypes
Memories are the data-storage component of the brain. Instead of storing variables in the behaviours themselves, the brain stores variables in the memories section. This allows all parts of the brain to access all stored memories, allowing for much greater efficiency and inter-compatibility/inter-functionality.

There's really not much to memories to talk about. MemoryModuleType is the registered object of a memory, and uses generics to determine the data-type of the memory it's relating to. The memory itself is just the stored data.

One important thing to note however is that brains can only store **one** memory of a given MemoryModuleType at any given time.

## Behaviours
Behaviours are the functional/acting component of the brain system. These are the modules that actually make the entity _do_ something. They are distinct from goals in that behaviours only do one thing at a time, instead of an entire set of actions.

For example, while MeleeAttackGoal handles checking the target, finding a path, moving on that path, checking for melee reach and then attacking, a behaviour only does one of those things at a time. This allows for behaviours to stack on top of each other and be used much more efficiently.

In comparison to MeleeAttackGoal, the following behaviours could be involved:
1. TargetOrRetaliate checks and sets the attack target
2. SetWalkTargetToAttackTarget tells the entity to move to the attack target
3. WalkOrRunToWalkTarget determines the path and moves the entity to the walk target
4. AnimatableMeleeAttack swings at the target when it's within melee range.

This may seem like a lot in comparison to one simple goal - but it's important to note that because of the way this works, all of these behaviours can then be split up and used elsewhere. 
* TargetOrRetaliate will handle the target regardless of what attack the entity might be using.
* WalkOrRunToWalkTarget will handle movement regardless of whether the entity is attacking or not.
* SetWalkTargetToAttackTarget will keep track of the place to walk to regardless of whether it's pathable or within melee range

For simple creatures, this may be a little overkill - but it should quickly become apparent just how powerful this can be in contrast to traditional goals.

## Activities
Activities are something that don't have an equivalent in goals, which makes them particularly interesting.

All behaviours in the brain system are wrapped in an Activity. This is to say that the brain itself doesn't actually run _behaviours_, instead it runs _activities_, which contain behaviours.

Activities act as categories for the brain to run, allowing for an additional layer of complexity and configurability. Activities can have memories associated with them as pre-requisites, timers and schedules associated with them, their own priority levels, and more.

# Usage

# Operation

# Additional