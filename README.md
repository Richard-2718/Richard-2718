# Fiber sensing and scientific computing

Where does a bent fiber end, and how can a change in laser sweep speed shift a measured distance? These small, reproducible experiments explore both questions with synthetic data.

| [3D curve reconstruction](https://richard-2718.github.io/curve-reconstruction-demo/) | [Optical fiber reflectometry](https://richard-2718.github.io/ofdr-range-demo/) |
| --- | --- |
| [![Two projections of a reconstructed centerline](https://raw.githubusercontent.com/Richard-2718/curve-reconstruction-demo/main/projection.png)](https://richard-2718.github.io/curve-reconstruction-demo/) | [![A simulated optical return before and after resampling](https://raw.githubusercontent.com/Richard-2718/ofdr-range-demo/main/comparison.png)](https://richard-2718.github.io/ofdr-range-demo/) |
| Rotate the fiber and trace its moving frame. Change the torsion of the final segment to see the tip rise or fall. | Locate a reflector at 5 m. Switch between uniform and rippled sweeps to see the range spectrum change. |

### Interactive experiments

Open a lab in your browser to change parameters and export the data. The four optics labs support English and Chinese. Use **Copy link** to share the parameters.

| Live demo | Try this | Model |
| --- | --- | --- |
| [**3D curve reconstruction**](https://richard-2718.github.io/curve-reconstruction-demo/) | Set the torsion of the final segment to zero. Check the side view to see the curve return to a plane. | [Frenet–Serret equations](https://github.com/Richard-2718/curve-reconstruction-demo) |
| [**OFDR fiber ranging**](https://richard-2718.github.io/ofdr-range-demo/) | Compare the raw and resampled peaks, then change the bandwidth to see how it affects the distance bins. | [Frequency resampling](https://github.com/Richard-2718/ofdr-range-demo) |
| [**10× zoom lens**](https://richard-2718.github.io/finite-conjugate-zoom/) | Play the 4–40 mm sweep. Watch the front group reverse direction while the sensor stays fixed. | [Paraxial optics](https://github.com/Richard-2718/finite-conjugate-zoom) |
| [**Singlet ray tracer**](https://richard-2718.github.io/singlet-ray-tracer/) | Find the smallest RMS spot, then change the wavelength without moving the sensor. | [Spherical refraction](https://github.com/Richard-2718/singlet-ray-tracer) |
| [**Array Factor Lab**](https://richard-2718.github.io/array-factor-lab/) | Steer the beam to 30°. Reduce the spacing from 0.80 to 0.66 wavelengths and watch the second beam disappear. | [Array factor](https://github.com/Richard-2718/array-factor-lab) |

### Presentation tools

- [Slide Proofsheet](https://github.com/Richard-2718/slide-proofsheet) turns exported slides into contact sheets and flags objects that extend past the edge of a slide when layout coordinates are available.
- [PPT Deck Builder](https://github.com/Richard-2718/ppt-deck-builder-skill) helps structure academic presentations and paper discussions.
