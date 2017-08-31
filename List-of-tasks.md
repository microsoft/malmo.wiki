**Demo of reward for damaging mobs**

Run hit_test.py. A siple agent with a diamond pickaxe randomly walks around an arena, which is filled with pigs and sheep. The spawners were put inside an animation object, which moves them out of range of the player after a short period of time. Otherwise they will just keep spawning and as soon as the agent kills a sheep, it will be replaced. When the agent attacks a sheep it gets a reward of 1. Alternatively when it attacks a pig it gets a reward of -1. Notice that the agent hits the sheep and often tries to avoid the pigs, in order to maximize the reward.

These lines:

> los = ob[u'LineOfSight']
>                 type=los["type"]
>                 if type == "Sheep":
>                     agent_host.sendCommand("attack 1")
>                     agent_host.sendCommand("attack 0")

use the 'line-of-sight observation' to help the agent to determine when to hit and when not to hit.

The agent also prioritise going to areas with the largest sheep population. (Using the 'nearby-entities observation'-see lines 214-239.)This, again, would maximize the reward.
When the mission ends and before the next mission starts, a reward signal comes in-
Then the platform will automatically start the next mission.