---
layout: post
title: "Devlog #7: Modules, Menus, and a New Look"
date: 2026-12-13
---

Hi everyone, MrDrProf here with the first of a two-part update. I made a ton of updates to the game
this weekend and I'm excited to share a bit more. A few quality of life improvements were made,
including a title screen and an in-game menu for saving/loading/quitting.

The first major update here is the introduction of one of the core concepts that I've had in my head
for the game that I've finally begun to implement: building modules. The second major update is
an improvement to the dev assets I'm using for testing so that buildings look a little bit more real.


### What's New
* **Title Screen and the In-Game Esc Menu:**
I'm slowly starting to prepare for a very small pre-alpha test with some friends, which meant that
it was time to add a nice title menu with the option to start a new game or load a previous save. For now
it just has one save slot, but it will be easy to add more in the future. There's now also the standard
in-game Esc menu which allows you to save, load, and quit the game.

![Menus](/assets/images/devlog-07/03-title-screen-menu-screen.gif)

* **Smelters Need Heat! Burner Modules:**
Perhaps the thing I'm most excited about is the concept of building modules. I wanted to come up with
a core mechanic in the game that would separate it from other factory games, and I came up with the idea
of buildings having 'modules' for power (and later for upgrades too). The type of power that a building
requires will vary: smelters need heat to melt down raw ore, so they require a burner module to burn fuel
and produce heat. Miners and assemblers will need to have shaft power input to turn all of their mechanical
parts. I'm starting slow, so right now I've just implemented the burner module for smelters, as you can see
here. The idea is that you'll be able to create new, better modules and just swap them in and out later on.
Once electricity arrives, some of the early modules will be able to be replaced with electric motors and
electric heat generation. Definitely a lot more to come on modules in the future...

![Placing a Burner](/assets/images/devlog-07/01-placing-a-burner.gif)

* **Slightly Better Dev Assets:**
It was starting to get pretty old testing out the game with just a bunch of colored boxes, so I made some
better looking dev assets for testing. Miners now have a rotating head, and smelters and burner modules
have grating to show a slight orange glow. Storage chests were updated (now with a larger, higher capacity
version as well). And buildings have status lights that will blink red if the machine is stalled. I can't
emphasize enough that these are *not* final assets, but they are a huge improvement over the plain colored
box placeholders I had before. I also added some preliminary lighting and a sky to give the game a slightly
better visual look as well.

![Rotating Miner](/assets/images/devlog-07/04-miner-rotating.gif)
![Updated Smelter Design](/assets/images/devlog-07/05-updated-smelter.png)
![Storage Chests](/assets/images/devlog-07/06-storage-chests.png)
![Status Lights](/assets/images/devlog-07/08-status-lights.gif)

### Closing Thoughts
It was high time to get better looking assets into the game, even if they aren't final yet. The game feels way
more real when you're looking at real buildings instead of colored boxes. I'm also super excited to have begun
implementing my idea of modules, I'm really looking forward to seeing how the idea continues to take shape.

### Up Next
* The Assembler
* Floors
* Vertical Conveyors
