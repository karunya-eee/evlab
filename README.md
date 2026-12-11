# Virtual Labs: 23EE2027 Electric and Hybrid Vehicle Laboratory

Division of Electrical and Electronics Engineering, Karunya Institute of Technology and Sciences, Coimbatore.

## Structure

| Path | Page |
|---|---|
| `index.html` | Course page: course details, objectives, outcomes (CO1–CO6), and the laboratory trainers |
| `pmsm/index.html` | EV Three-Phase PMSM Mid-Drive Motor and Controller Trainer: trainer details and its virtual labs |
| `pmsm/exp1/index.html` | PMSM trainer, experiment 1: Operation, speed control and direction control |
| `pmsm/exp2/index.html` | PMSM trainer, experiment 2: Brake interlock, 12 V auxiliary system and battery monitoring |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

Each virtual lab is a single self-contained HTML file (figures embedded); no libraries, server or login are needed.

## Publishing on GitHub Pages

Upload the whole folder, keeping the sub-folders, for example as `ehv-lab/` in the course site, and link the course page to `ehv-lab/index.html`. If Experiment 1 was published earlier as a single `index.html`, replace it with this structure.

## Adding a new trainer

1. Create a folder (e.g. `rig2w/`) with an `index.html` copied from `pmsm/index.html`, and edit the trainer details and experiment cards.
2. Put its virtual labs in `rig2w/exp1/`, `rig2w/exp2/`, … Keep the top bar in each lab page (`../../index.html` for the course page, `../index.html` for the trainer page).
3. On the course page, add a trainer card (or replace an "In preparation" card) with an "Open trainer page" link to `rig2w/index.html`.
