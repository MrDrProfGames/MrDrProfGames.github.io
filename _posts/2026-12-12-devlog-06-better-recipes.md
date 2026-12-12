---
layout: post
title: "Devlog #6: Better Recipes"
date: 2026-12-12
---

Hi everyone, I've got a little bit of a shorter update for you today. I made some improvements to the inventory
screens and recipe selection to help make things look a little better while I'm building up the core functionality
of the game. I've also got a few new resources in the game to start testing out multi-input recipes and production
chains that require a few steps.

### What Changed
* **Improved Crafting Screen Progress Bar:**
The crafting screen got re-oriented a little bit to show the progress bar right under the item being crafted.

![Better Crafting Progress Bar](/assets/images/devlog-06/01-crafting-screen-progress.png)

* **Limits to Item Handler inputs to Machines:**
When item handlers are putting items into a machine with a recipe, they'll now stop once they've put 3 times
the quantity the recipe requires in the input slot. You can still manually put more in, and that 3x multiplier
is still a placeholder number that might move up or down. The idea here is to make manifolding easier, rather
than the first building in a manifold hogging the resources coming down the line, the item handlers will stop,
allowing more items to move further down the manifold.

![Item Handler Input Limits](/assets/images/devlog-06/02-crafting-input-auto-limit.png)

* **New Resources:**
The original test 'ore' has now become copper ore, with iron ore and coal getting added in. This will allow for
some multi-input recipes, and the first fuel source is now in the game (even though I haven't actually made anything
require fuel yet). My little development testing area now has three veins all put together so I can start testing
things out. You can now craft iron and copper billets, and then steel billets from iron billets and coal!

![New Resources](/assets/images/devlog-06/03-new-ores.png)

* **Better Recipe Selection Interface:**
With more resources comes the need to actually have a real recipe selection interface. There is now a 'choose recipe'
button that will pop up a small window with the available recipes to choose from. When you mouse over a recipe it will
show the recipe name, ingredient cost, and the time to craft it.

![Improved Recipe Selection Interface](/assets/images/devlog-06/04-recipe-selection-menu.gif)

### Up Next
* Building modules: powering (and eventually upgrading) buildings
