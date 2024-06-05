# Introduction

OpenRA is often called a "simple RTS" when compared to other games like
StarCraft or Warcraft. However, this description applies *exculsively* to
seasoned players of those games! If you are new, or used to play the original
back in 1995, RA is far from simple. There are some players who think that they
can "figure things out on their own", sneering at those who simply "follow the
meta" instead of devising their own playstyle; while this is certainly possible
(e.g. despro) it is only because they have strong RTS background and have a
powerful sensing of economy, unit control, and positioning. Otherwise, it is
sensible to build up a solid intuition for the game first before experimenting.

Much of the content here is adapted from the
[quasi-official OpenRA Academy](https://academy.openra.net).

# Basics

## Syntax/terminology

Since we will be discussing hotkeys quite a bit, here is some notation:

- \<uppercase letter> denotes a single letter keypress
- \<C-X> = ctrl+\<X>
- \<M-X> = alt+\<X>
- \<S-X> = shift+\<X>
- \<left/mid/right> = left/middle/right-click
- \<X Y> = \<X> followed by \<Y>

Also note that shortcuts involving clicking may differ based on whether you
selected classic/modern control scheme, with the latter being the default and
recommended scheme. We will be assuming the use of the modern control scheme
from here.

## UI mechanics

### Unit queuing

In the build palette on the left, there are a few queues:

- \<E> Buildings
- \<R> Defense
- \<T> Infantry
- \<Y> Vehicles
- \<U> Aircraft
- \<I> Naval

Use the hotkeys to switch between them quickly. For buildings and defenses,
switching to those tabs when construction is complete automatically selects them
for placement, so using hotkeys there provides a massive speed boost to base
building.

- \<S-left> queues 5 units at a time.
- \<C-left> adds a unit to the front of the queue.
- \<mid> cancels unit production queues without pausing production; likewise,
  \<S-mid> cancels 5.
- \<right> pauses a unit production queue.
- \<C-mid> cancels an entire queue.

### Unit control

When units are selected, you can control them as follows:

- \<right> to move them to a location. Units will ignore all enemy units and
  find the shortest path to the destination.
- \<A right> to attack-move them to a location. Units will move to the
  destination but will stop and attack enemy units while moving. **In general,
  never simply move your units, always use attack-move, or else you'll have the
  nasty surprise of watching your entire blob massacred without your units
  fighting back.**
- \<C-A right> to assault-move, which will additionally target buildings as well
  (which attack-move ignores). Useful to kill an unguarded base/expansion.
- Holding 'shift' allows for queuing unit commands like movement orders and
  attack orders.
- \<C> (or clicking on the repair wrench in the top right) then \<left> on a
  vehicle will send it to the service depot to repair; on buildings, the
  building will slowly repair itself up to full health.

## On macro and micro

The playing of an RTS such as Red Alert may be split into two portions: macro
and micro. Broadly speaking, macro concerns itself with economy and production,
while micro is about how individual units are used. It is essential to be
proficient in both; without good micro, all your units will just be thrown at
the enemy and wasted, but without good macro, you will not even have units to
waste.

### Macro

For macro, you want to ensure you never run out of cash, but "floating" (i.e.
having lots of cash—perhaps >$4000) for long periods of time is usually not a
good sign either. It's hard to present any hard numerical recommendations here,
and "you'll get used to it" is the most honest statement; as a very rough rule
of thumb though, you need one harvester per production facility. Exact
calculations are avalilable
[here](https://cdn.discordapp.com/attachments/543298338028650496/550396317365436416/RA_Income_and_Spending.docx?ex=666162c3&is=66601143&hm=81fa0057825b1d19cdd81ba92197d1bc9660cce21878f3057eaded862b5c05e5&)
and
[here](https://docs.google.com/spreadsheets/d/1c68_q5Q6AfilHMNPqb1juV4jDJ6gWVY0FRDfIfMm0S0/edit?usp=sharing),
courtesy of SoScared. Reading them is not really neccesary.

Additionally, the amount of ore on an ore patch obviously matters; on a "dry"
mine harvesters spend a lot of time waiting for ore regrowth, leading to less
efficient mining. Full, "juicy" mines support two harvesters per ore mine, while
dry ones should be limited to one ore truck per mine. Some common beginner
mistakes regarding harvester allocation include not transferring harvesters to a
new expansion, and not building refineries *as close as possible* to ore
patches: every tick spent travelling is a tick not spent harvesting ore.

### Micro

Micro is short for micromanagement. Almost all units in OpenRA are quite
simple-minded creatures: unless told otherwise they will not move, firing
blindly on the nearest enemy unit. It is therefore the job of the distinguished
commander to aid them in overcoming these base instincts and thus make use of
units to their full effectiveness: tanks can be commanded to go forth and crush
enemy infantry, artillery (and especially V2s) called upon to fire onto the
centre of mass, and pillboxes ordered to single out expensive rocket soliders.

However, it should be noted that these tactics do require quite a lot of
clicking. As a new player, a personal recommendation is not to focus too much on
micro first. Macro as it is can already be, to a player new to RTS, quite
overwhelming; it is the author's humble opinion that more attention be given to
that first, as it lays a foundation for the game. While smaller armies can
absolutely win in the face of a larger but poorly-microed force, it requires at
times exceptional skill to do so, far beyond the grasp of a novice. For this
reason, many micro tips will only be mentioned much later into this guide.

# Basic build orders
