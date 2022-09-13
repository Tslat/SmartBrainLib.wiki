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

# Operation
