SmartBrainLib comes pre-packaged with a number of ExtendedBehaviour implementations for use.
Each behaviour's customisability is in addition to any customisability of its super classes.

Vanilla does have its own behaviour classes, but it is not recommended to use them unless specifically required.

## Base Behaviour Classes
These are the base classes for SBL Behaviours. These generally don't do anything on their own, and are just abstract superclasses for actual behaviours.

| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| ExtendedBehaviour | Base sensor class for all SBL Behaviours. | * A callback to run when the task is starting <br>* A callback to run when the task is stopping <br>* How long the behaviour should run for at maximum <br>* How long the behaviour should cooldown between uses <br>* The additional condition to pass to activate |
| DelayedBehaviour | A behaviour implementation that contains a secondary function that runs after a period of ticks. | * The callback to run when activating the delayed function <br>* The delay before activating the delayed function |
| HeldBehaviour| A behaviour implementation that continues running `tick` once started, keeping an active running time counter ||
| RepeatingBehaviour | A behaviour implementation that wraps a child behaviour, automatically restarting it when it ends. | * When to stop repeating <br>* Optionally, how many times to repeat for |
| GroupBehaviour | A base behaviour class that is for sub-behaviours that handle groups of behaviours. Acts as a functional replacement to vanilla's GateBehavior ||
| FirstApplicableBehaviour | A group behaviour that attempts to run each sub-behaviour in order, until one succeeds. ||
| OneRandomBehaviour | A group behaviour that attempts to run each sub-behaviour in a random order, until one succeeds. ||
| SequentialBehaviour | A group behaviour that attempts to run each sub-behaviour in order, returning to the first once the entire list has been traversed | * A short-circuit predicate to early cancel the entire run |
| AllApplicableBehaviours | A group behaviour that attempts to run each sub-behaviour in order. This is typically used for grouping behaviours together for easier condition-handling ||

## SBL Behaviours
These are custom behaviours added by SBL itself
**NOTE:** The below descriptions are based on the behaviours' default settings. Most of these functionalities can be tweaked or changed dynamically with their various configurable options.

### Attack Behaviours
| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| AnimatableMeleeAttack | Performs a melee attack and a _swing_ aimed at the current ATTACK_TARGET if within melee range | * The interval in which the entity should be able to attack |
| AnimatableRangedAttack | Performs a ranged attack and a _swing_ aimed at the current ATTACK_TARGET | * The interval in which the entity should be able to attack <br>* The radius in which the entity should be able to fire on targets |
| BowAttack | Extension of AnimatableRangedAttack, but specific for timing and handling a bow ||
| ConditionlessAttack | Arbitrarily executes a _swing_ and sets the ATTACK_COOLING_DOWN memory regardless of whether the entity has a target or not | * The interval in which the entity should be able to perform the attack <br>* Whether the entity should require an attack target or not <br>* The callback to run when activating |

### Look Behaviours
| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| LookAtTarget | Looks at the current LOOK_TARGET memory value ||

### Move Behaviours
| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| AvoidEntity | Moves the entity away from nearby applicable entities if they are close enough | * The predicate to determine if the entity should be avoided <br>* The distance an avoided entity should be allowed before retreating <br>* The distance away from the avoided entity before stopping running away <br>* The movespeed modifier for when running away |
| EscapeSun | Sets the WALK_TARGET memory to a safe position if caught in the sun | The movespeed modifier for when the entity follows the path |
| FleeTarget | Runs away from the current ATTACK_TARGET | * The max distance to attempt to flee to <br>* The movespeed modifier for when the entity runs away |
| MoveToWalkTarget | Moves to the current WALK_TARGET memory value, noting the CANT_REACH_WALK_TARGET_SINCE memory value if applicable ||
| StrafeTarget | Evasively strafe side to side whilst facing the ATTACK_TARGET memory value | * The predicate to determine when the entity should stop strafing <br>* The distance the entity should attempt to keep away from its target <br>* The movespeed modifier for when the entity strafes |
| WalkOrRunToWalkTarget | Same as MoveToWalkTarget, but sets the _sprinting_ entity flag if the movespeed modifier for the current path is > 1 ||

### Path Behaviours
| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| SetRandomWalkTarget | Sets the WALK_TARGET memory to a random nearby pathable position | * The radius of the search for nearby positions <br>* The movespeed modifier for when the entity follows the path |
| SetWalkTargetToAttackTarget | Sets the WALK_TARGET and LOOK_TARGET memories to the current ATTACK_TARGET memory value | * The movespeed modifier for when the entity follows the path |

### Target Behaviours
| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| SetAttackTarget | Sets the ATTACK_TARGET memory based on the NEAREST_ATTACKABLE memory | * The predicate to check for a valid target <br>* The target finding function |
| SetPlayerLookTarget | Sets the LOOK_TARGET memory based on the NEAREST_PLAYERS memory | * The predicate to check for a valid player |
| SetRandomLookTarget | Sets the LOOK_TARGET memory based on a random nearby position | * The chance to run the behaviour <br>* The provider to determine the amount of time to look for |
| TargetOrRetaliate | Sets the ATTACK_TARGET memory based on on a list of potential target sources in priority order | * The predicate to check for a valid target <br>* The memory module to prioritise finding a target from |

### Miscellaneous Behaviours
| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| AvoidSun | Sets the entity's path navigator to avoid the sun if it's day time and the entity isn't wearing a hat. Used for skeletons & zombies ||
| CustomBehaviour | A behaviour module that does nothing on its own, and simply allows a custom callback to be defined at instantiation. Useful for simple specific behaviours | * The callback to run when activating |
| Idle | Do nothing. ||
| ReactToUnreachableTarget | Runs a callback when the entity has been unable to reach its target for a customisable number of ticks. | * The number of ticks to wait before activating <br>* The callback to run when activating |

