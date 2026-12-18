---
title: Getting Started
weight: 1
---

# Part 1 - {{< param "title" >}}

## Hello, space!

Every Pygame Zero game starts by saying **how big the window is**.

- Press the **New** button in Mu to open a new file and enter the following lines:

```python
WIDTH = 800
HEIGHT = 600
TITLE = "Asteroids"


def draw():
    screen.fill("black")
    screen.draw.text("ASTEROIDS", center=(WIDTH / 2, 100), fontsize=80, color="white")

    # A spaceship drawn by joining dots with lines
    screen.draw.line((400, 285), (410, 312), "white")
    screen.draw.line((410, 312), (400, 307), "white")
    screen.draw.line((400, 307), (390, 312), "white")
    screen.draw.line((390, 312), (400, 285), "white")
```

- Press **Save** and save the file as `asteroids.py`
- Press **Play** to see what this code does.

<img src="/python-asteroids/part-1/hello.webp" alt="A black window with a little white spaceship" style="width:400px;"/>

You should see a black window with a little white spaceship in the middle.

**What's going on?**

- `draw` is a special function. Pygame Zero runs it about 60 times every second to paint the screen, like the pages of a flip-book.
- The screen is a grid of dots, called **pixels**. `(0, 0)` is the **top-left** corner. The first number (**x**) goes **across**, and the second number (**y**) goes **down**. So `(400, 300)` is the middle of our 800 by 600 window.
- `screen.draw.line` draws a straight line from one dot to another. Four lines make our spaceship.
- The original Asteroids arcade machine drew everything like this, with straight lines joining dots. That's called **vector graphics**.

Press the **Stop** button to end your program. You have to do this even if you closed the game window.

*Can you change the ship's `"white"` to `"yellow"`? Can you move the ship by changing the numbers?*
