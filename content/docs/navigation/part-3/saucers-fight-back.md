---
title: Saucers Fight Back
weight: 5
---

# Part 3 - {{< param "title" >}}

The saucers are too easy at the moment. Let's make them shoot! The big saucer shoots in random directions, but the small saucer **aims at you**, and it gets more accurate every level.

- Add a list for the enemy bullets under `bullets = []`:

```python
enemy_bullets = []
```

- Bullets now need a colour. You won't see it yet, because classic mode draws everything white, but in Part 4 our bullets will glow cyan and the saucers' bullets will glow red. In the `Bullet` class, change the first line of `__init__` to:

```python
    def __init__(self, x, y, angle, speed, colour):
```

- Then add this line under `self.life = 50`:

```python
        self.colour = colour
```

- In `fire()`, change the `bullets.append` line to:

```python
        bullets.append(Bullet(x, y, ship.angle, 9, "cyan"))
```

- In the `Saucer` class's `__init__` function, add this line under `self.gone = False`:

```python
        self.shoot_timer = 60
```

- At the end of the saucer's `update` function, add these lines. Then add a new `shoot` function under it, inside the `Saucer` class:

```python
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
```

- In `check_collisions()`, add these lines just before the last `if` (the one that checks the ship hitting the saucer):

```python
    if ship.alive and ship.safe == 0:
        for bullet in enemy_bullets[:]:
            if distance(ship, bullet) < ship.radius:
                enemy_bullets.remove(bullet)
                ship_hit()
                break
```

- In `start_game()`, add this line under `particles.clear()`:

```python
    enemy_bullets.clear()
```

- In `next_level()`, add this line under `rocks.clear()`:

```python
    enemy_bullets.clear()
```

- In `update()`, add this line under `saucer = None` in the game over part:

```python
                enemy_bullets.clear()
```

- Still in `update()`, add these lines after the bullet loop, just before `if level >= 2 and saucer is None:`

```python
    for bullet in enemy_bullets[:]:
        bullet.update()
        if bullet.life <= 0:
            enemy_bullets.remove(bullet)
```

- In `draw()`, add these lines right after the `for bullet in bullets:` loop, above `if saucer:`

```python
    for bullet in enemy_bullets:
        bullet.draw()
```

- Press **Play**. Watch out for the saucers now!

<img src="/python-asteroids/part-3/fight-back.webp" alt="A small saucer shooting at the ship" style="width:400px;"/>

**What's going on?**

- Every second (60 frames) the saucer fires a bullet.
- The small saucer aims using `atan2`, which works out the angle from the saucer to you. Then it adds a random **wobble**, so it misses sometimes. At Level 4 the wobble is up to 17 degrees either way, but by Level 11 it's only 3 degrees. Watch out!
- `max(3, ...)` means "whichever is bigger", so the wobble never goes below 3.
- The enemy bullets are cleared at the start of each level and at game over, so they don't hang around.

*Can you change the `self.shoot_timer = 60` in the saucer's `update` function (the one inside `if self.shoot_timer == 0:`) to `20`? Yikes! Put it back afterwards.*

The classic game is complete!

# Challenges

Well done! You made it to the end of part three.

If you still have time today, then have a go at these extra challenges:

- *Show "SAUCER!" at the top of the screen while a saucer is flying*

- *Make the enemy bullets smash rocks too. Hint: copy the part of `check_collisions` where our bullets hit rocks*

- *Make the big saucer drop a bonus when you shoot it, such as an extra life*

- *Make the saucers appear from Level 1*

# Ready for Part 4?

[Go to Part 4?](../../part-4/starting-point/)
