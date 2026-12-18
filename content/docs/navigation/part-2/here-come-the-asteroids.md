---
title: Here Come the Asteroids
weight: 3
---

# Part 2 - {{< param "title" >}}

Time for some rocks! Every rock will have its own lumpy shape, direction, speed and spin.

- Add the rock sizes under the `FLAME_SHAPE` line:

```python
ROCK_RADIUS = {3: 40, 2: 22, 1: 12}
```

- Add a list for the rocks under `bullets = []`:

```python
rocks = []
```

- Add the rock blueprint above `def fire():`

```python
class Rock:
    def __init__(self, x, y, size, speed):
        self.x = x
        self.y = y
        self.size = size
        self.radius = ROCK_RADIUS[size]
        direction = math.radians(random.randint(0, 359))
        speed = speed * random.uniform(0.6, 1.4)
        self.dx = math.sin(direction) * speed
        self.dy = -math.cos(direction) * speed
        self.angle = 0
        self.spin = random.uniform(-1.5, 1.5)
        self.shape = []
        for i in range(10):
            a = math.radians(i * 36)
            r = self.radius * random.uniform(0.75, 1.15)
            self.shape.append((math.sin(a) * r, -math.cos(a) * r))

    def update(self):
        self.x += self.dx
        self.y += self.dy
        self.angle += self.spin
        wrap(self)

    def draw(self):
        points = turn_points(self.shape, self.x, self.y, self.angle)
        draw_outline(points, "white")
```

- Make five big rocks. Add these lines under `ship = Ship()`:

```python
for i in range(5):
    rocks.append(Rock(0, random.randint(0, HEIGHT), 3, 1.2))
```

- Make them move. In `update()`, add these lines at the end, after the bullet loop:

```python
    for rock in rocks:
        rock.update()
```

- Make them appear. In `draw()`, add these lines just after `screen.fill("black")`:

```python
    for rock in rocks:
        rock.draw()
```

- Press **Play**. Here they come!

<img src="/python-asteroids/part-2/rocks.webp" alt="Big lumpy rocks floating around the ship" style="width:400px;"/>

The rocks go straight through you for now. We'll fix that in Part 3.

**What's going on?**

- `ROCK_RADIUS` is a **dictionary**. Like a real dictionary, you look up a word (size `3`) and get its meaning (radius `40`). Size 3 is big, 2 is medium and 1 is small.
- Each rock gets its own lumpy shape. We go round in a circle putting 10 dots 36 degrees apart (10 × 36 = 360, a whole circle), but each dot is a **random** distance from the middle. So no two rocks look the same!
- Each rock also gets a random direction, speed and spin.
- The rocks all start at the left edge (`x` is 0), so they don't appear on top of you.

*Can you change `range(10)` to `range(5)`? Pointy rocks! Can you change the `0.75` to `0.3` for really jagged ones? Put them back afterwards.*
