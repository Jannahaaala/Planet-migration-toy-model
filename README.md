# Planet migration toy model: two planets and resonance capture

A small Python model of two giant planets migrating inwards in a gas disk, built to explore how a
pair of planets can become locked in a mean-motion resonance. It is a self-study project connected
to the question behind the Grand Tack scenario (Masset & Snellgrove 2001; Griveaud et al. 2024).

## AI assistance (please read)
The code in this repository was written with the help of an AI assistant (Claude, by Anthropic).
I ran it, tested the experiments below, and wrote the notes in the "My observations" section myself.
<!-- Edit this paragraph so it describes exactly what YOU did. Keep it honest. -->

## What the model does
- Planar (2D) system: a fixed star (mass 1) and two planets with Jupiter-like and Saturn-like masses.
- Planet-planet gravity is integrated directly (`scipy.integrate.solve_ivp`, DOP853).
- The gas disk is NOT simulated. Its effect is replaced by two prescribed forces on each planet
  (Papaloizou & Larwood 2000):
  - migration: `a_mig = -v / (2 tau_a)`
  - eccentricity damping: `a_ecc = -2 (v . r) r / (r^2 tau_e)`
- The script measures the period ratio and the resonant angles to decide whether the pair is captured.

## What it cannot do
It cannot show outward migration of a resonant pair (the Grand Tack). That needs gas torques in a
hydrodynamic disk, for example with FARGO3D. This toy only covers the first step: capture into resonance.

## Install and run
```bash
pip install -r requirements.txt
python planet_migration_toy.py                       # default run, saves migration_toy_results.png
python planet_migration_toy.py --help                # all options
```
A default run takes about 20 seconds.

## Experiments to try
| Command | What I found when I ran it |
|---|---|
| `python planet_migration_toy.py` | Outer planet migrates inwards, the pair is captured in the **2:1** resonance (period ratio about 2.03), the resonant angle librates. |
| `python planet_migration_toy.py --tau-a-outer 1e5 --t-max 6e4` | Slower migration: still captured in 2:1. |
| `python planet_migration_toy.py --k-damp 10` | Weaker eccentricity damping: captured in 2:1 with larger eccentricities. |
| `python planet_migration_toy.py --resonance-j 3 --tau-a-outer 3e3 --t-max 1e4` | Fast migration: the pair passes the 2:1 resonance and is captured in **3:2** (period ratio about 1.5). |

(These are the results I checked; run them yourself and compare.)

## My observations
<!-- Write 3-5 sentences in your own words: what changed when you changed the migration speed and
the damping, and what you would need to add (a gas disk, gaps, torques) to model a Grand Tack. -->

## Output
The figure shows the semi-major axes, the period ratio, the eccentricities and the resonant angles
over time. A resonant angle that stays confined (librates) means the pair is locked in resonance.

## References
- Masset & Snellgrove (2001), Reversing type II migration: resonance trapping of a lighter giant protoplanet.
- Griveaud et al. (2024), on migration reversal of giant planets in low-viscosity disks.
- Papaloizou & Larwood (2000), On the orbital evolution and growth of protoplanets embedded in a gaseous disc.
