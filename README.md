# Ratio Games and the Ergodicity Paradox: Ensemble vs Time Average Simulator

Interactive simulator revealing why multiplicative ratio games are non-ergodic. Ensemble averages lie, time averages ruin, and Kelly betting is the only escape.

**Live Demo:** [ergodicity-kelly-simulator.vercel.app](https://ergodicity-kelly-simulator.vercel.app)

---

## The Bet

Flip a coin. Heads = **+50%** wealth. Tails = **-40%** wealth.

| Metric | Value | Meaning |
|---|---|---|
| Expected Value per flip | **+5%** | Looks profitable |
| Geometric growth per flip | **-5.27%** | Actual outcome: ruin |

The same bet. The same coin. Two completely different realities depending on how you measure it. That gap is **ergodicity**, or the lack of it.

---

## What It Simulates

### Mode 1: 1000 People (Ensemble Average)
1000 people each flip independently for N periods. A few get astronomically lucky and pull the group mean upward. The median person is nearly broke. The ensemble average looks great. This is misleading.

### Mode 2: 1 Person (Time Average)
One person flips the same coin N times in a row. They trend toward zero every time, regardless of seed. The geometric growth line (green) goes down. The expected value line (red) goes up. The gap between them is the ergodicity problem made visible.

---

## PECS Concepts Demonstrated

| Concept | How It Appears |
|---|---|
| **Ratio Games** | Kelly Criterion, optimal bet fraction that maximises geometric growth |
| **Probability Distribution** | Bernoulli coin flip as the base stochastic process |
| **Monte Carlo Simulation** | N people x P periods sampled via seeded RNG |
| **Performance Metrics** | Ensemble average vs time average vs median vs geometric mean |
| **Stochastic Processes** | Multiplicative random walk, log-wealth follows a random walk |

---

## Key Math

**Expected value per flip:**
```
EV = 0.5 x 1.5 + 0.5 x 0.6 = 1.05  →  +5% per flip
```

**Geometric growth rate:**
```
g = exp(0.5 x ln(1.5) + 0.5 x ln(0.6)) = 0.9473  →  -5.27% per flip
```

**Kelly optimal bet fraction:**
```
f* = p / loss_fraction - q / gain_fraction
f* = 0.5/0.4 - 0.5/0.5 = 1.25 - 1.0 = 0.25  →  bet only 25%
```

At f = 25%, geometric growth flips to **+0.62% per flip**, the only fraction that turns this losing game into a winner.

---

## Features

- Real-time animated chart, graph builds up period by period
- Kelly Criterion slider, track turns green below Kelly and red above
- Kelly button that snaps instantly to the optimal fraction
- Live chips showing Kelly %, geometric growth at current fraction, and over/under-betting status
- Re-run with new random seed, same parameters
- Log / Linear scale toggle
- Glassmorphism UI, black background, green for gains, red for losses

---

## Run Locally

No build step. No dependencies. Just open the file.

```bash
open index.html
```

---

## Stack

Pure HTML / CSS / JavaScript, single file, zero frameworks, Canvas API for real-time chart rendering, seeded RNG (mulberry32) for reproducible simulations.
