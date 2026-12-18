---
title: Starting Point
weight: 1
---

# Part 2 - {{< param "title" >}}

At this point your code should look like this:

```python
import math
import random

WIDTH = 800
HEIGHT = 600
TITLE = "Asteroids"

SHIP_SHAPE = [(0, -15), (10, 12), (0, 7), (-10, 12)]
FLAME_SHAPE = [(-5, 10), (0, 22), (5, 10)]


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


def wrap(thing):
    if thing.x < 0:
        thing.x += WIDTH
    if thing.x > WIDTH:
        thing.x -= WIDTH
    if thing.y < 0:
        thing.y += HEIGHT
    if thing.y > HEIGHT:
        thing.y -= HEIGHT


class Ship:
    def __init__(self):
        self.x = WIDTH / 2
        self.y = HEIGHT / 2
        self.dx = 0
        self.dy = 0
        self.angle = 0
        self.thrusting = False

    def update(self):
        if keyboard.left:
            self.angle -= 5
        if keyboard.right:
            self.angle += 5
        self.thrusting = keyboard.up
        if self.thrusting:
            rad = math.radians(self.angle)
            self.dx += math.sin(rad) * 0.15
            self.dy -= math.cos(rad) * 0.15
        self.dx *= 0.99
        self.dy *= 0.99
        speed = math.hypot(self.dx, self.dy)
        if speed > 8:
            self.dx = self.dx / speed * 8
            self.dy = self.dy / speed * 8
        self.x += self.dx
        self.y += self.dy
        wrap(self)

    def draw(self):
        body = turn_points(SHIP_SHAPE, self.x, self.y, self.angle)
        flame = turn_points(FLAME_SHAPE, self.x, self.y, self.angle, random.uniform(0.7, 1.2))
        draw_outline(body, "white")
        if self.thrusting and random.random() < 0.7:
            draw_outline(flame, "white")


ship = Ship()


def update():
    ship.update()


def draw():
    screen.fill("black")
    ship.draw()
```
