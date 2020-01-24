# Poppendieck, M. and Poppendieck, T. (2003). _Lean Software Development: an agile toolkit_

Aha, here’s the mother lode. This book discusses so many of the core agile techniques, and brings together their theoretical underpinnings. To this extent, much of my experience reading it was characterised by a sense of familiarity and recognition, offset by the moments of insight you get when you encounter someone else’s view of familiar territory.

However, there were several ideas and reframings that jumped out at me:

## Production vs Development

The Poppendiecks make a distinction between Production and Development. They talk about physical production lines, and how the principles that underpin them are different from those for physical product development.

They take the example of Toyota motor vehicles and discuss how the Toyota _Production_ System ([[Ohno 1988]]) focuses on producing a product that has already been designed. (It's worth noting that the TPS explicitly accommodates variability in the configuration of products: each vehicle is different; but this appears to be a mix-and-match variability: each vehicle is not specifically designed from scratch.)

They then examine examples from Toyota’s product development methodologies. The key example is the development of the die used to fabricate the metal panels of the vehicle’s shell. This is a high-cost, low quantity machine part that is then used as part of the production line to create many vehicle parts. Toyota work closely and iteratively with their suppliers to refine the shape of the die, whereas many other motor manufacturers only start creating the die when the final product is fully specced out.

Having talked about physical product development, the Poppendiecks turn to software. They characterise software _development_ as a Development, rather the Production activity, and argue that lessons from physical industry should be learnt from physical product Development, not Production.

What I find illuminating about this is that explains many of the frustrations we encounter when trying to implement agile software development.

First, it explains how attempts within an agile environment to transfer lessons from physical production to software development lead to unsatisfactory results. These are practices suited to the production of predesigned parts, not the development of new designs. This can lead to a sense that we’re using one-size-fits-all processes (think of the configuration of a team board and its uniform division into columns).

Second, it accounts for the frustrations of Water-Scrum-fall processes. This often happens when teams are encouraged (or enjoined) to work in agile ways, yet have very little say in the shape of the final product. Iteration on the design tends to be very localised, disruptive discoveries are not accommodated, clients changing their mind leads to dismay, and product managers are frustrated and disempowered. Demos feel like box ticking exercises, retrospectives focus on internal processes rather than iterating on the product, and planning sessions focus on replenishing the backlog, rather than weighing up clients’ priorities. In this case, the organisation context demands a Production process (progressively building a pre-specified product), and the teams’ desire and attempts to implement a Development process are frustrated.

It’s also interesting to reflect how these two paradigms parallel the linear vs cyclical concepts of time discussed _intra alia_ by Eliade ([[1949|Eliade 1949]]). Production demands linear thinking, where every event follows and is caused by previous events (think Gantt charts), and where mistakes jeopardise progress towards a pre-established goal; on the other hand Development has closer parallels to a cyclical approach, in which experiments can be carried out within the safe context of an interative process, with the opportunity to wipe the slate and try another approach from one interation to the next.

This comparison can be pushed harder if we look at the rituals associated with Waterfall and Agile methodologies. We could perhaps speculate about the eschatology of Waterfall projects, with a terminal crisis leading to a final reckoning, or perhaps a relentless march into the heat-death of the project. On the other hand, the ceremonies of many agile frameworks echo traditional end-of-year rituals, with the ludic orgies and confessional moments of the retrospective leading to renewal and rebirth as the new iteration commences. 

## Experiments

The Poppendiecks mention a few powerful concepts under _Amplify Learning_.

They talk about the importance of taking a breadth-first approach to software development, trying various approaches and then synthesising the successes. They refer to this as ‘Set-Based Design’: you try a set of approaches in order to keep your options open as long as possible.

They also talk about the value of failure. If we’re to learn from our experiments, they can’t all deliver the required results, as we’ll never be able to calibrate our model. Instead, we need to a healthy number of _failed_ experiments. We find ourselves in the situation where success is failure, and failure is success.