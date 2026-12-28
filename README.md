# Zhuofan Deng

I study how to recover the shape of a flexible fiber from strain measurements, and how robots use feedback to control motion. My projects combine optical sensing, curve geometry and robot learning.

[Shape sensing](#fiber-shape-sensing) · [Robot learning](#robot-learning) · [Interactive experiments](#interactive-experiments) · [Presentation tools](#presentation-tools)

## Fiber shape sensing

### [Reconstructing a 3D curve from three outer cores](https://github.com/Richard-2718/fiber-shape-reconstruction)

A fiber can twist without changing its centerline. The resulting rotation changes what the cores measure. I compared **13 methods** on the same **150 simulated shapes** to see how twist changes the reconstruction.

[![Simulated centerlines across a bending cycle, core rotation and tip displacement](https://raw.githubusercontent.com/Richard-2718/fiber-shape-reconstruction/main/comparison/figures/motion.png)](https://github.com/Richard-2718/fiber-shape-reconstruction#how-the-comparison-works)

The most accurate method depends on what the instrument can measure. Torsion-compensated Bishop achieved **11.49 mm** mean trajectory RMSE with an ideal reference core and known twist direction. When I withheld those inputs, Kalman–Bishop led at **12.64 mm**.

[Method guide](https://github.com/Richard-2718/fiber-shape-reconstruction#how-the-methods-work) · [Nine conditions](https://github.com/Richard-2718/fiber-shape-reconstruction#results-by-condition) · [Reproduce in MATLAB and PyTorch](https://github.com/Richard-2718/fiber-shape-reconstruction/blob/main/comparison/MOTION.md)

## Robot learning

### [Locomotion and manipulation in Isaac Lab](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions)

I trained three seeds per recipe and tested frozen policies in Isaac Sim. These figures use body poses recorded during simulation.

[![Five poses over 1.2 seconds of Humanoid locomotion](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/releases/download/v2.0.0/biped-2495.png)](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/tree/main/projects/humanoid)

**Humanoid** walked farther after longer training, from 69.37 to 83.08 m on average. When I masked foot forces and moments, the same comparison reversed. [Ant](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/tree/main/projects/ant) showed why measuring distance matters even when a policy stays upright.

[![A Franka Panda approaches the handle, closes its gripper and pulls the upper drawer](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/releases/download/v2.0.0/franka-pull.png)](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/tree/main/projects/franka)

**Franka Panda** learned to finish a partial demonstration. Keeping the last demonstrated velocity also opened the drawer. The [nine controller tests](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/tree/main/projects/franka) show how much a simple motion rule can explain.

[Run locally](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/blob/main/REPRODUCING.md) · [Seed results](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/blob/main/RESULTS.md) · [Static figures](https://github.com/Richard-2718/isaaclab-robot-rl-reproductions/releases/tag/v2.0.0)

## Interactive experiments

| [3D curve reconstruction](https://richard-2718.github.io/curve-reconstruction-demo/?lang=en) | [Optical fiber reflectometry](https://richard-2718.github.io/ofdr-range-demo/?lang=en) |
| --- | --- |
| [![Two projections of a reconstructed centerline](https://raw.githubusercontent.com/Richard-2718/curve-reconstruction-demo/main/projection.png)](https://richard-2718.github.io/curve-reconstruction-demo/?lang=en) | [![A simulated optical return before and after resampling](https://raw.githubusercontent.com/Richard-2718/ofdr-range-demo/main/comparison.png)](https://richard-2718.github.io/ofdr-range-demo/?lang=en) |

Open a lab in your browser to change parameters and export the data. The four optics labs support English and Chinese. Use **Copy link** to share the parameters.

| Live demo | Try this | Model |
| --- | --- | --- |
| [**3D curve reconstruction**](https://richard-2718.github.io/curve-reconstruction-demo/?lang=en) | Set the torsion of the final segment to zero. Check the side view to see the curve return to a plane. | [Frenet–Serret equations](https://github.com/Richard-2718/curve-reconstruction-demo) |
| [**OFDR fiber ranging**](https://richard-2718.github.io/ofdr-range-demo/?lang=en) | Compare the raw and resampled peaks, then change the bandwidth to see how it affects the distance bins. | [Frequency resampling](https://github.com/Richard-2718/ofdr-range-demo) |
| [**10× zoom lens**](https://richard-2718.github.io/finite-conjugate-zoom/?lang=en) | Play the 4–40 mm sweep. Watch the front group reverse direction while the sensor stays fixed. | [Paraxial optics](https://github.com/Richard-2718/finite-conjugate-zoom) |
| [**Singlet ray tracer**](https://richard-2718.github.io/singlet-ray-tracer/?lang=en) | Find the smallest RMS spot, then change the wavelength without moving the sensor. | [Spherical refraction](https://github.com/Richard-2718/singlet-ray-tracer) |
| [**Array Factor Lab**](https://richard-2718.github.io/array-factor-lab/?lang=en) | Steer the beam to 30°. Reduce the spacing from 0.80 to 0.66 wavelengths and watch the second beam disappear. | [Array factor](https://github.com/Richard-2718/array-factor-lab) |

## Presentation tools

- [Slide Proofsheet](https://github.com/Richard-2718/slide-proofsheet) turns exported slides into contact sheets and flags objects that extend past the edge of a slide when layout coordinates are available.
- [PPT Deck Builder](https://github.com/Richard-2718/ppt-deck-builder-skill) helps structure academic presentations and paper discussions.
