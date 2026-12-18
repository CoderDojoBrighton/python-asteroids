---
title: Flying Through Space
weight: 3
---

# Part 1 - {{< param "title" >}}

In space there's no air to slow you down, so once you start moving, you **keep** moving. That's what makes Asteroids tricky!

- Add this line under `import math`:

```python
import random
```

- Add a shape for the rocket flame, under the `SHIP_SHAPE` line:

```python
FLAME_SHAPE = [(-5, 10), (0, 22), (5, 10)]
```

- Add this function above `class Ship:`. It makes things that fly off one edge of the screen come back on the other side:

```python
def wrap(thing):
    if thing.x < 0:
        thing.x += WIDTH
    if thing.x > WIDTH:
        thing.x -= WIDTH
    if thing.y < 0:
        thing.y += HEIGHT
    if thing.y > HEIGHT:
        thing.y -= HEIGHT
```

- Replace the whole `Ship` class with this bigger version:

```python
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
```

- Press **Play**. Hold **up** to fire your rocket, and fly off the edge of the screen!

<img src="/python-asteroids/part-1/flying.webp" alt="The ship flying with its rocket flame" style="width:400px;"/>

**What's going on?**

- `dx` and `dy` are how far the ship moves across and down **each frame**. That's its speed.
- When you thrust, `sin` and `cos` work out how much of the push goes across and how much goes down, depending on which way you're pointing.
- `* 0.99` takes away a tiny bit of speed each frame, so you slowly drift to a stop. Real space has no friction, but the arcade game cheated a bit too, to make it playable.
- `speed > 8` is a speed limit, so you can't go crazy fast. `math.hypot` works out the ship's total speed from `dx` and `dy`.
- The flame is drawn at a random size, and only 70% of the time, so it flickers.

*Can you change both the `0.15`s to `0.5`? Super rocket! Can you change both the `0.99`s to `1`? Now you never slow down. Which is more fun? Put them back afterwards.*

# Challenges

Well done! You made it to the end of part one.

If you still have time today, then have a go at these extra challenges:

- *Change the colour of your ship. Can you make the flame a different colour from the ship?*

- *Make the flame longer by changing `FLAME_SHAPE`*

- *Add a "brake": when you press the **down** arrow key, multiply `dx` and `dy` by `0.9` to slow down quickly. Hint: `keyboard.down`*

- *Make the ship start in a corner instead of the middle of the screen*

# Ready for Part 2?

[Go to Part 2?](../../part-2/starting-point/)
