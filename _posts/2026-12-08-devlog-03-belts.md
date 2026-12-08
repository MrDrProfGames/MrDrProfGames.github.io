---
layout: post
title: "Devlog #3: Belts, Belts, and more Belts"
date: 2026-12-08
---

Hi everyone, MrDrProfessor with another progress update. This past weekend was all about belts. Belts
represent one of the core mechanics of a factory game, so I wanted to make sure I was designing a
belt system that worked properly and would give players flexibility as they laid out their factories.
Here's a quick look at what I was able to accomplish this weekend.

### What Changed
* **Hand-Placing Items on Belts and Watching Them Move:**
In order to test out the functionality of items moving along belts, I set up the ability to place
items directly onto the belt. Most factory games allow you to pick items up off belts, but not place
them on belts. I plan to keep this feature going forward though, because I find it quite useful.

![Placing an item onto a belt](/assets/images/devlog-03/01-belt-item-placement-and-movement.gif)

* **Belt Splitting and Merging:**
Moving items on belts is one thing, but getting them to properly merge and split in junctions is the
most important thing. Here are some examples of how the belts look with our dummy items merging and splitting,
plus an example of a splitter handling an output leg that is backed up.

![Demo of items merging and splitting](/assets/images/devlog-03/03-belt-splitting-merging.gif)
![Splitting when an output is backed up](/assets/images/devlog-03/03b-belt-splitting-full-output.gif)

* **Belt Smart Placement:**
I was starting to get sick of the white box we made to represent the 'front' of our dummy placeholder
buildings, so instead we put blue and orange chevrons on the belts to indicate where items come in (blue) and
go out (orange). We then worked on 'smart' belt placing, so that you can rotate a belt, and it still knows
how to connect to belts next door. The smart belt placement will automatically create splitters and mergers
based on how you place the belts, so placing a belt coming off the side of another belt will automatically
create a splitter, while a belt running into the side of another one will create a merger.

I didn't remember to grab a gif of it for this post, but you also have the ability to 'lock' belts so that
they don't automatically adjust their inputs/outputs based on placing another belt next to them.

![Belt smart placement](/assets/images/devlog-03/04-belt-smart-placement.gif)

* **Item Handlers:**
Rather than having to hand place everything on the belts to test them out, this felt like the natural point
to build the logic for item handlers to take items from machines and put items in them. This involved making
sure the item handler was able to properly detect the input and output inventories of a machine and place or
pull items from the right spot.

![Item handler](/assets/images/devlog-03/laptop_05-item-handler.gif)

* **Chain Placing Belts and Reversing:**
If you had to place all your belts individually, you'd probably quit the game. So next on the list was adding
the ability to chain-place belts. Sometimes I'll place belts starting from a machine output going to the input
of the next machine, or I'll start from the input and move backwards to the output, so it was imperative
that you be able to reverse the direction of belts as you place them.

![Belt chains](/assets/images/devlog-03/laptop_06b-conveyor-chains-reverse.gif)

* **Picking up Items off Belts:**
Last, but not least, for this update was picking items up off of a belt, and making sure the game recognized
where you were pointing so it picked up the appropriate item. You can also see that the belt adjusts to reversing
its direction even with items on it.

![Picking an item off a belt](/assets/images/devlog-03/laptop_07-conveyor-pickup-reverse.gif)

### What I Learned
As one of the fundamental mechanics of every factory game, making sure belts work properly is super important.
There was a lot of debugging that had to be done, especially with handling belt reversals and some weird
interactions between smart belt placement and belt reversals.

I'm sure there are some edge cases I wasn't able to find, but for now the belts seem to be working really
well. I'm super happy with the results so far, even if the visuals are temporary and quite lacking.

### Up Next
* Basic Save / Load functionality
* Inventory Screens
