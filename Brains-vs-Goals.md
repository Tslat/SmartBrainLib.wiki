One of the first questions asked when someone is looking at or considering the brain system, but aren't yet familiar with it, is:
> "So what's so good about the brain system?"

Which if we're being honest; is a pretty fair question to ask.
Most people who have worked with entities or AI in the past know fairly well how the goal system works (at least at a basic level of understanding), but the brain system is often some kind of vague distant mystery no-one ever really seems to talk about.

I postulate that the reason for this lack of discussion and knowledge is purely because of vanilla's implementation of the brain system leaving it a messy and near-unusable system, but that discussion can be left to the [about page](https://github.com/Tslat/SmartBrainLib/wiki/About).

# So what _is_ so good about the brain system?
To give a full answer requires you understand the intricacies of both the goals and brain systems, which I cover in [How do Goal Selectors Work](https://github.com/Tslat/SmartBrainLib/wiki/How-do-Goal-Selectors-Work) and [How do Brains Work](https://github.com/Tslat/SmartBrainLib/wiki/How-do-Brains-Work) pages respectively.

I can however give a pretty good explanation without going _too much_ into the specifics of the systems.
**NOTE:** As a pre-word, I'll note that the below explanation is based on using the SBL system. It follows the same design philosophy as the vanilla brain system, but it actually makes use of all the benefits that the vanilla system fails to. A lot of the below benefits are just not realised without using something like SBL.

To make things easier, I'll break it down into comparative sections.

## Capability
The simplest and most prominent benefit of the brain system is that it's just downright more powerful than the goals system. By that I mean you can do a lot more with it, making more complex interactive AI and feedback-response loops and functionality, and incorporate more data sets and information streams than will ever be reasonably possible with the goals system.

This is primarily due to several key factors:

1. Behaviours are designed with one function in mind. No more complex multi-facet goals that handle multiple things at once causing conflicts and limiting usability. You can can add in and tweak additional behaviours with little concern for strange and inexplicable conflicts.
2. While goals primarily action-lock other goals with the Flags system (MOVE, LOOK, TARGET, etc), behaviours utilise a dynamic memory-state lock system. Behaviours operate based on whether their conditions are met, rather than whether an arbitrary flag has been marked.
3. Memories are an all-encompassing data storage facility that allow for an entity to arbitrarily keep track of any data it needs to, without needing to rely on more and more in-entity variables and data points.
4. Interactivity of behaviours means that behaviours work together, and collectively work together with sensor input. This is as opposed to goals, where goals are isolated and do their own thing, with little regard for any other goals.
5. Behaviours have multiple layers of prioritisation, allowing for deeper customisation and ordering of behaviours, as opposed to the single integer that goals use.
6. Brains have a built-in memory persistence system. This is an optional (and SBL disables this by default for performance reasons) feature, but when enabled it allows your entity to save the state of its memories through restarts and unloads automatically. This is a very powerful tool that is often overlooked when comparing brains to goals.

## Configurability
Configurability is one of the most important requirements of a good AI system, and yet weirdly the goals system has almost none of it. At most with goals you'll get few primitive constructor parameters that's supposed to act as configuration for an entire goal, but anyone who's used this knows it just doesn't cut it.

Usually you just end up re-implementing the goal entirely in your own class with new logic, which in itself is usually inflexible and just specifically coded to the task at hand.

It might just be me, but this sounds like a really backwards way of doing AI.

Contrast this with the brain system, where behaviours and sensors are innately configurable to their core, with numerous dynamically configurable options and callbacks, and you immediately begin to see where a lot of the power comes from.