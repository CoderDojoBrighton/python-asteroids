# Python Asteroids

A step-by-step tutorial for building the 1979 arcade classic Asteroids in Python using [Pygame Zero](https://pygame-zero.readthedocs.io/) and the [Mu editor](https://codewith.mu/).

The tutorial is published at https://coderdojobrighton.github.io/python-asteroids

## What's in this repository

```text
python-asteroids/
├── code/asteroids.py   # The finished game
├── content/            # The tutorial pages (Markdown, built with Hugo)
├── static/             # Screenshots and the favicon
├── themes/hugo-book/   # The Hugo theme
└── hugo.toml           # Hugo settings
```

## The tutorial

1. **Part 1** - draw a spaceship, make it turn, and fly it through space
2. **Part 2** - fire bullets, add the asteroids, and blast them to bits
3. **Part 3** - lives and game over, levels, and enemy flying saucers
4. **Part 4** - modern graphics, sound effects, hyperspace and extra lives

## Run the finished game

The game doesn't need any pictures or sounds: everything is drawn with lines, and the sounds are notes made by Pygame Zero's `tone`. Open `code/asteroids.py` in Mu, switch to **Pygame Zero** mode and press **Play**.

Without Mu, install Pygame Zero and run it with `pgzrun`:

```bash
pip install pgzero
pgzrun code/asteroids.py
```

## Controls

| Key | Action |
| --- | --- |
| Left / Right | Turn |
| Up | Thrust |
| Space | Fire |
| H | Hyperspace |
| V | Swap between classic and modern graphics |
| Enter | Start, or play again |

## Working on the tutorial

The tutorial is built with [Hugo](https://gohugo.io/) and the [hugo-book](https://github.com/alex-shpak/hugo-book) theme. To preview it locally:

```bash
make docs
```

or run `hugo server` and open http://localhost:1313/python-asteroids/

Pushing to `main` builds and deploys the site to GitHub Pages using `.github/workflows/hugo.yaml`.
