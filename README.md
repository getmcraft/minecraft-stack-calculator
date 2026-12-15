# Minecraft Stack Calculator

Type how many items you need and see the number of stacks, chests and shulker boxes. Made for players who plan large builds in survival.

**Open it: https://getmcraft.github.io/minecraft-stack-calculator/**

## Example

5,000 stone bricks are 78 full stacks and 8 items. They fill 79 slots, so you carry 3 shulker boxes.

## Features

- stack sizes of 64, 16 and 1
- a table with the size of every common container
- a list of items that stack only to 16
- works on phones and without an internet connection once it is saved

## Run it on your computer

Save index.html and open it. The page is one file with no libraries.

## The maths

slots = items / stack size, rounded up
shulker boxes = slots / 27, rounded up
double chests = slots / 54, rounded up

## About

Made by GetMCraft. The site has a [full list of Minecraft guides for building, mining and playing with friends](https://getmcraft.com/guides/). MIT license. Not affiliated with Mojang or Microsoft.
