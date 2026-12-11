---
layout: post
title: "Devlog #5: Building Costs and the Hotbar"
date: 2026-12-10
---

Hi everyone, MrDrProfessor back with another update. The last post had a few items on the list that have
been handled. First off was treating buildings as items, and placing a building would 'use' up that item
from your inventory. I also wanted to add a starter smelter. While there's no real story, visuals / environment,
or even a real name for the game, eventually the game will need some sort of narrative, which is probably
going to require some sort of start for the player: in this case a starter smelter is placed so that you
can mine ore by hand and start smelting it. It's pretty slow, but it's just there to get you started
so you can turn that early gathered ore into billets and then build your own, more efficient smelter.

The hotbar also got a pretty big rework, so you can drag/drop items to and from your inventory onto the hotbar.
Right now I'm defaulting to 4 swappable hotbars, using Ctrl+scroll to swap between them.

### What Changed
* **Buildings Are Now Items That Cost Materials:**
Buildings are treated as items now. After you craft a building by hand (or eventually - an assembler crafts
it for you) it gets added to your inventory. When you want to place a building by selecting it in the
hotbar, you'll enter build mode and see the placeholder ghost pop up. If you don't actually have one of
that building in your inventory, the ghost will be red and you won't be able to place it.

* **The Hotbar:**
The first implementation of the hotbar was really just a placeholder to allow for easy selection of buildings
to place. Now that buildings are considered items, the hotbar needed a bit of a rework. Every slot on the hotbar
now points to an item (any item), and it shows the quantity you have in your inventory. If you don't have any
of that item, it'll dim out. As I said above, selecting a building will automatically put you in build mode now.
You can use Shift+scroll to move along the hotbar, or just use the number keys as usual.

![Switching hotbar slots and bars](/assets/images/devlog-05/01-hotbar-swapping.gif)

* **Arranging the Hotbar:**
The real quality of life update here is that you can drag and drop items from your inventory onto the hotbar.
The first implementation of the hotbar didn't allow this, which obviously needed to change now that the game
is slowly starting to take better shape. It's pretty standard hotbar behavior, dragging an item from one slot
on the bar to another behaves just like you'd expect.

![Putting items on the hotbar from the inventory](/assets/images/devlog-05/02-hotbar-arranging.gif)

* **Rotation:**
Honestly one of my biggest pet peeves so far was that I didn't really like how rotation was implemented. I had
implemented a 'pivot' point that the building was rotating around, and it just didn't feel very natural. Every
time I started a new game to test something, I'd go to place a miner next to the test ore patch, and rotating
it around the pivot you were pointing at just felt wrong. Now rotation causes buildings to rotate about their
own center, which feels a lot more natural.

![Rotating a miner in place](/assets/images/devlog-05/03-rotating-in-place.gif)

* **Playtesting the Controls:**
Throughout the last few days I've been playing around with the controls to try and make things feel more natural.
Once the hotbar was functional I thought I wanted just a regular scroll to move along the hotbar, but that meant
rotating a building had to become Shift+scroll, which ended up not feeling very good, so I swapped those. Not
the biggest thing, and the final game will have adjustable hotkeys anyways, but hopefully the defaults will
feel pretty natural for most people.

### What We Learned / Design Note
A few of the other things that were incorporated in this latest round of development were really just under-the-hood
updates. One of the key things about factory games is that players like efficient factories, so if there's any math
underneath that is susceptible to rounding error, you might see inefficiencies pop up. The way I've handled this is
to implement things as whole numbers under the hood. The speed of a building is really converted into a whole number
of 'progress' units, and the progress of a process (mining by hand, a smelter smelting, etc.) is incremented by
adding 'units' of progress. Every physics tick is worth 720 units of progress for a machine operating at its
base speed. I picked 720 because it's a number that divides evenly with a lot of divisors (2, 3, 4, 5, 6, 8, 9, etc.).
The total units of progress required for a craft is the crafting time (in seconds) multiplied by the number of ticks
per second (60) multiplied by the number of progress units per tick. So a 1 second craft requires: 1 x 60 x 720 = 43200
units of progress. If a machine is operating at 2x speed, it will get twice the progress per tick, so 2x720=1440 units
of progress per tick, cutting the time to finish in half, as expected.

### Up Next
* Actual recipe selection for buildings
* An improved crafting screen showing progress
* Recipe tooltips will show how much of the item you have in your inventory vs the recipe requirements
* A new test resource!