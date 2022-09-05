SmartBrainLib comes pre-packaged with a number of ExtendedBehaviour implementations for use.

## Base Behaviour Classes
These are the base classes for SBL Behaviours. These generally don't do anything on their own, and are just abstract superclasses for actual behaviours.

| Class Name | Description |
| ------------- | ------------- |
| ExtendedBehaviour | Base sensor class for all SBL Behaviours. |
| DelayedBehaviour | A behaviour implementation that contains a secondary function that runs after a period of ticks. |
| GroupBehaviour | A base behaviour class that is for sub-behaviours that handle groups of behaviours. Acts as a functional replacement to vanilla's GateBehavior
| FirstApplicableBehaviour | A group behaviour that attempts to run each sub-behaviour in order, until one succeeds. |
| OneRandomBehaviour | A group behaviour that attempts to run each sub-behaviour in a random order, until one succeeds. |

## SBL Behaviours
These are custom behaviours added by SBL itself

### Attack Behaviours
| Class Name | Description |
| ------------- | ------------- |
|  |  |

### Look Behaviours
| Class Name | Description |
| ------------- | ------------- |
|  |  |

### Move Behaviours
| Class Name | Description |
| ------------- | ------------- |
|  |  |

### Path Behaviours
| Class Name | Description |
| ------------- | ------------- |
|  |  |

### Target Behaviours
| Class Name | Description |
| ------------- | ------------- |
|  |  |

### Miscellaneous Behaviours
| Class Name | Description |
| ------------- | ------------- |
| AvoidSun | Sets the entity's path navigator to avoid the sun if it's day time and the entity isn't wearing a hat. Used for skeletons & zombies |
| CustomBehaviour | A behaviour module that does nothing on its own, and simply allows a custom callback to be defined at instantiation. Useful for simple specific behaviours |
| Idle | Do nothing. |
| ReactToUnreachableTarget | Runs a callback when the entity has been unable to reach its target for a customisable number of ticks. |

