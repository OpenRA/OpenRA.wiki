# Introduction

OpenRA is often called a "simple RTS" when compared to other games like
StarCraft or Warcraft. However, this description applies *exculsively* to
seasoned players of those games! If you are new, or used to play the original
back in 1995, RA is far from simple. There are some players who think that they
can "figure things out on their own", sneering at those who simply "follow the
meta" instead of devising their own playstyle; while this is certainly possible
(e.g. despro) it is only because they have strong RTS background and have a
powerful sensing of economy, unit control, and positining. Otherwise, it is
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

## Build orders
