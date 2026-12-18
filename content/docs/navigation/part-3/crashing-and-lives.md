---
title: Crashing and Lives
weight: 2
---

# Part 3 - {{< param "title" >}}

Right now the rocks go straight through you. Let's fix that! We'll give you 3 lives, and add a title screen and a game over screen.

- Replace the line `score = 0` with these lines:

```python
state = "title"
score = 0
high_score = 0
lives = 3
respawn_timer = 0
```

- In the `Ship` class's `__init__` function, replace the line `self.thrusting = False` with these four lines:

```python
        self.radius = 12
        self.thrusting = False
        self.alive = True
        self.safe = 180
```

- At the end of the ship's `update` function, after `wrap(self)`, add these lines:

```python
        if self.safe > 0:
            self.safe -= 1
```

- At the very start of the ship's `draw` function, just under `def draw(self):`, add these lines:

```python
        if self.safe > 0 and self.safe % 10 < 5:
            return
```

- At the end of the `check_collisions()` function, add the ship crashing into rocks. Indent the first line the same as the `for` loop above it:

```python
    if ship.alive and ship.safe == 0:
        for rock in rocks[:]:
            if distance(ship, rock) < rock.radius + ship.radius:
                hit_rock(rock)
                ship_hit()
                break
```

- Underneath `check_collisions()`, add these two new functions, with no indent. `check_collisions` uses `ship_hit` before it's written. That's fine, because Python only looks for it when the code runs:

```python
def ship_hit():
    global lives, respawn_timer
    explode(ship.x, ship.y, "white", 40)
    ship.alive = False
    lives -= 1
    respawn_timer = 120


def start_game():
    global state, score, lives, ship
    state = "playing"
    score = 0
    lives = 3
    ship = Ship()
    bullets.clear()
    particles.clear()
    rocks.clear()
    for i in range(5):
        rocks.append(Rock(0, random.randint(0, HEIGHT), 3, 1.2))
```

- Now keep the line `ship = Ship()`, but replace **everything after it, to the end of the file,** with this:

```python
# Some rocks to float around behind the title screen
for i in range(6):
    rocks.append(Rock(random.randint(0, WIDTH), random.randint(0, HEIGHT), 3, 1))


def update():
    global state, ship, respawn_timer, high_score

    for p in particles[:]:
        p.update()
        if p.life <= 0:
            particles.remove(p)

    for rock in rocks:
        rock.update()

    if state != "playing":
        return

    if ship.alive:
        ship.update()
    else:
        respawn_timer -= 1
        if respawn_timer == 0:
            if lives > 0:
                ship = Ship()
            else:
                state = "gameover"
                if score > high_score:
                    high_score = score

    for bullet in bullets[:]:
        bullet.update()
        if bullet.life <= 0:
            bullets.remove(bullet)

    check_collisions()


def draw():
    screen.fill("black")
    for rock in rocks:
        rock.draw()
    for p in particles:
        p.draw()
    for bullet in bullets:
        bullet.draw()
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
    for i in range(lives):
        icon = turn_points(SHIP_SHAPE, 30 + i * 25, 65, 0, 0.8)
        draw_outline(icon, "white")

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

- Press **Play**, then press **Enter** to start. Try crashing into a rock!

<img src="/python-asteroids/part-3/title.webp" alt="The title screen" style="width:400px;"/> <img src="/python-asteroids/part-3/game-over.webp" alt="The game over screen" style="width:400px;"/>

**What's going on?**

- `state` remembers which **screen** we're on: `"title"`, `"playing"` or `"gameover"`. Lots of the code checks it to decide what to do.
- The rocks keep floating on the title and game over screens, because they move **before** the `return` in `update()`.
- When you crash, the ship disappears and `respawn_timer` counts down 120 frames (2 seconds). Then a new ship appears, or it's game over if you're out of lives.
- A new ship is `safe` for 180 frames (3 seconds), so you don't get squashed straight away. `self.safe % 10 < 5` makes it blink while it's safe. `%` gives the remainder after dividing, so it counts 0, 1, 2 ... 9, then 0, 1, 2 ... 9 again, and the ship hides for half of each count.
- Your lives are shown as little ships in the corner, drawn with the same shape at 80% size, just like the arcade machine.
- `keys.RETURN` is the **Enter** key.

*Can you give yourself 10 lives (in both places)? Can you make the title say your name?*
