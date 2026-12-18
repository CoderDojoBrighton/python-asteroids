---
title: Flying Saucers
weight: 4
---

# Part 3 - {{< param "title" >}}

The arcade game had two enemy flying saucers. A **big saucer** appears from Level 2, and is worth 200 points. From Level 4 there's also a **small saucer**, which is faster and worth 1000 points. On this page we'll make them fly around, and on the next page they'll fight back!

- Add the saucer shapes under the `FLAME_SHAPE` line:

```python
SAUCER_SHAPE = [(-20, 0), (-9, -7), (9, -7), (20, 0), (9, 7), (-9, 7)]
DOME_SHAPE = [(-9, -7), (-5, -13), (5, -13), (9, -7)]
```

- Add these lines under `respawn_timer = 0` at the top of your file:

```python
saucer = None
saucer_timer = 0
```

- Add the saucer blueprint above `def hit_rock(rock):`

```python
class Saucer:
    def __init__(self, small):
        self.small = small
        if small:
            self.scale = 0.6
            speed = 3
        else:
            self.scale = 1
            speed = 2
        self.radius = 20 * self.scale
        self.y = random.randint(60, HEIGHT - 60)
        if random.random() < 0.5:
            self.x = -20
            self.dx = speed
        else:
            self.x = WIDTH + 20
            self.dx = -speed
        self.dy = 0
        self.turn_timer = 60
        self.gone = False

    def update(self):
        self.x += self.dx
        self.y += self.dy
        if self.y < 0:
            self.y += HEIGHT
        if self.y > HEIGHT:
            self.y -= HEIGHT
        if self.x < -30 or self.x > WIDTH + 30:
            self.gone = True
        self.turn_timer -= 1
        if self.turn_timer == 0:
            self.dy = random.choice([-1.5, 0, 1.5])
            self.turn_timer = 60

    def draw(self):
        body = turn_points(SAUCER_SHAPE, self.x, self.y, 0, self.scale)
        dome = turn_points(DOME_SHAPE, self.x, self.y, 0, self.scale)
        draw_outline(body, "white")
        draw_outline(dome, "white")
        screen.draw.line(body[0], body[3], "white")
```

- Add this function above `def check_collisions():`

```python
def destroy_saucer():
    global score, saucer
    if saucer.small:
        score += 1000
    else:
        score += 200
    explode(saucer.x, saucer.y, "white", 30)
    saucer = None
```

- Replace the whole `check_collisions()` function with this bigger one:

```python
def check_collisions():
    # Our bullets hitting rocks
    for bullet in bullets[:]:
        for rock in rocks[:]:
            if distance(bullet, rock) < rock.radius:
                hit_rock(rock)
                bullets.remove(bullet)
                break
    # Our bullets hitting the saucer
    if saucer:
        for bullet in bullets[:]:
            if distance(bullet, saucer) < saucer.radius:
                bullets.remove(bullet)
                destroy_saucer()
                break
    # Things hitting our ship
    if ship.alive and ship.safe == 0:
        for rock in rocks[:]:
            if distance(ship, rock) < rock.radius + ship.radius:
                hit_rock(rock)
                ship_hit()
                break
    if ship.alive and ship.safe == 0 and saucer:
        if distance(ship, saucer) < ship.radius + saucer.radius:
            destroy_saucer()
            ship_hit()
```

- Change the start of `next_level()` so it looks like this. Keep the rest of `next_level()` the same:

```python
def next_level():
    global level, saucer, saucer_timer, message, message_timer
    level += 1
    rocks.clear()
    saucer = None
    saucer_timer = random.randint(400, 700)
```

- In `update()`, change the `global` line to:

```python
    global state, ship, message_timer, respawn_timer, saucer, saucer_timer, high_score
```

- Still in `update()`, find the line `state = "gameover"` and add this line under it, so the saucer goes away when the game ends:

```python
                saucer = None
```

- Still in `update()`, add these lines just **before** `check_collisions()`:

```python
    if level >= 2 and saucer is None:
        saucer_timer -= 1
        if saucer_timer <= 0:
            small = level >= 4 and random.random() < 0.5 + level * 0.05
            saucer = Saucer(small)
            saucer_timer = random.randint(400, 700)
    if saucer:
        saucer.update()
        if saucer.gone:
            saucer = None
```

- In `draw()`, add these lines after the bullet loop:

```python
    if saucer:
        saucer.draw()
```

- Press **Play** and get to Level 2. Wait for the saucer, and shoot it!

<img src="/python-asteroids/part-3/saucer.webp" alt="A flying saucer" style="width:400px;"/>

**What's going on?**

- `saucer = None` means "no saucer right now". `None` is Python's way of saying "nothing". `if saucer:` is only true when there **is** a saucer.
- Every 7 to 12 seconds (400 to 700 frames), a saucer flies in from the left or the right.
- Every second, it might change direction up or down. `random.choice` picks one of the three options, which makes it zig-zag.
- From Level 4, more and more of the saucers are the small, fast ones. At Level 4 it's 7 out of 10, and by Level 10 it's every one.

*Can you make the saucer zig-zag more often? Hint: change both `self.turn_timer = 60` lines. Can you make the big saucer bigger? Hint: look at `self.scale`.*
