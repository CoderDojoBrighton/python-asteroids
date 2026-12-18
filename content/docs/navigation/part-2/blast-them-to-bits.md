---
title: Blast Them to Bits
weight: 4
---

# Part 2 - {{< param "title" >}}

Let's make the bullets smash the rocks. Big rocks split into medium rocks, and medium rocks split into small ones. We'll add a score, and explosions too.

- Add the points for each rock size, and a score, under the `ROCK_RADIUS` line:

```python
ROCK_POINTS = {3: 20, 2: 50, 1: 100}

score = 0
```

- Add a list for the bits of the explosions, under `rocks = []`:

```python
particles = []
```

- Add this function above `class Ship:`. It measures how far apart two things are:

```python
def distance(a, b):
    return math.hypot(a.x - b.x, a.y - b.y)
```

- Add explosions, rock-splitting and collision checking above `def fire():`

```python
class Particle:
    def __init__(self, x, y, colour):
        self.x = x
        self.y = y
        direction = math.radians(random.randint(0, 359))
        speed = random.uniform(0.5, 4)
        self.dx = math.sin(direction) * speed
        self.dy = -math.cos(direction) * speed
        self.life = random.randint(20, 45)
        self.colour = colour

    def update(self):
        self.x += self.dx
        self.y += self.dy
        self.dx *= 0.96
        self.dy *= 0.96
        self.life -= 1

    def draw(self):
        screen.draw.filled_circle((self.x, self.y), 1, self.colour)


def explode(x, y, colour, amount):
    for i in range(amount):
        particles.append(Particle(x, y, colour))


def hit_rock(rock):
    global score
    rocks.remove(rock)
    score += ROCK_POINTS[rock.size]
    explode(rock.x, rock.y, "white", rock.size * 8)
    if rock.size > 1:
        speed = math.hypot(rock.dx, rock.dy) * 1.3
        for i in range(2):
            rocks.append(Rock(rock.x, rock.y, rock.size - 1, speed))


def check_collisions():
    for bullet in bullets[:]:
        for rock in rocks[:]:
            if distance(bullet, rock) < rock.radius:
                hit_rock(rock)
                bullets.remove(bullet)
                break
```

- At the end of `update()`, add these lines:

```python
    for p in particles[:]:
        p.update()
        if p.life <= 0:
            particles.remove(p)
    check_collisions()
```

- In `draw()`, draw the particles before the bullets, and draw the score after the ship. Your `draw()` function should now look like this:

```python
def draw():
    screen.fill("black")
    for rock in rocks:
        rock.draw()
    for p in particles:
        p.draw()
    for bullet in bullets:
        bullet.draw()
    ship.draw()
    screen.draw.text(str(score), topleft=(20, 10), fontsize=40, color="white")
```

- Press **Play**, and blast those rocks!

<img src="/python-asteroids/part-2/blast.webp" alt="A rock exploding into dots" style="width:400px;"/>

**What's going on?**

- To see if a bullet hits a rock, we pretend the rock is a circle. If the bullet is closer to the middle than the rock's radius, it's a hit! Real games use this trick all the time because it's fast.
- When a big rock is hit, it splits into **two medium** rocks, which move faster. Medium ones split into **two small** ones. Small ones just disappear. That's exactly how the 1979 game worked, and it's why the screen gets **busier** before it gets emptier.
- Small rocks are worth the most points because they're hardest to hit.
- `global score` tells Python we want to change the `score` at the top of the program, rather than making a new one inside the function.
- An explosion is just lots of tiny dots flying outwards and slowing down. Bigger rocks make bigger explosions: `rock.size * 8` dots.

*Can you change `range(2)` to `range(3)` in `hit_rock`? What happens? Is that harder or easier? Put it back afterwards.*

# Challenges

Well done! You made it to the end of part two.

If you still have time today, then have a go at these extra challenges:

- *Make the bullets fly faster or further. Hint: look at the `9` in `fire` and the `50` in `Bullet`*

- *Give each size of rock its own colour*

- *Make the explosions bigger by changing the number of particles*

- *Start the game with more rocks*

# Ready for Part 3?

[Go to Part 3?](../../part-3/starting-point/)
