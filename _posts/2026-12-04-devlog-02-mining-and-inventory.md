---
layout: post
title: "Devlog #2: Mining & Inventories!"
date: 2026-12-04
---

Howdy everyone, MrDrProfessor with a second progress update. I got quite a bit done today,
which is super exciting. I've been learning a lot, with Claude providing a lot of nice guidance
on *what* code to write as well as helping me improve the efficiency of the code I've written.

Here's an example of the function I wrote to determine if the world grid was free to place a building.

![The code I wrote](/assets/images/devlog-02/02-claude-code-suggestion1.png)

Claude read that and gave me a few suggestions, helping improve my coding knowledge and making
the codebase itself more readable and efficient.

![Claude's suggestions](/assets/images/devlog-02/02-claude-code-suggestion2.png)

### What Changed
* **Building Placement Rules:**
Building placement rules were added in so that miners can only be placed next to ore veins. This type of logic
will be useful again later when other buildings have to be restricted, like buildings that must
go next to or on top of water.

![Placing a miner: only next to ore veins](/assets/images/devlog-02/01-miner-placement-rule.gif)

* **Initial Inventory and Item Production:**
We added in the rough workings of the inventory system. We had no way to display inventory yet, so we 
started out by just having the miner print to the terminal how much ore it had. A nice little feature
is that when the miner's output inventory is full, it changes color to indicate it has "stalled."

![Inventory handling](/assets/images/devlog-02/03-filling-and-stalling.gif)

* **HUD Inspection Label:**
It didn't feel good to have to view the console, so we realized that it would be good to implement
an inspection label in the heads up display (HUD). Now when you're targeting a building with an inventory,
the inspection label will name the building, and show its inventory. In this case, it's showing that
the miner is full of ore at 50 / 50 and is stalled from producing more ore while the output is full.

![HUD inspection label](/assets/images/devlog-02/03-label-text.png)

* **Hand Gathering:**
While working to flesh out the inventory system, it felt like the right time to implement hand gathering.
Now we can walk up to our test ore vein and hold left click to start gathering, with a HUD inspection label
showing the progress, as well as how much of the item we already have in our inventory.

![Hand gathering](/assets/images/devlog-02/04-hand-gathering.gif)

* **Player Actions - Taking Building Inventory:**
The last thing I'll cover in this update continued on the theme of getting the basics of the inventory system
working. Now the player can walk up to a building and hit 'E' to take all of the building inventory
and put it in their own inventory. We did a little future-proofing here: since our test building is a miner it
just has one inventory: the output. But other buildings like a smelter might have multiple types of inventory,
such as input and output, and we don't want to take the input inventory when we hit 'E'.

![Inventory take all](/assets/images/devlog-02/05-inventory-take-all.gif)

### What We Learned / Design Note
We had lots of good discussions on the best way to build up the code base to support future design ideas.
One good example of that was hand-gathering vs player actions like taking the inventory from a building
by pressing 'E.' At first the take inventory was going to function under a HandGatherer node, but we realized
with future features like tools, it wouldn't make sense to do that, so we added an InteractController,
similar to our BuildController.

We've also laid out a 'design ideas' file and every time I have a new idea, or I want to clarify an existing
idea/concept, it goes into the design ideas. When we start implementing features, we think about the
implications of how we implement something and how we can 'future proof' the code we write to account
for the things coming in the future.

### Up Next
* Basic Save / Load functionality
* Basic conveyor item handling
