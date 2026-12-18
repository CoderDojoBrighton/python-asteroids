---
title: Introduction
type: docs
---

# Pygame Zero: Asteroids Tutorial

Pygame Zero is a wrapper around Pygame, a popular Python game engine. The advantage of Pygame Zero is that it presents a very simple and streamlined interface, meaning it takes very little work to make complete games.

The features in Pygame Zero are very similar to those found in Scratch, and are designed for programmers with no experience in text-based coding.

<img src="/python-asteroids/part-4/classic.webp" alt="The finished game with classic graphics" style="width:320px;"/> <img src="/python-asteroids/part-4/modern.webp" alt="The finished game with modern graphics" style="width:320px;"/>

In this tutorial we'll make **Asteroids**, the 1979 arcade classic. You fly a little spaceship that spins and drifts through space. Shoot the rocks and they split into smaller and smaller pieces. Watch out for the flying saucers, because the small ones aim at you! By the end you'll also have sounds, hyperspace, extra lives, and a **V key that swaps between classic white-line graphics and modern colourful graphics**.

The game is split into four parts:

- **Part 1** - draw a spaceship, make it turn, and fly it through space
- **Part 2** - fire bullets, add the asteroids, and blast them to bits
- **Part 3** - lives and game over, levels, and enemy flying saucers
- **Part 4** - modern graphics, sound effects, hyperspace and extra lives

Most steps end with something to try, so you can press **Play** and watch your game grow.

## Getting set up

See https://codewith.mu/en/download for download links and instructions for installing Mu on your platform.

The Mu installer also installs Pygame and Pygame Zero.

If you have any trouble installing Mu, as a fallback you can download PortaMu from that same page. You don't need a pen drive as the website suggests. PortaMu will simply run anywhere without being installed. Just download and unzip it onto your desktop.

It is not a good idea to run the portable and the fully installed version of Mu on the same system, as they can sometimes interfere with each other and break both installations.

## Launching Mu

The first time you start Mu you might be asked which mode you want to work in. For this project you will be using Pygame Zero. If you already have Mu open in a different mode you can switch using the mode button in the top left.

If you use a different editor instead of Mu, put `import pgzrun` at the very top of your program, and `pgzrun.go()` as the very last line.

## Assets

You don't need to download any pictures or sounds for this game. Everything is drawn by our code using lines and dots, just like the original arcade machine, and the sounds are musical notes that Pygame Zero makes for us.

## How Pygame Zero works

Pygame Zero calls two special functions for you, over and over again, about 60 times every second:

- `draw()` paints the screen
- `update()` moves everything a tiny bit

Because this happens so fast, lots of tiny moves look like smooth movement, just like a flip-book.

## How to read the code boxes

Type in everything you see in the code boxes. Python cares about the spaces at the start of each line, so keep the indenting exactly the same. Lines starting with `#` are notes for humans, and the computer ignores them.

When a step says **Change** or **Replace**, edit the code you already have rather than adding a second copy. The **Starting Point** pages are just for checking your code, so you don't need to type them in.

If something goes wrong, look at the bottom of Mu. The last line of the red message usually tells you what's wrong, and which line number to look at.

## Tips for grown-ups

Let the kids do the typing while you read out the code. Typos are part of learning, and finding a missing bracket is real programming! Each step has a short **What's going on?** section for you to explain, and something to try where the kids change numbers to see what happens. Changing numbers is the best way to learn what code does.
