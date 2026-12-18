---
title: Classic or Modern?
weight: 2
---

# Part 4 - {{< param "title" >}}

Classic mode keeps the 1979 white lines. Let's add a **modern** mode, with a starfield, coloured rocks that change every level, a blue ship with a real flame, glowing bullets, a green saucer and colourful explosions. The **V** key will swap between them, even in the middle of a game.

- Add this line under `import random`:

```python
import pygame
```

- Add the rock colours and the switch under the `ROCK_POINTS` line:

```python
ROCK_COLOURS = [(120, 95, 70), (95, 95, 115), (130, 70, 60), (70, 115, 85), (125, 110, 60)]

classic = True
```

- Make the stars. Add these lines under `particles = []`:

```python
stars = []
for i in range(100):
    stars.append((random.randint(0, WIDTH), random.randint(0, HEIGHT), random.randint(1, 3)))
```

- Add two helper functions above `def wrap(thing):`

```python
def draw_filled(points, colour, edge):
    pygame.draw.polygon(screen.surface, colour, points)
    draw_outline(points, edge)


def lighter(colour):
    r, g, b = colour
    return (min(r + 70, 255), min(g + 70, 255), min(b + 70, 255))
```

Now we'll give everything two looks. Each one uses the same pattern: `if classic:` the old code, `else:` the new look.

- **The ship.** Replace the last three lines of the ship's `draw` function with:

```python
        if classic:
            draw_outline(body, "white")
            if self.thrusting and random.random() < 0.7:
                draw_outline(flame, "white")
        else:
            if self.thrusting:
                draw_filled(flame, "orange", "yellow")
            draw_filled(body, (0, 90, 170), (130, 220, 255))
```

- **Bullets.** Change the bullet's `draw` function so it looks like this:

```python
    def draw(self):
        if classic:
            screen.draw.filled_circle((self.x, self.y), 2, "white")
        else:
            screen.draw.filled_circle((self.x, self.y), 4, self.colour)
            screen.draw.filled_circle((self.x, self.y), 2, "white")
```

- **Rocks.** In the rock's `draw` function, replace the `draw_outline` line with:

```python
        if classic:
            draw_outline(points, "white")
        else:
            colour = ROCK_COLOURS[level % len(ROCK_COLOURS)]
            draw_filled(points, colour, lighter(colour))
```

- **Explosions.** Change the particle's `draw` function so it looks like this:

```python
    def draw(self):
        if classic:
            screen.draw.filled_circle((self.x, self.y), 1, "white")
        else:
            screen.draw.filled_circle((self.x, self.y), self.life // 12 + 1, self.colour)
```

- **Saucers.** Replace the last three lines of the saucer's `draw` function with:

```python
        if classic:
            draw_outline(body, "white")
            draw_outline(dome, "white")
            screen.draw.line(body[0], body[3], "white")
        else:
            draw_filled(dome, (90, 200, 255), "white")
            draw_filled(body, (60, 170, 60), (160, 255, 160))
            if random.random() < 0.5:
                screen.draw.filled_circle((int(self.x), int(self.y)), int(3 * self.scale) + 1, "yellow")
```

- **Colourful explosions.** Change the `explode` line in `hit_rock` to:

```python
    explode(rock.x, rock.y, lighter(ROCK_COLOURS[level % len(ROCK_COLOURS)]), rock.size * 8)
```

Change the `explode` line in `destroy_saucer` to:

```python
    explode(saucer.x, saucer.y, (160, 255, 160), 30)
```

And change the `explode` line in `ship_hit` to:

```python
    explode(ship.x, ship.y, (130, 220, 255), 40)
```

- **The background.** In `draw()`, replace the line `screen.fill("black")` with:

```python
    if classic:
        screen.fill("black")
    else:
        screen.fill((5, 5, 25))
        for x, y, size in stars:
            if random.random() < 0.98:
                screen.draw.filled_circle((x, y), size // 2 + 1, (200, 200, 255))
```

- **Yellow writing in modern mode.** Replace the whole `draw_hud()` function with this one. The new parts are `text_colour` at the top, the extra line on the title screen about the V key, and lots of `color="white"` changed to `color=text_colour`:

```python
def draw_hud():
    if classic:
        text_colour = "white"
    else:
        text_colour = "yellow"

    if state == "title":
        screen.draw.text("ASTEROIDS", center=(WIDTH / 2, 200), fontsize=100, color=text_colour)
        screen.draw.text("Press ENTER to start", center=(WIDTH / 2, 320), fontsize=40, color="white")
        screen.draw.text("LEFT/RIGHT turn   UP thrust   SPACE fire",
                         center=(WIDTH / 2, 400), fontsize=26, color="grey")
        screen.draw.text("Press V to swap classic / modern graphics",
                         center=(WIDTH / 2, 440), fontsize=26, color="grey")
        return

    screen.draw.text(str(score), topleft=(20, 10), fontsize=40, color=text_colour)
    screen.draw.text("HI " + str(high_score), midtop=(WIDTH / 2, 10), fontsize=30, color=text_colour)
    screen.draw.text("LEVEL " + str(level), topright=(WIDTH - 20, 10), fontsize=30, color=text_colour)
    for i in range(lives):
        icon = turn_points(SHIP_SHAPE, 30 + i * 25, 65, 0, 0.8)
        draw_outline(icon, text_colour)

    if message_timer > 0:
        screen.draw.text(message, center=(WIDTH / 2, HEIGHT / 2 - 80), fontsize=60, color=text_colour)

    if state == "gameover":
        screen.draw.text("GAME OVER", center=(WIDTH / 2, 250), fontsize=90, color=text_colour)
        screen.draw.text("Press ENTER to play again", center=(WIDTH / 2, 340), fontsize=40, color="white")
```

- **The switch!** At the start of `on_key_down`, just under `def on_key_down(key):`, add:

```python
    global classic
    if key == keys.V:
        classic = not classic
```

- Press **Play**, and press **V** at any time.

<img src="/python-asteroids/part-4/title-modern.webp" alt="The title screen in modern mode" style="width:400px;"/> <img src="/python-asteroids/part-4/modern.webp" alt="The game in modern mode" style="width:400px;"/>

**What's going on?**

- `classic = not classic` flips `True` to `False` and back again, like a light switch.
- Colours like `(120, 95, 70)` are made of three numbers: how much **red**, **green** and **blue** to mix, from 0 to 255. Mix them like paint made of light: `(255, 0, 0)` is red, `(255, 255, 0)` is yellow and `(255, 255, 255)` is white. Pygame Zero spells it the American way, `color=`, but our own variables can use `colour`.
- `lighter` adds 70 to each of the three numbers, but never goes over 255. We use it for the edges of the rocks, and their explosions.
- `level % len(ROCK_COLOURS)` picks a different rock colour each level, and goes back to the first one after the last.
- The stars twinkle because each one has a 2% chance of **not** being drawn each frame.
- Pygame Zero doesn't have a "filled shape" command, so we borrow one from **Pygame**, the bigger library that Pygame Zero is built on. That's why we needed `import pygame`.

*Can you invent your own rock colours? Can you make the ship red in modern mode? Can you make 300 stars?*
