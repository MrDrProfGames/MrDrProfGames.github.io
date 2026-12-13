---
layout: post
title: "Devlog #8: Assemblers, Floors, and Vertical Conveyors"
date: 2026-12-13
---

Hi everyone, MrDrProf here with the second of this two-part update. I've finally made an assembler building,
so you now have a way to automate crafting everything that you previously had to do by hand. I've also added
in floors and vertical conveyors.

### What's New
* **The Assembler:**
You might have spotted it in some of the images from the last update, but I've finally added in the basic
assembler building. Nothing too special here, other than it will be the main workhorse for combining items
to produce new ones. In general, if you can craft it by hand, you can make it in an assembler.

![New Assembler Building](/assets/images/devlog-08/01-new-assembler.png)

* **Floors:**
Every factory needs floors, so I've finally got a dev asset for floors made. Now you can place big swaths
of floors across your budding factory to give your buildings a nice firm foundation.

![Placing Floors](/assets/images/devlog-08/02-placing-floors.gif)

* **Vertical Conveyors:**
With floors comes the natural need to get your items to and from different levels of your factory, so I've also
implemented vertical conveyors. They don't have much of a real asset right now, they're sort of just translucent
vertical shafts, but it's good enough for now to get items from one level to another. As you can see they still need
a bit of work, I need to get it so the items face the same direction going up/down that they did when they entered,
but it's a working start.

![Vertical Conveyors](/assets/images/devlog-08/03-vertical-conveyors.gif)

* **Updated Belts:**
You can also see in a lot of the new images / gifs that my temporary item asset on belts has changed from a cylinder
to a weird little double-trapezoid shape. I wanted to increase the size of items on the belt, so I picked a shape that
would allow me to make items a bit larger on belts. This shape is really just the footprint that the in-game item assets
will need to fit into when they're placed on a belt. I also reduced the number of items that could fit onto a belt down
to 2 items per cell. Of course, belt throughput is still set by items per minute, so it just changes the visual speed
that the items move. I also added a little cover to belt junctions, it may or may not stay. Occasionally there's some
small item clipping in splitters, so I tried to add something that could obstruct the visuals a little bit.

### Closing Thoughts
With all of these updates, I'm finally getting close to the point where I can ask some of my good friends to test
out this game in a sort of pre-alpha test. Obviously the in-game graphics/assets/visuals are light-years away from
where they need to be for a real game, but for the purposes of testing game mechanics, it's a really good start.

### Up Next
* Game Tiers and the Item Depot
