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

This is primarily due to a few key factors:

1. Behaviours are designed with one function in mind. No more complex multi-facet goals that handle multiple things at once causing conflicts and limiting usability. You can can add in and tweak
