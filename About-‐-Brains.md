## Foreword
This is a high-level summary on the structure and contents of the `Brain`.<br/>
For details on any individual part, see the relevant page for that part.

## Overview
Brains are an advanced entity-AI alternative to `Goals`.

They offer more powerful, more flexible, and more efficient behaviour management than Goals in exchange for a steeper learning curve and a larger code footprint.

At a high-level, `Brains` are comprised of the following elements:
- [Memories](#memories)
- [Sensors](#sensors)
- [Behaviours](#behaviours)
- [Activities](#activities)
- [Schedules](#schedules)

## Memories
Memories are somewhat self-explanatory; they store information for the entity to remember.

The function of these is to serve as a way for the `Brain` to hold information to share between `Sensors`, `Behaviours`, and potentially any other area of the `Brain` that may need it.
This offers benefits in both extensibility and useability, as well as efficiency.

Read more about `Memories` [here](https://github.com/Tslat/SmartBrainLib/wiki/About-%E2%80%90-Memories).

## Sensors
Sensors are the entity's way of understanding the world around it.

In traditional goals, each `Goal` mostly does its own thing, looking for nearby entities, holding onto one, and acting on it.<br/>
`Brains` don't do this; they break down each component of its function into distinct segments.<br/>
Typically, a `Behaviour` will not do things such as looking for nearby entities, and instead will rely on a `Memory` of nearby entities found by a relevant `Sensor`.

This allows for `Behaviours`, `Sensors`, and other parts of the brain to all share information and generally just be more clever.

Read more about `Sensors` [here](https://github.com/Tslat/SmartBrainLib/wiki/About-%E2%80%90-Sensors).

## Behaviours
`Behaviours` are the closest equivalent to `Goals` that the `Brain` has.

These are essentially the 'do something' part of the `Brain.<br/>
`Brains` typically consist of numerous `Behaviours`, wrapped up in [Activities](#activities), that form the basis of all of its actions.

Each `Behaviour` is typically responsible for only one specific function, and relies on partnerships with other `Behaviours` and/or `Sensors` to form a complete entity.

For example, an attacking `Goal` might look for a nearby entity to target, then pathfind towards them, then attack them if they're close.<br/>
A behaviour would only usually do one of these things, working together with others to form the whole function:
- A sensor to find and remember nearby enemies
- A behaviour to nominate a target from that memory
- A behaviour to nominate the target as the thing to look at and path to
- A behaviour to make the entity walk towards the path target
- A behaviour to make the entity look at the look target

At a glance, this does look like a lot more effort, and compared to `Goals`, it is. However, splitting the tasks up like this allows for the brain to all cooperate as one big logic center, giving much more power and control.<br/>
For example, now you have a singular point of control to ensure any path the entity walks to is valid or meets certain conditions, or any attack target meets certain conditions.

Read more about `Behaviours` [here](https://github.com/Tslat/SmartBrainLib/wiki/About-%E2%80%90-Behaviours).

## Activities
`Activities` are something that goals don't really have an equivalent of. They act as 'groups' for `Behaviours`.

Technically, `Brains` don't actually run behaviours, they run `Activities`. Then the active activity tries to run all of its behaviours.<br/>
This means that `Activities` act as sort of a 'grouping' system that you use to determine the _kinds_ of `Behaviours` that should be running.

`Activities` are split into two types:
1. Core activities
2. Additional activities

__Core Activities__ are activities that are _always running_. This means that no matter what the active activity is, these will also be running at the same time as your additional activities.
By default, the `CORE` activity is the only activity in this category.

__Additional Activities__ are activities that act as the 'current' activity your entity is engaged in. Only one additional activity can be active at a time, and setting a new active activity stops the previously active one.

Read more about `Activities` [here](https://github.com/Tslat/SmartBrainLib/wiki/About-%E2%80%90-Activities).

## Schedules
This is a less often used part of the `Brain` system.<br/>
Schedules are a somewhat abstract system that allow for `Brains` to be instructed to use certain activities at certain time intervals.

These are typically used for entities that perform certain roles at certain times of day, such as sleeping and doing actions in a home at night, and going out into the open during the day.

Read more about `Schedules` [here](https://github.com/Tslat/SmartBrainLib/wiki/About-%E2%80%90-Schedules).