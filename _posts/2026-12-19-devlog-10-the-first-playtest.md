---
layout: post
title: "Devlog #10: The First Playtest"
date: 2026-12-19
---

My last post said that game tiers and an objective depot were up next, and I mostly followed that. I started out by doing a couple more updates, including removing my last building placeholder box and giving item handlers a real shape. Some quality of life updates for belts also came, giving players better control of swapping belts to junctions. Vertical belts also got an improved look so the items actually rise on platforms now. Burners now have output power and smelters have an actual power requirement. And then finally we've got objectives that will display in the upper left, and an objective depot as a placeholder building to deposit the items required for tier upgrades.

### What's New
* **Item Handlers:**
I'm really excited about these item handlers. It took quite a bit of trial and error to get something that looks good, but they ended up in a really nice spot. The arms stretch out to grab items and pull them back before the item handler rotates around to place the item. Item handlers are able to directly transfer building to building, as well as do 90 degree turns for items.

![Item Handlers](/assets/images/devlog-10/01-new-item-handlers.gif)

* **Improved Vertical Belts:**
The first implementation of vertical belts didn't actually have real animated shelves raising or lowering the parts, so the items just went straight through the placeholder shelves. Now the shelves rise up carrying the items properly. For right now vertical belts are a different item, but eventually they'll be regular belts that are just placed in a different mode.

![Improved Vertical Belts](/assets/images/devlog-10/02-better-vertical-belts.gif)

* **Better Belts:**
Placing belts got a bit of an upgrade, with arrows showing the direction the belts are moving.

![Belt Placement Arrows](/assets/images/devlog-10/04-belt-placement-arrows.png)

There's also a new hotkey (T) to swap belt junctions more easily.

![Switching a Junction](/assets/images/devlog-10/05-belt-junction-swapping.gif)

* **Burner and Smelter Power:**
Burners now give a set amount of power, and smelters have a display showing their power consumption as well as the burners powering them.

![Smelter Power with Multiple Burners](/assets/images/devlog-10/03-smelter-multiple-burners.png)

* **Objectives and the Objective Depot:**
The game now finally has some objectives to serve as a light introduction and guide players starting a new game.

![Objective Display](/assets/images/devlog-10/01-objectives.png)

I've got a placeholder objective depot in place for players to connect belts and deliver items required for the objectives.

![The Objective Depot](/assets/images/devlog-10/01b-objective-depot.png)

### The First Playtest

With all of this done, the game was finally in a state where I could package it up and send it to a friend to do the very first playtest. It's hard to believe that in just a couple of weeks I've got a working game that's far enough along that I actually have someone playtest it.

I got some really good feedback from the first playtester, the best part of which was that he said he would have kept playing if there was more. Belt placement waypoints were well-received, vertical belts worked, and belt junctions and port mode made sense. He was expecting R to rotate buildings by 90 degrees, when it only did 180 degree rotations (scroll did the 90 degree rotations), but that was a nice and easy fix. The arrows for item handlers also needed to be a bit more clear, another easy fix.

### Closing Thoughts
As basic as it is, the game is finally "playable," which is really exciting. There's so much to be done yet, but progress is progress.

### Up Next
* Real Terrain
* Better looking ore nodes