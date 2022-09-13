Goals and Goal selectors are the current 'standard' of entity AI in Minecraft.
It's the system most of us are already familiar with, and it's the simplest system we have.

Even with that being the case however, there's still some nuances in the way the GoalSelector system works that might be worth knowing for those who use it.

# Usage
All `Mob`s are given two goal selectors by default:
1. The action goal selector. This selector is responsible for the main "AI" of the mob. Normally you would add all of your primary goals to this selector.
2. The targeting goal selector. This selector is almost exclusively responsible for finding an setting the attack target of the mob. Normally you would add your anger, hurt by, and target goals to this selector.

Neither of these selectors are specialised, they are just two instances of the same thing so that different goals can be used without conflicting with one-another. Goals in one selector have no direct impact on goals in another selector.

You can add additional goal selectors if you wish, but you will need to tick them manually to make them function.

Goal selectors are instantiated in the entity's constructor, with the goals added in the `registerGoals` method, which is called at the end of the Mob constructor

## Flags
Flags are the functional marking system of goal selectors that tell the selector what kind of functionality the goal handles. There are only four options available: `MOVE`, `LOOK`, `JUMP`, `TARGET`.
A goal can set any combination (or none) of these flags as relevant to itself via the `setFlags` method, in the constructor of the goal.
Interestingly, these flags actually serve two different purposes simultaneously:
1. They tell the goal selector that when attempting to start a new goal, if any currently running goals have a flag that the new goal has, the new goal should not run.
2. They tell the goal selector that if it has been told not to run any goals with a certain flag, then all currently running goals with that flag should be stopped, and any new goals with that flag should not be run.

Most people are aware of #1, but not a lot of people are aware of #2.

#2 is handled by _control flags_. These are flags set in `GoalSelector#disableControlFlag` that identify functions of AI that the should should not perform. By default, this is used by Minecraft to prevent entities moving if they have been leashed, are being ridden by another entity, or are in a boat. Interestingly, the same does not apply to Minecarts.

The control flags can be similarly removed via `GoalSelector#enableControlFlag`. This does not immediately restart any goals that had been previously stopped due to a control flag's activation.

# Operation
Every second tick (starting on the 1st tick of the mob), in the mob's `serverAiStep` method, both goal selectors will have their `tick` method called.

The goal selector then does the following, in this order:
1. Loop over all goals. If the goal is running and either contains a control flag that has been disabled or the goal returns false to `canContinueToUse`, stop the goal via calling `stop`
2. Loop over all currently running goals (even if they had been stopped in #1). If the goal returns false to `isRunning`; remove the control flag that goal is responsible for so that other goals can take its place
3. Loop over all goals. If the goal is not currently running and doesn't contain a control flag that has been disabled and returns true to `canUse` and either doesn't use any control flags that currently running goals also use or the currently running goal with a matching flag returns true to `isInterruptible` or has a lower priority (higher value); start the goal via `start`, and stop any other goals that had matching control flags via `stop`.
4. Loop over all goals. If the goal is running, tick it via `tick`

Every other tick (starting on the 2nd tick of the mob), both goal selectors instead have their `tickRunningGoals` method called directly, but with a slight change. In this tick, only goals that return true in their `requiresUpdateEveryTick` method will be ticked. 
Functionally this means that goals will only tick every second tick if `requiresUpdateEveryTick` returns true. This is done to reduce CPU cost of goals.
