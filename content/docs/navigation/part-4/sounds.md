---
title: Sounds
weight: 3
---

# Part 4 - {{< param "title" >}}

Let's add sound effects, with no sound files at all! Pygame Zero has a built-in `tone` that plays musical notes, like `"A4"`. That means the note A, in the 4th octave. Lower numbers are deeper notes.

- Add these lines under `saucer_timer = 0` at the top of your file:

```python
beat_timer = 0
beat_high = True
```

- Add a safe way to play a note, above `def wrap(thing):`

```python
def beep(note, length):
    try:
        tone.play(note, length)
    except Exception:
        pass  # no sound on this computer - that's OK!
```

Now add the sound effects. Bigger rocks make deeper booms!

- In `hit_rock`, add this line under the `explode` line:

```python
    beep(["C3", "F2", "C2"][rock.size - 1], 0.1)
```

- In `destroy_saucer`, add this line under the `explode` line:

```python
    beep("G2", 0.2)
```

- In `ship_hit`, add this line under the `explode` line:

```python
    beep("A1", 0.4)
```

- In the saucer's `shoot` function, add this line at the end, under the `enemy_bullets.append` line:

```python
        beep("E6", 0.05)
```

- In `fire`, add this line at the end, under the `bullets.append` line:

```python
        beep("A5", 0.05)
```

- Now add the famous **heartbeat**. Add this function under the `fire` function:

```python
def heartbeat():
    # The famous "dum... dum..." beat - it speeds up as rocks disappear
    global beat_timer, beat_high
    beat_timer -= 1
    if beat_timer <= 0:
        if beat_high:
            beep("A1", 0.1)
        else:
            beep("G1", 0.1)
        beat_high = not beat_high
        beat_timer = 15 + len(rocks) * 3
```

- In `update()`, add this line straight under `check_collisions()`, above the `if len(rocks) == 0:` lines:

```python
    heartbeat()
```

- Press **Play** and listen!

**What's going on?**

- `try:` and `except:` mean "try this, and if it goes wrong, don't crash". Some computers can't play sounds, so the game just stays quiet instead of stopping.
- `["C3", "F2", "C2"][rock.size - 1]` makes a list of three notes and picks one using the rock's size. A small rock (size 1) picks `"C3"`, and a big rock (size 3) picks the deepest note, `"C2"`.
- The heartbeat is two low notes taking turns. The fewer rocks there are, the shorter the gap, so the music speeds up as you get close to the end of a level. Players in the arcade found this really tense!

*Can you change the notes to make your own sound effects? Try notes from `"C1"` (very deep) to `"C8"` (very high).*
