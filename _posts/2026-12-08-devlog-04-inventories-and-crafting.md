---
layout: post
title: "Devlog #4: Saving, Inventories, and Crafting"
date: 2026-12-08
---

Hi everyone, MrDrProfessor back with another quick update. Last time I said save/load functionality
and inventory screens were up next, and this update covers both! Part of building the inventory
screens also included getting basic crafting working, so I'll also cover the first real crafting machine
(a smelter) and hand crafting. With these final pieces in, the core functionality of a factory game
is finally here! Mine ore, move it around on belts, and craft (smelt) it.

### What Changed
* **Saving and Loading:**
Now that I've got belts and miners working, it was time to be able to actually save the buildings
I've been testing with. Hotkey F5 quicksaves and F9 quickloads, which makes it much faster as I'm developing
all of these features. The save file stores the factory (every building, which cell it's in, which direction
it faces, every item on every belt, etc.) plus the player and their inventory. It isn't flashy, but it means
I can finally build something, close the game, and come back to it later.

* **Storage Chests and the Smelter:**
The storage chest is exactly what it sounds like: a box that holds items. Item handlers can put items into
it and take them back out. Nothing super fancy about a storage chest, but it's a useful thing for testing
out inventory screens. Meanwhile the smelter is our first crafting building. It takes ore in and turns it
into billets, and just like the miner, it stalls when its output is full. I'm going with 'billets' here
instead of ingots just to try and be a little unique.

* **Inventory Screens:**
Pressing the Tab key opens your inventory, while pressing E on a building opens its inventory next to yours.
Items move the way you'd expect from other games: click to pick up a stack and put it down, right click to
split it in half, Shift+left click to send a stack to the other side, and Ctrl+left click will move every
stack of that item at once to the other side. You can also Shift+right click to get a menu to pop up so you
can select an exact amount of an item, rather than just relying on cutting stacks in half.

![The inventory screen](/assets/images/devlog-04/laptop_01-inventory-screen.gif)

![A storage chest's inventory next to the player's](/assets/images/devlog-04/laptop_02-building-player-inventory.png)

* **Sort and Move All:**
There's also a Sort button and a "move all" arrow for emptying a building in one go. Looking at it now,
I think I need to adjust the "move all" arrows so that they're next to each other on each inventory.
I think that will look better in the end, but I'm not really worried about minor details like that for now.

![Move all button](/assets/images/devlog-04/03-inventory-move-all.png)

* **Hand Crafting:**
The inventory screen also has a crafting panel. Clicking a recipe adds it to a crafting queue, which shows
under your inventory and in the corner of the screen while you keep playing. Left click queues one, right
click queues five, and Shift+left click queues as many as you can afford. Clicking a craft in the queue cancels
it and frees up its ingredients.

![Hand crafting with the crafting queue](/assets/images/devlog-04/laptop_02-crafting-screen.gif)

### What We Learned / Design Note
The crafting queue was more interesting to design than I expected. The question I came to was: when you queue up
something to craft, when do the ingredients leave your inventory? If they leave your inventory as soon as you queue
the craft, you lose track of them. I'm sure if that was the case, some players would also abuse that to gain extra
inventory space. On the other hand, if they stay in your inventory until the craft finishes, you could spend them
on something else and then the crafting queue would get stuck. Our solution was to reserve the ingredients for
everything in your crafting queue. The ingredients stay in your inventory, shown dimmed with a gear icon, but nothing else
can use them while they're reserved. If you cancel the craft, the reservation is canceled and you can use those
materials for other things.

### Up Next
* Buildings as items: placing a building uses up one you've crafted
* A starter smelter in every new game
* A building crafting screen that shows crafting progress
