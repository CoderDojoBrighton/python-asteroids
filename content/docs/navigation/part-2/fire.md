---
title: Fire!
weight: 2
---

# Part 2 - {{< param "title" >}}

Let's press **space** to fire bullets. There could be lots of bullets at once, so we'll keep them all in a **list**.

- Add this line under the `FLAME_SHAPE` line, with an empty line before it:

```python
bullets = []
```

- Add the bullet blueprint and a `fire` function above `ship = Ship()`:

```python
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


def fire():
    if len(bullets) < 4:
        rad = math.radians(ship.angle)
        x = ship.x + math.sin(rad) * 15
        y = ship.y - math.cos(rad) * 15
        bullets.append(Bullet(x, y, ship.angle, 9))
```

- Change your `update()` function so it looks like this:

```python
def update():
    ship.update()
    for bullet in bullets[:]:
        bullet.update()
        if bullet.life <= 0:
            bullets.remove(bullet)
```

- Change your `draw()` function so it looks like this, and add the new `on_key_down` function under it:

```python
def draw():
    screen.fill("black")
    for bullet in bullets:
        bullet.draw()
    ship.draw()


def on_key_down(key):
    if key == keys.SPACE:
        fire()
```

- Press **Play**, and press **space** to shoot.

<img src="/python-asteroids/part-2/fire.webp" alt="Bullets flying out of the ship" style="width:400px;"/>

**What's going on?**

- `fire` works out where the ship's nose is (15 pixels in front of the middle) and makes a new bullet there, flying the same way the ship is pointing.
- Each bullet has a `life`. It goes down by 1 every frame, and when it reaches 0 we remove the bullet. So bullets fade out after 50 frames, which is less than a second.
- `len(bullets) < 4` means only 4 bullets at a time, just like the arcade game. You can't just hammer the fire button!
- `bullets[:]` makes a **copy** of the list to loop through. We need that because we're removing things from the real list as we go.
- `on_key_down` runs once each time a key is pressed. That's better than `keyboard.space`, which would fire every single frame.

*Can you change `< 4` to `< 40`? Bullet storm! Put it back afterwards, or the game will be too easy.*
