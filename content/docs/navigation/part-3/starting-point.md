---
title: Starting Point
weight: 1
---

# Part 3 - {{< param "title" >}}

At this point your code should look like this:

```python
import math
import random

WIDTH = 800
HEIGHT = 600
TITLE = "Asteroids"

SHIP_SHAPE = [(0, -15), (10, 12), (0, 7), (-10, 12)]
FLAME_SHAPE = [(-5, 10), (0, 22), (5, 10)]
ROCK_RADIUS = {3: 40, 2: 22, 1: 12}
ROCK_POINTS = {3: 20, 2: 50, 1: 100}

score = 0

bullets = []
rocks = []
particles = []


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


def distance(a, b):
    return math.hypot(a.x - b.x, a.y - b.y)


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


class Bullet:
    def __init__(self, x, y, angle, speed):
        rad = math.radians(angle)
        self.x = x
        self.y = y
        self.dx = math.sin(rad) * speed
        self.dy = -math.cos(rad) * speed
        self.life = 50

    def update(self):
        self.x += self.dx
        self.y += self.dy
        wrap(self)
        self.life -= 1

    def draw(self):
        screen.draw.filled_circle((self.x, self.y), 2, "white")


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


def fire():
    if len(bullets) < 4:
        rad = math.radians(ship.angle)
        x = ship.x + math.sin(rad) * 15
        y = ship.y - math.cos(rad) * 15
        bullets.append(Bullet(x, y, ship.angle, 9))


ship = Ship()
for i in range(5):
    rocks.append(Rock(0, random.randint(0, HEIGHT), 3, 1.2))


def update():
    ship.update()
    for bullet in bullets[:]:
        bullet.update()
        if bullet.life <= 0:
            bullets.remove(bullet)
    for rock in rocks:
        rock.update()
    for p in particles[:]:
        p.update()
        if p.life <= 0:
            particles.remove(p)
    check_collisions()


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


def on_key_down(key):
    if key == keys.SPACE:
        fire()
```
