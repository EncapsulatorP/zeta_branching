# Zeta Branching Project

This repository explores recursive complex-domain transformations based on a zeta-inspired kernel, and includes a learned surrogate model for faster plotting and parameter sweeps.

## Interactive view

[Open the Zeta Branching exhibit](<https://encapsulatorp.com/interactive/?topic=zeta-branching>) to explore it in your browser.

## Logistic hotspots

![Two contour maps of the final logistic factor for α = 1 and α = 2, with two sampled peaks labelled on each map](outputs/zeta_branching_logistic_hotspots.svg)

Color encodes the magnitude of the final logistic factor `|r|` on a shared log scale. The panels use the exhibit presets: three iterations for α = 1 and two for α = 2, with `a = 0`, `b = 1.25`, `λ = 1`, and `N = 3`.

Numbered markers identify the two strongest interior grid peaks for each exponent after accounting for symmetry and requiring at least 0.35 separation. Each panel samples a 481 × 481 grid over `[-3, 3] × [-3, 3]`. Hollow rings indicate symmetric counterparts.

## Folder layout

- `scripts/`: all Python source scripts
  - `zeta_branching.py`: baseline recursive kernel and plot generation
  - `zeta_surrogate.py`: surrogate training and validation for `(alpha, cut_angle)`
  - `branched_mp4_zeta.py`: extended surrogate with `gamma` and animation support
  - `navier_stokes_branching.py`: Navier-Stokes-inspired branching renderer using a phase integral kernel
- `models/`: trained model checkpoints and cached datasets
  - `.pt` files: PyTorch model checkpoints
  - `.npz` files: cached generated datasets
- `outputs/`: generated visual artifacts
  - `.png`: sweep and validation figures
  - `.gif` / `.mp4`: animations

## What each script does

### `scripts/zeta_branching.py`
- Computes recursive zeta-branch transforms directly (ground truth behavior).
- Produces depth, alpha, and branch-cut sweep plots.
- Saves figures into `outputs/`.

### `scripts/zeta_surrogate.py`
- Builds training data from the recursive kernel.
- Trains an MLP surrogate to predict transformed complex outputs quickly.
- Loads/saves model and dataset in `models/`.
- Saves validation and sweep plots into `outputs/`.

### `scripts/branched_mp4_zeta.py`
- Adds `gamma` as an extra control parameter.
- Trains/loads a richer surrogate model.
- Can generate validation plots and cut-angle/alpha sweep animations.
- Reads/writes model data in `models/` and media in `outputs/`.

### `scripts/navier_stokes_branching.py`
- Replaces the zeta kernel with a Navier-Stokes-inspired scalar field.
- Uses the integral `int_0^1 exp(i * 2*pi * NS(z) * alpha) d alpha` as the complex response.
- Produces depth, viscosity, and frequency sweep plots plus a hero shot.
- Saves figures into `outputs/`.

## Typical usage

Run from the repository root:

```powershell
python scripts/zeta_branching.py
```

```powershell
python scripts/zeta_surrogate.py
```

```powershell
python scripts/branched_mp4_zeta.py --frames 60 --param cut_angle
```

Optional examples:

```powershell
python scripts/branched_mp4_zeta.py --skip-validation
python scripts/branched_mp4_zeta.py --param alpha --frames 80
python scripts/branched_mp4_zeta.py --retrain
python scripts/navier_stokes_branching.py --skip-show
```

## Notes

- Existing generated artifacts were moved into `models/` and `outputs/`.
- Scripts were updated to use project-root-relative paths, so they keep working after the reorganization.
- If `ffmpeg` is unavailable, animation export falls back to GIF when possible.

## License

Code is released under the [MIT License](LICENSE). Research notes, proofs and
figures are released under [CC BY 4.0](LICENSE-CONTENT.md).

<img src="https://raw.githubusercontent.com/EncapsulatorP/EncapsulatorP.github.io/main/assets/onionline.svg" width="420" alt="Onionline: a wireframe torus turns into an onion and then into a Klein bottle. Free the onions from the torus.">

<sub>The “onionline” mark is decorative project artwork and does not modify or restrict either licence.</sub>
