---
title: Starting Point
weight: 1
---

# Part 4 - {{< param "title" >}}

At this point your code should look like this:

```python
import math
import random

WIDTH = 800
HEIGHT = 600
TITLE = "Asteroids"

SHIP_SHAPE = [(0, -15), (10, 12), (0, 7), (-10, 12)]
FLAME_SHAPE = [(-5, 10), (0, 22), (5, 10)]
SAUCER_SHAPE = [(-20, 0), (-9, -7), (9, -7), (20, 0), (9, 7), (-9, 7)]
DOME_SHAPE = [(-9, -7), (-5, -13), (5, -13), (9, -7)]
ROCK_RADIUS = {3: 40, 2: 22, 1: 12}
ROCK_POINTS = {3: 20, 2: 50, 1: 100}

state = "title"
score = 0
high_score = 0
lives = 3
level = 0
message = ""
message_timer = 0
respawn_timer = 0
saucer = None
saucer_timer = 0

bullets = []
enemy_bullets = []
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
        self.radius = 12
        self.thrusting = False
        self.alive = True
        self.safe = 180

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
        if self.safe > 0:
            self.safe -= 1

    def draw(self):
        if self.safe > 0 and self.safe % 10 < 5:
            return
        body = turn_points(SHIP_SHAPE, self.x, self.y, self.angle)
        flame = turn_points(FLAME_SHAPE, self.x, self.y, self.angle, random.uniform(0.7, 1.2))
        draw_outline(body, "white")
        if self.thrusting and random.random() < 0.7:
            draw_outline(flame, "white")


class Bullet:
    def __init__(self, x, y, angle, speed, colour):
        rad = math.radians(angle)
        self.x = x
        self.y = y
        self.dx = math.sin(rad) * speed
        self.dy = -math.cos(rad) * speed
        self.life = 50
        self.colour = colour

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
        self.shoot_timer = 60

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
        self.shoot_timer -= 1
        if self.shoot_timer == 0:
            self.shoot()
            self.shoot_timer = 60

    def shoot(self):
        if self.small and ship.alive:
            aim = math.degrees(math.atan2(ship.x - self.x, self.y - ship.y))
            wobble = max(3, 25 - level * 2)
            aim += random.randint(-wobble, wobble)
        else:
            aim = random.randint(0, 359)
        enemy_bullets.append(Bullet(self.x, self.y, aim, 5, "red"))

    def draw(self):
        body = turn_points(SAUCER_SHAPE, self.x, self.y, 0, self.scale)
        dome = turn_points(DOME_SHAPE, self.x, self.y, 0, self.scale)
        draw_outline(body, "white")
        draw_outline(dome, "white")
        screen.draw.line(body[0], body[3], "white")


def hit_rock(rock):
    global score
    rocks.remove(rock)
    score += ROCK_POINTS[rock.size]
    explode(rock.x, rock.y, "white", rock.size * 8)
    if rock.size > 1:
        speed = math.hypot(rock.dx, rock.dy) * 1.3
        for i in range(2):
            rocks.append(Rock(rock.x, rock.y, rock.size - 1, speed))


def destroy_saucer():
    global score, saucer
    if saucer.small:
        score += 1000
    else:
        score += 200
    explode(saucer.x, saucer.y, "white", 30)
    saucer = None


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
    if ship.alive and ship.safe == 0:
        for bullet in enemy_bullets[:]:
            if distance(ship, bullet) < ship.radius:
                enemy_bullets.remove(bullet)
                ship_hit()
                break
    if ship.alive and ship.safe == 0 and saucer:
        if distance(ship, saucer) < ship.radius + saucer.radius:
            destroy_saucer()
            ship_hit()


def ship_hit():
    global lives, respawn_timer
    explode(ship.x, ship.y, "white", 40)
    ship.alive = False
    lives -= 1
    respawn_timer = 120


def start_game():
    global state, score, lives, level, ship
    state = "playing"
    score = 0
    lives = 3
    level = 0
    ship = Ship()
    bullets.clear()
    particles.clear()
    enemy_bullets.clear()
    next_level()


def next_level():
    global level, saucer, saucer_timer, message, message_timer
    level += 1
    rocks.clear()
    enemy_bullets.clear()
    saucer = None
    saucer_timer = random.randint(400, 700)
    message = "LEVEL " + str(level)
    message_timer = 120
    ship.safe = 120
    count = min(3 + level, 11)
    speed = 1 + level * 0.2
    for i in range(count):
        if random.random() < 0.5:
            x = random.randint(0, WIDTH)
            y = 0
        else:
            x = 0
            y = random.randint(0, HEIGHT)
        rocks.append(Rock(x, y, 3, speed))


def fire():
    if len(bullets) < 4:
        rad = math.radians(ship.angle)
        x = ship.x + math.sin(rad) * 15
        y = ship.y - math.cos(rad) * 15
        bullets.append(Bullet(x, y, ship.angle, 9, "cyan"))


ship = Ship()

# Some rocks to float around behind the title screen
for i in range(6):
    rocks.append(Rock(random.randint(0, WIDTH), random.randint(0, HEIGHT), 3, 1))


def update():
    global state, ship, message_timer, respawn_timer, saucer, saucer_timer, high_score

    for p in particles[:]:
        p.update()
        if p.life <= 0:
            particles.remove(p)

    for rock in rocks:
        rock.update()

    if state != "playing":
        return

    if message_timer > 0:
        message_timer -= 1

    if ship.alive:
        ship.update()
    else:
        respawn_timer -= 1
        if respawn_timer == 0:
            if lives > 0:
                ship = Ship()
            else:
                state = "gameover"
                saucer = None
                enemy_bullets.clear()
                if score > high_score:
                    high_score = score

    for bullet in bullets[:]:
        bullet.update()
        if bullet.life <= 0:
            bullets.remove(bullet)

    for bullet in enemy_bullets[:]:
        bullet.update()
        if bullet.life <= 0:
            enemy_bullets.remove(bullet)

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

    check_collisions()

    if len(rocks) == 0:
        next_level()


def draw():
    screen.fill("black")
    for rock in rocks:
        rock.draw()
    for p in particles:
        p.draw()
    for bullet in bullets:
        bullet.draw()
    for bullet in enemy_bullets:
        bullet.draw()
    if saucer:
        saucer.draw()
    if state == "playing" and ship.alive:
        ship.draw()
    draw_hud()


def draw_hud():
    if state == "title":
        screen.draw.text("ASTEROIDS", center=(WIDTH / 2, 200), fontsize=100, color="white")
        screen.draw.text("Press ENTER to start", center=(WIDTH / 2, 320), fontsize=40, color="white")
        screen.draw.text("LEFT/RIGHT turn   UP thrust   SPACE fire",
                         center=(WIDTH / 2, 400), fontsize=26, color="grey")
        return

    screen.draw.text(str(score), topleft=(20, 10), fontsize=40, color="white")
    screen.draw.text("HI " + str(high_score), midtop=(WIDTH / 2, 10), fontsize=30, color="white")
    screen.draw.text("LEVEL " + str(level), topright=(WIDTH - 20, 10), fontsize=30, color="white")
    for i in range(lives):
        icon = turn_points(SHIP_SHAPE, 30 + i * 25, 65, 0, 0.8)
        draw_outline(icon, "white")

    if message_timer > 0:
        screen.draw.text(message, center=(WIDTH / 2, HEIGHT / 2 - 80), fontsize=60, color="white")

    if state == "gameover":
        screen.draw.text("GAME OVER", center=(WIDTH / 2, 250), fontsize=90, color="white")
        screen.draw.text("Press ENTER to play again", center=(WIDTH / 2, 340), fontsize=40, color="white")


def on_key_down(key):
    if state != "playing":
        if key == keys.RETURN:
            start_game()
        return
    if ship.alive:
        if key == keys.SPACE:
            fire()
```
