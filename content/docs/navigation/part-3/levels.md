---
title: Levels
weight: 3
---

# Part 3 - {{< param "title" >}}

When you clear all the rocks, a new wave should arrive, with more rocks, moving faster.

- At the top of your file, replace the lines `lives = 3` and `respawn_timer = 0` with:

```python
lives = 3
level = 0
message = ""
message_timer = 0
respawn_timer = 0
```

- Replace the whole `start_game()` function with these two functions:

```python
def start_game():
    global state, score, lives, level, ship
    state = "playing"
    score = 0
    lives = 3
    level = 0
    ship = Ship()
    bullets.clear()
    particles.clear()
    next_level()


def next_level():
    global level, message, message_timer
    level += 1
    rocks.clear()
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
```

- In `update()`, add `message_timer` to the `global` line, so it looks like this:

```python
    global state, ship, message_timer, respawn_timer, high_score
```

- Still in `update()`, just after the `if state != "playing":` and `return` lines, count the message down:

```python
    if message_timer > 0:
        message_timer -= 1
```

- At the very end of `update()`, after `check_collisions()`, start the next level when the rocks are all gone:

```python
    if len(rocks) == 0:
        next_level()
```

- In `draw_hud()`, show the level number. Put this line just before `for i in range(lives):`

```python
    screen.draw.text("LEVEL " + str(level), topright=(WIDTH - 20, 10), fontsize=30, color="white")
```

- Still in `draw_hud()`, after the lives loop, show the big "LEVEL 2" message:

```python
    if message_timer > 0:
        screen.draw.text(message, center=(WIDTH / 2, HEIGHT / 2 - 80), fontsize=60, color="white")
```

- Press **Play** and clear the first level.

<img src="/python-asteroids/part-3/level.webp" alt="Level 2 starting" style="width:400px;"/>

**What's going on?**

- Level 1 has 4 rocks, level 2 has 5, and so on, up to a maximum of 11. `min(3 + level, 11)` means "whichever is smaller".
- Rocks get faster every level: `1 + level * 0.2` makes them a little bit faster each time.
- New rocks always start at the top or left edge of the screen, so they don't appear right on top of you. The ship is also made `safe` for 2 seconds at the start of each level.
- `message_timer` counts down from 120 (2 seconds). While it's above 0, the big level message shows.

*Can you make the game harder by changing `0.2` to `0.5`? Could you add more rocks per level?*
