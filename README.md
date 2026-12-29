# Zhuofan Deng

I study how strain in an optical fiber reveals its 3D shape and how robots use feedback to control motion. I build simulations and interactive experiments to test those ideas.

[Shape sensing](#fiber-shape-sensing) · [Robot learning](#robot-learning) · [Interactive optics](#interactive-optics-and-arrays) · [Tools](#presentation-tools)

## Fiber shape sensing

### [13 methods for 3D fiber shape reconstruction](https://github.com/Richard-2718/fiber-shape-methods)

A fiber can twist without moving its centerline. How much of that twist does a reconstruction mistake for bending?

[![Torsion-compensated Bishop reconstruction compared with a simulated centerline. The tip error in this frame is 22.89 mm.](https://raw.githubusercontent.com/Richard-2718/fiber-shape-methods/main/figures/method-06.png)](https://github.com/Richard-2718/fiber-shape-methods/blob/main/figures/README.md#method-06)

*One simulated frame with bending, twist and noise. The dotted line connects the reference and reconstructed tips. The shaded band shows the middle 80% of position errors at each station across 216 frames.*

I tested **11 MATLAB solvers and two PyTorch models** on 24 simulated motion paths. The torsion-compensated Bishop method had an ideal reference core and knew the twist direction. Even so, adding 5 microstrain of noise per outer core raised its mean trajectory RMSE from **0.001 to 12.8 mm**. The stretch signal it used to estimate twist peaked at just 1.04 microstrain.

[View all 13 reconstructions](https://github.com/Richard-2718/fiber-shape-methods/tree/main/figures) · [Compare errors](https://github.com/Richard-2718/fiber-shape-methods#motion-results) · [Inspect the sensor model](https://github.com/Richard-2718/fiber-shape-methods/blob/main/EXPERIMENT.md#what-the-cores-measure) · [Run the experiment](https://github.com/Richard-2718/fiber-shape-methods#quick-start)

Two browser experiments let you explore the geometry and the optical readout separately.

| [Bend a 3D curve](https://richard-2718.github.io/curve-reconstruction-demo/?lang=en) | [Explore OFDR ranging](https://richard-2718.github.io/ofdr-range-demo/?lang=en) |
| --- | --- |
| [![Two projections of a curve reconstructed from curvature and torsion](https://raw.githubusercontent.com/Richard-2718/curve-reconstruction-demo/main/projection.png)](https://richard-2718.github.io/curve-reconstruction-demo/?lang=en) | [![Simulated optical return before and after frequency resampling](https://raw.githubusercontent.com/Richard-2718/ofdr-range-demo/main/comparison.png)](https://richard-2718.github.io/ofdr-range-demo/?lang=en) |
| Change the torsion and watch the side view. [Source](https://github.com/Richard-2718/curve-reconstruction-demo) | Compare peaks before and after resampling. [Source](https://github.com/Richard-2718/ofdr-range-demo) |

## Robot learning

### [Locomotion and manipulation in Isaac Lab](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions)

I trained policies with three random seeds per recipe and evaluated them in simulation. Two comparisons changed how I interpreted success.

[![Five recorded poses over 1.2 seconds of simulated humanoid locomotion](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/releases/download/v2.0.0/biped-2495.png)](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/tree/main/projects/humanoid)

**Humanoid.** Longer training increased mean walking distance from 69.37 to 83.08 m. Masking foot forces and moments reversed the comparison. The [Ant experiments](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/tree/main/projects/ant) also show how a robot can stay upright while making little progress.

[![A simulated Franka Panda grasps a handle and opens a drawer](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/releases/download/v2.0.0/franka-pull.png)](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/tree/main/projects/franka)

**Franka Panda.** A learned policy finished opening a drawer after a partial demonstration. Continuing at the last demonstrated velocity also worked. [Compare nine controller tests](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/tree/main/projects/franka).

[Reproduce the runs](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/blob/main/REPRODUCING.md) · [Results by seed](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/blob/main/RESULTS.md)

## Interactive optics and arrays

- [**10× zoom lens**](https://richard-2718.github.io/finite-conjugate-zoom/?lang=en) · Sweep from 4 to 40 mm and watch the front group reverse direction. [Source](https://github.com/Richard-2718/finite-conjugate-zoom)
- [**Singlet ray tracer**](https://richard-2718.github.io/singlet-ray-tracer/?lang=en) · Find the smallest RMS spot, then change the wavelength while keeping the sensor fixed. [Source](https://github.com/Richard-2718/singlet-ray-tracer)
- [**Array Factor Lab**](https://richard-2718.github.io/array-factor-lab/?lang=en) · Steer the beam to 30° and reduce element spacing until the second beam disappears. [Source](https://github.com/Richard-2718/array-factor-lab)

## Presentation tools

[Slide Proofsheet](https://github.com/Richard-2718/slide-proofsheet) creates contact sheets and flags off-slide objects when layout coordinates are available. [PPT Deck Builder](https://github.com/Richard-2718/ppt-deck-builder-skill) helps organize research talks and paper discussions.
