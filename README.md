# Conway's Game of Life -- Generation #75

> This repository runs three generative art engines in rotation,
> committed automatically every day via GitHub Actions -- forever.

---

## Today's Output  --  Day 225

**Date:** `2026-12-23`

```
·······█·······█·······█·████·······················
·········██···█··█···█·███···█···█··················
·········██·██···██··█·······██·███·················
·················██···█···█··█·█··█·················
····················███···█·····█···················
···························█··██····················
····························██····███···············
····················································
··············███···································
·················█··································
·······················█····························
·██···········█·······█·█··················███······
·██·····█···█···█·····█··█··························
·······█····████·······█····························
··········██···█········██··························
```

**Alive cells:** `80` / `780` (10.3 %)  
**Restarts:** `0`

Grid uses **toroidal wrapping** so patterns wrap around edges. Auto-restarts if it reaches a still life or dies out.

---

## Mode Rotation

Modes cycle: Life -> Waves -> Fractal -> Life -> ...

| Day | Mode |
|-----|------|
| Day 225 | life |  <- today
| Day 226 | waves |
| Day 227 | fractal |
| Day 228 | life |
| Day 229 | waves |
| Day 230 | fractal |

---

## How It Works

1. **GitHub Actions** runs `.github/workflows/daily.yml` every day at noon UTC
2. `automate.py` reads `life_state.json`, picks today's mode (`day % 3`),
   advances that engine by one step, and regenerates this README
3. `18` commits are pushed per day for solid dark-green shading on the graph
4. All three engines are **infinite** -- they never run out of new content

| Mode | Engine | Why infinite |
|------|--------|--------------|
| Life | Conway's Game of Life | Toroidal grid, auto-restarts if stagnant |
| Waves | Sine wave interference | Irrational frequency ratios, no exact period |
| Fractal | Mandelbrot zoom | Fractal detail is mathematically infinite |

---

*Auto-updated daily -- [Workflow](.github/workflows/daily.yml) -- [Script](automate.py)*
