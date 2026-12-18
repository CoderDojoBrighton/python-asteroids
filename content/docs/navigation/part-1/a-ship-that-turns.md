---
title: A Ship That Turns
weight: 2
---

# Part 1 - {{< param "title" >}}

Drawing each line by hand is slow, and it won't let us spin the ship. Instead we'll store the ship's shape as a **list of dots**, measured from the ship's centre, and let the computer join them up.

- Delete everything in your file and replace it with this:

```python
import math

WIDTH = 800
HEIGHT = 600
TITLE = "Asteroids"

SHIP_SHAPE = [(0, -15), (10, 12), (0, 7), (-10, 12)]


def turn_points(shape, x, y, angle, scale=1):
    rad = math.radians(angle)
    c = math.cos(rad)
    s = math.sin(rad)
    points = []
    for px, py in shape:
        px = px * scale
        py = py * scale
        points.append((x + px * c - py * s, y + px * s + py * c))
    return points


def draw_outline(points, colour):
    for i in range(len(points)):
        screen.draw.line(points[i - 1], points[i], colour)


class Ship:
    def __init__(self):
        self.x = WIDTH / 2
        self.y = HEIGHT / 2
        self.angle = 0

    def update(self):
        if keyboard.left:
            self.angle -= 5
        if keyboard.right:
            self.angle += 5

    def draw(self):
        body = turn_points(SHIP_SHAPE, self.x, self.y, self.angle)
        draw_outline(body, "white")


ship = Ship()


def update():
    ship.update()


def draw():
    screen.fill("black")
    ship.draw()
```

- Press **Play** and use the **left** and **right** arrow keys to spin.

<img src="/python-asteroids/part-1/turn.webp" alt="The ship turned to the right" style="width:400px;"/>

**What's going on?**

- `SHIP_SHAPE` is the same four dots as before, but measured from the centre of the ship. `(0, -15)` is the nose: 15 pixels **up** from the middle.
- `turn_points` spins the dots around by `angle` degrees, and moves them to where the ship is. Angle 0 points up, 90 points right, and 180 points down. You don't need to understand the maths inside it. Think of it as "the spinning machine".
- `draw_outline` joins the dots. Here's a neat trick: when `i` is 0, `points[i - 1]` is `points[-1]`, which in Python means "the **last** one". So the shape closes itself up.
- A **class** is a blueprint. `Ship` says what every ship knows (`x`, `y` and `angle`) and what it can do (`update` and `draw`). `self` means "this ship". `ship = Ship()` builds a ship from the blueprint.
- Pygame Zero calls `update()` about 60 times a second too, just before `draw()`.
- `self.angle -= 5` is a short way of writing `self.angle = self.angle - 5`.

*Can you change both the `5`s to `10`? The ship spins faster. Put them back afterwards.*

*Can you change `SHIP_SHAPE` to make your own design? Keep the nose at the top.*
