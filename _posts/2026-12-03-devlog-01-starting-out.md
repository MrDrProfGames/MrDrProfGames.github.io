---
layout: post
title: "Devlog #1: From an Empty World to Placing Buildings"
date: 2026-12-03
---

Hi Guys! MrDrProfessor here. I love playing factory games, so I decided to build
my own first-person 3D factory game using Godot!

Disclaimer: I'm completely new to game development, so I'm using Claude to help 
me out. I know using AI is pretty frowned upon, but I'm not just telling Claude
to code everything and seeing what it spits out. It's a pretty fun, interactive
development process where Claude helps me, but I'm still writing a good chunk
of the code myself. The screenshot here shows an example of what my Claude
session looks like. We walk through what needs to be implemented, with Claude
handling some of the work, while I work on other parts (with help where needed).

![Working together with Claude](/assets/images/devlog-01/working_with_claude.png)

This first post covers what I've been able to accomplish in the first week with
just a few hours of development: starting from an empty gray world to placing and
removing buildings on a grid.

### What Changed

**A world to walk around in.** We started out development with a wide open world
that has a grid (using a 1m base grid size), with a 1m reference cube. There's a
player that can jump and walk, we started out by tuning gravity strength as you
fall down and adding variable jump height if you release the space bar early.

![Walking around the empty test world](/assets/images/devlog-01/01-just-the-world.gif)

**A building preview.** First thing first for a factory game: a build mode.
Pressing 'B' turns on build mode, and a transparent ghost of the building you're
trying to build follows you (using a RayCast3D). The ghost will snap to the grid,
and the logic checks to see whether the building's grid cells are free. A green
ghost means the cells are free, while a red ghost means they're blocked.

![The green building preview following the player's aim](/assets/images/devlog-01/02-building-preview.gif)

**A build bar.** Can't have build mode without a build bar, how else are you going
to know what you're trying to build? There are 10 slots, which are hot-keyed to the
number keys. Starting out with just a few placeholder buildings, only keys 1, 2, and 3
are bound right now, tied to a conveyor, a miner, and a smelter. Pressing a key again
will de-select whatever option you have selected.

![Switching between buildings on the build bar](/assets/images/devlog-01/03-build-bar.gif)

**Rotation.** Although it was exciting to be able to select different buildings,
I wanted to add building rotation before getting too far. I created a new pair of
key-bindings (scroll wheel up and down) to turn the building 90° at a time. This
was one example of Claude not really understanding the intent. It first wanted me to
just swap the building's width and depth, but that wouldn't really rotate the building about
the placement pivot cell, so I told it about rotation matrices and we made the update.

![Rotating the smelter preview with the scroll wheel](/assets/images/devlog-01/05-rotation.gif)

**Placing and removing.** Once we got rotation working, it was time to actually add
the ability to place buildings in the world. In "build mode" ('B'), left click will
place a building, 'reserving' its cells in the world grid. If you press 'X' you'll
enter "remove mode," where a building you're aiming at will be outlined in red
and a left click will remove it, clearing those cells from the world grid's occupancy
map. Pressing 'esc' will cause you to exit either mode.

![Placing and removing buildings](/assets/images/devlog-01/06-placing-removing.gif)

### What I Learned

It's been an awesome time learning how to write code in Godot 4, and figuring out
bugs along the way. When placing buildings was first enabled, I was actually able
to place a smelter *inside* another smelter. Even though placing a building
reserved the block of grid cells in the world grid properly, the placeholder
buildings were *drawn* taller than the cells that were reserved. The smelter was
reserving 3 cells tall, but it was being drawn at 4.5m (just a silly mistake I made
in the file). That extra 1.5m had no reserved cells to go with it, so the game was
more than happy to let me place another smelter in that top 1.5 meters, even though
the initial smelter had been *drawn* there. The fix was pretty easy: we replaced the 
separate 'placeholder height' with one real height (in meters) for each building,
and it gets rounded up to the number of cells it needs to reserve. That way a building
can't ever actually be larger than the space it has reserved.

### Up Next

* We're going to implement ore veins, and the requirement that miners have to be built next to them
* Conveyor movement implementation to start moving objects along them (starting with mined ore)
* The concept of recipes so that a smelter can turn ore into ingots
* The concept of inventories and storage chests so we can start storing that ore!