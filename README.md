# Sine Wave Interference Art -- Day 72

> This repository runs three generative art engines in rotation,
> committed automatically every day via GitHub Actions -- forever.

---

## Today's Output  --  Day 214

**Date:** `2026-12-12`

```
..::::::::::::|||||::..    .::|++++|:..     .:|++++||:..   .
.:||++++|||::::::|||:::::::|||++++||:.....::|++**++|:..  ..:
|+*###**+||::::||++****++++|||+++++|||||||++*****++|:::::||+
*#####*+||::::|+**####**+||||||++******+++++++++++++||||++**
****++||:::::|++*###**+|::..::|+**#***+||::::||+++++++++++++
:|||:::::::::||++++||:..  ..:||+***+||:.   ..:|+++++||::...:
..::::|::::::::::::::......::||++||::.     .:|+++++|:.     .
.:|+++++|::.....:::|||||:::::|||||:::....::||++++||:..   .::
+**##**+|::...:||+*****++||:::|||+++++||||+++++++|||::::||+*
*####*++|::::|+**#####*+||:::||+**###**+++|||+++++++++++++**
++++++|||::||++*###**+|:::::||+*####*++|::::||++*****+++||||
:::|||||||||||||++|||::...::||+***++|:..  ..:|+****+||:....:
..:||||||:::....:::::::::::::|||||::..   ..:||++++|:.     ..
:|+++++|::.   ..::||||||:::::::::::::::::::|||||||:..   ..:|
+*****+|:.....:|+*****+||::..::||++++++|||||||||||||:::|||++
*****++||:::|++*#####*+|:::::|+**####*++||:|||++*****+++++++
++++++++|||+++******++|::::||+*#####*+|:::::|+**###**++|||||
::||+++++|||||||||||||::::|||++**++||:....::|+*****+|:.....:
```

Three sine waves with **irrational frequency ratios** (`4.0`, `2.718 ~ e`, `3.141 ~ pi`) interfere and beat against each other.  
Phase advances `0.25 rad` per day -- the pattern shifts and **never exactly repeats** due to the irrational ratios.

---

## Mode Rotation

Modes cycle: Life -> Waves -> Fractal -> Life -> ...

| Day | Mode |
|-----|------|
| Day 214 | waves |  <- today
| Day 215 | fractal |
| Day 216 | life |
| Day 217 | waves |
| Day 218 | fractal |
| Day 219 | life |

---

## How It Works

1. **GitHub Actions** runs `.github/workflows/daily.yml` every day at noon UTC
2. `automate.py` reads `life_state.json`, picks today's mode (`day % 3`),
   advances that engine by one step, and regenerates this README
3. `14` commits are pushed per day for solid dark-green shading on the graph
4. All three engines are **infinite** -- they never run out of new content

| Mode | Engine | Why infinite |
|------|--------|--------------|
| Life | Conway's Game of Life | Toroidal grid, auto-restarts if stagnant |
| Waves | Sine wave interference | Irrational frequency ratios, no exact period |
| Fractal | Mandelbrot zoom | Fractal detail is mathematically infinite |

---

*Auto-updated daily -- [Workflow](.github/workflows/daily.yml) -- [Script](automate.py)*
