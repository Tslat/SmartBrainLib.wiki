SmartBrainLib comes pre-packaged with a number of ExtendedBehaviour implementations for use.

Vanilla does have its own behaviour classes, but it is not recommended to use them unless specifically required.

## Base Behaviour Classes
These are the base classes for SBL Behaviours. These generally don't do anything on their own, and are just abstract superclasses for actual behaviours.

| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| ExtendedBehaviour | Base sensor class for all SBL Behaviours. |  |
| DelayedBehaviour | A behaviour implementation that contains a secondary function that runs after a period of ticks. |
| GroupBehaviour | A base behaviour class that is for sub-behaviours that handle groups of behaviours. Acts as a functional replacement to vanilla's GateBehavior |  |
| FirstApplicableBehaviour | A group behaviour that attempts to run each sub-behaviour in order, until one succeeds. |  |
| OneRandomBehaviour | A group behaviour that attempts to run each sub-behaviour in a random order, until one succeeds. |  |

## SBL Behaviours
These are custom behaviours added by SBL itself
**NOTE:** The below descriptions are based on the behaviours' default settings. Most of these functionalities can be tweaked or changed dynamically with their various configurable options.

### Attack Behaviours
| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| AnimatableMeleeAttack |  |  |
| AnimatableRangedAttack |  |  |
| BowAttack |  |  |
| ConditionlessAttack |  |  |

### Look Behaviours
| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| LookAtTarget | Looks at the current LOOK_TARGET memory value ||

### Move Behaviours
| Class Name | Description | Configurability |
| ------------- | ------------- | ------------- |
| AvoidEntity |  |  |
| EscapeSun |  |  |
| FleeTarget |  |  |
| MoveToWalkTarget |  |  |
| StrafeTarget |  |  |
| WalkOrRunToWalkTarget |  |  |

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

