# Conway's Game of Life -- Generation #70

> This repository runs three generative art engines in rotation,
> committed automatically every day via GitHub Actions -- forever.

---

## Today's Output  --  Day 210

**Date:** `2026-12-08`

```
·········███··█···███···█·····█·····················
·················██·█········█·██···················
····················██·····█·██·█··█················
················██·██······█······█·················
·····························███····················
·····························███···█················
···································█················
···································█················
····················································
···············██···································
···········██·███···························█·······
·██······████··██·······█···················█·······
·██·····█·█·██········██·██·················█·······
·······██·█·█··█······█···█·························
··········█·█████··█···████·····█··██···············
```

**Alive cells:** `87` / `780` (11.2 %)  
**Restarts:** `0`

Grid uses **toroidal wrapping** so patterns wrap around edges. Auto-restarts if it reaches a still life or dies out.

---

## Mode Rotation

Modes cycle: Life -> Waves -> Fractal -> Life -> ...

| Day | Mode |
|-----|------|
| Day 210 | life |  <- today
| Day 211 | waves |
| Day 212 | fractal |
| Day 213 | life |
| Day 214 | waves |
| Day 215 | fractal |

---

## How It Works

1. **GitHub Actions** runs `.github/workflows/daily.yml` every day at noon UTC
2. `automate.py` reads `life_state.json`, picks today's mode (`day % 3`),
   advances that engine by one step, and regenerates this README
3. `20` commits are pushed per day for solid dark-green shading on the graph
4. All three engines are **infinite** -- they never run out of new content

| Mode | Engine | Why infinite |
|------|--------|--------------|
| Life | Conway's Game of Life | Toroidal grid, auto-restarts if stagnant |
| Waves | Sine wave interference | Irrational frequency ratios, no exact period |
| Fractal | Mandelbrot zoom | Fractal detail is mathematically infinite |

---

*Auto-updated daily -- [Workflow](.github/workflows/daily.yml) -- [Script](automate.py)*
