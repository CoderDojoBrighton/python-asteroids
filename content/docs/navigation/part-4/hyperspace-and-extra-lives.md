---
title: Hyperspace and Extra Lives
weight: 4
---

# Part 4 - {{< param "title" >}}

Two last things from the arcade game: an **extra life every 10,000 points**, and **hyperspace**, the panic button that teleports you somewhere random.

- Add this line under `lives = 3` at the top of your file:

```python
next_life = 10000
```

- Replace the start of `hit_rock`, from `def hit_rock(rock):` down to the `score +=` line, with this. It adds a new `add_score` function above `hit_rock`, and the old `global score` line in `hit_rock` goes away:

```python
def add_score(points):
    global score, lives, next_life
    score += points
    if score >= next_life:
        lives += 1
        next_life += 10000
        beep("C6", 0.3)


def hit_rock(rock):
    rocks.remove(rock)
    add_score(ROCK_POINTS[rock.size])
```

- Change the top of `destroy_saucer` so it uses `add_score` too, until it looks like this. Keep the `explode` line and everything below it:

```python
def destroy_saucer():
    global saucer
    if saucer.small:
        add_score(1000)
    else:
        add_score(200)
```

- In `start_game`, add `next_life` to the end of the `global` line:

```python
    global state, score, lives, level, ship, next_life
```

- Still in `start_game`, add this line under `level = 0`:

```python
    next_life = 10000
```

- Add the `hyperspace` function under the `fire` function, above `heartbeat`:

```python
def hyperspace():
    ship.x = random.randint(50, WIDTH - 50)
    ship.y = random.randint(50, HEIGHT - 50)
    ship.dx = 0
    ship.dy = 0
```

- At the end of `on_key_down`, under `fire()`, add:

```python
        if key == keys.H:
            hyperspace()
```

- In `draw_hud()`, add `   H hyperspace` to the end of the controls text on the title screen, so the line looks like this:

```python
        screen.draw.text("LEFT/RIGHT turn   UP thrust   SPACE fire   H hyperspace",
```

- Press **Play**. When you're in trouble, press **H**!

<img src="/python-asteroids/part-4/finished.webp" alt="The finished game" style="width:400px;"/>

**What's going on?**

- All the points now go through `add_score`, so there's just one place that checks for an extra life.
- `next_life` remembers the score for the next extra life. Each time you get one, it goes up by another 10,000.
- Hyperspace teleports you somewhere random, and stops you moving. It might save you... or drop you right in front of a rock!

🎉 **You've built Asteroids!**
