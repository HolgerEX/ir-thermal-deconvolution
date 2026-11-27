# Experimental Project Guide
# Spatially Resolved Thermal Reconstruction via Overlapping IR Thermometer Measurements

**Project type:** Experimental instrumentation and computational imaging  
**Implementation strategy:** Low-cost, single-pixel infrared radiometer with mechanical scanning  
**Primary objective:** Investigate whether overlapping measurements from a single-point IR thermometer can be used to reconstruct a spatially resolved 2D thermal distribution.

**Project maturity:** Experimental concept – feasibility to be demonstrated  
**Target prototype budget:** Approximately €105–200  
**Recommended implementation:** ESP32 + thermopile IR sensor + XY positioning system + Python reconstruction software

---

# 1. Project Overview

## 1.1 Concept

Conventional single-point infrared (IR) thermometers measure thermal radiation originating from a finite Field of View (FOV). The detector integrates radiation over its optical footprint and produces a single temperature reading.

Consequently, multiple spatially distinct thermal features within the sensor footprint cannot generally be distinguished from an individual measurement.

This project investigates whether spatial information can be recovered by mechanically moving a single-point IR sensor across a target surface and recording overlapping measurements at accurately known positions.

The proposed approach combines:

1. Single-point infrared radiometry.
2. Controlled mechanical positioning.
3. Geometric modeling of the sensor's measurement footprint.
4. Experimental calibration of the optical Point Spread Function (PSF).
5. Regularized inverse reconstruction.
6. Conversion of reconstructed radiance into temperature.

The intended result is a computationally reconstructed 2D thermal map using an inexpensive sensor instead of a conventional thermal camera.

## 1.2 Core hypothesis

A single-point IR thermometer contains spatial information about the temperature distribution within its measurement footprint, although that information is not directly accessible from an individual measurement.

By acquiring multiple measurements with deliberately shifted and overlapping footprints, the resulting measurement system may contain enough independent information to estimate a higher-resolution spatial radiance distribution.

The central experimental hypothesis is:

**A calibrated single-pixel IR sensor, combined with sub-spot mechanical scanning and regularized reconstruction, can distinguish spatial thermal features that cannot be distinguished reliably by individual sensor measurements.**

The achievable improvement depends on optical sensitivity, measurement noise, positioning accuracy and the conditioning of the inverse problem.

## 1.3 Expected applications

Potential applications include:

- Detection and localization of hotspots on electronic circuit boards.
- Thermal inspection of heated metal plates.
- Identification of localized heating defects.
- Temperature distribution measurements on pipes.
- Low-cost thermal inspection of stationary objects.
- Experimental investigation of computational imaging techniques.

The initial project will focus on stationary, approximately planar surfaces.

---

# 2. Physical Measurement Principle

## 2.1 Single-point infrared measurement

An IR thermometer does not measure the temperature at a mathematical point.

Instead, its optical system collects radiation from an angular region determined by its Field of View.

For a sensor with a nominal angular FOV of \(\alpha\), the approximate measurement footprint on a perpendicular flat surface is:

\[
D=2d\tan\left(\frac{\alpha}{2}\right)
\]

where:

- \(D\): nominal footprint diameter.
- \(d\): sensor-to-target distance.
- \(\alpha\): angular FOV.

For small angles:

\[
D\approx d\alpha
\]

where \(\alpha\) is expressed in radians.

The nominal footprint is not a hard-edged measurement region. The sensor has a spatial sensitivity distribution, with contributions from different positions receiving different weights.

Therefore, the actual measurement should be modeled using a Point Spread Function (PSF).

## 2.2 Overlapping measurements

Consider a sensor with a nominal footprint diameter of 10 mm.

If the sensor is moved in increments of 2.5 mm, consecutive measurements overlap substantially.

Each measurement contains a different weighted combination of the thermal radiation originating from the target.

A sufficiently varied collection of overlapping measurements can provide information about the underlying spatial distribution.

The reconstruction algorithm uses this information to estimate the individual spatial contributions.

An important limitation is that oversampling does not automatically create additional optical resolution. The method can recover sub-footprint information only where the measurements contain sufficient independent information relative to their noise.

---

# 3. Mathematical Forward Model

## 3.1 Radiometric measurement domain

The reconstruction should be performed in the radiance domain rather than directly in degrees Celsius or Kelvin.

The Stefan–Boltzmann relationship:

\[
L=\varepsilon\sigma T^4
\]

is a useful approximation for total blackbody radiation, but it is not generally an accurate conversion model for narrow-band IR thermometers.

Many inexpensive thermopile sensors operate in a limited spectral range, commonly around 8–14 µm.

A more appropriate expression for blackbody spectral-band radiance is:

\[
L_{\mathrm{band}}(T)=
\int_{\lambda_1}^{\lambda_2}
R(\lambda)B_\lambda(T)\,d\lambda
\]

where:

- \(R(\lambda)\): spectral response of the sensor.
- \(B_\lambda(T)\): Planck spectral radiance.
- \(\lambda_1,\lambda_2\): relevant spectral boundaries.

For an opaque surface, the outgoing radiance can be approximated as:

\[
q_j=
\varepsilon_jL_{\mathrm{band}}(T_j)
+
(1-\varepsilon_j)L_{\mathrm{band}}(T_{\mathrm{refl},j})
\]

where:

- \(\varepsilon_j\): surface emissivity.
- \(T_j\): actual surface temperature.
- \(T_{\mathrm{refl},j}\): effective reflected ambient temperature.
- \(q_j\): outgoing radiance contribution.

For the first experiment, emissivity should be kept approximately constant across the target.

## 3.2 Raw sensor signal

The sensor's raw digital output should be preferred over its calculated object-temperature output.

A simplified calibrated measurement model is:

\[
y_i=b_i+g\sum_{j=1}^{N}A_{ij}q_j+\eta_i
\]

where:

- \(y_i\): raw or calibrated sensor measurement.
- \(b_i\): detector offset.
- \(g\): measurement gain.
- \(A_{ij}\): spatial sensitivity coefficient.
- \(q_j\): outgoing radiance of target cell \(j\).
- \(\eta_i\): measurement noise.

The relationship between raw sensor counts and physical radiance must be established experimentally or through suitable sensor calibration data.

Raw thermopile measurements are not automatically calibrated absolute radiance values.

The sensor's internal filtering, ambient compensation, gain and signal-processing configuration must also be considered.

## 3.3 Target discretization

Divide the target surface into \(N\) spatial cells.

Represent the unknown radiance distribution as:

\[
\mathbf{x}=
[x_1,x_2,\ldots,x_N]^T
\]

For \(M\) sensor measurements:

\[
\mathbf{y}=
[y_1,y_2,\ldots,y_M]^T
\]

The spatial reconstruction problem becomes:

\[
\boxed{\mathbf{y}=\mathbf{A}\mathbf{x}+\boldsymbol{\eta}}
\]

Here, \(\mathbf{A}\) is an \(M\times N\) sensitivity matrix.

## 3.4 Construction of the sensitivity matrix

Each row of \(\mathbf{A}\) represents one sensor measurement.

The matrix is constructed using the sensor position, viewing direction, target geometry and calibrated PSF.

For each measurement:

1. Determine the sensor position and orientation.
2. Project the viewing region onto the target surface.
3. Determine which target cells contribute to the measurement.
4. Assign weights based on the calibrated spatial sensitivity.
5. Normalize the weights.

A simplified representation is:

\[
A_{ij}=
\frac{h_i(\mathbf r_j)}
{\sum_{k=1}^{N}h_i(\mathbf r_k)}
\]

where:

- \(h_i(\mathbf r_j)\): sensitivity at target cell \(j\) for measurement \(i\).
- \(\mathbf r_j\): spatial coordinates of cell \(j\).

The normalized model assumes that the target grid covers the relevant measurement footprint.

For more accurate radiometric modeling, the weights should also account for projected surface area, angular response, optical transmission and any relevant atmospheric attenuation.

### Geometric projection

For a flat target at normal incidence, the nominal footprint is approximately circular.

For a sensor tilted by angle \(\theta\), its projected footprint becomes elliptical.

The major-axis elongation is approximately:

\[
D_{\mathrm{major}}=
\frac{D_{\mathrm{minor}}}{\cos\theta}
\]

This approximation applies to a planar surface and a suitably defined conical viewing region.

For the initial implementation, avoid variable tilt and maintain normal incidence.

---

# 4. Inverse Reconstruction

## 4.1 Why direct inversion is unsuitable

The matrix \(\mathbf A\) is generally ill-conditioned.

Neighboring measurements have strongly overlapping footprints, resulting in correlated rows.

Direct matrix inversion can amplify measurement noise and produce unrealistic spatial fluctuations.

Instead, solve a constrained regularized optimization problem:

\[
\hat{\mathbf{x}}=
\arg\min_{\mathbf{x}\geq0}
\left[
\|\mathbf A\mathbf x-\mathbf y\|_2^2
+
\lambda R(\mathbf x)
\right]
\]

The non-negativity constraint ensures that reconstructed radiance values remain physically meaningful.

## 4.2 Regularization methods

### A. Tikhonov regularization

\[
R(\mathbf{x})=\|\nabla\mathbf{x}\|_2^2
\]

Advantages:

- Computationally inexpensive.
- Numerically stable.
- Suitable for smooth temperature distributions.

Disadvantages:

- Can blur sharp thermal boundaries.
- May suppress small localized hotspots.

### B. Total Variation regularization

\[
R(\mathbf{x})=
\sum_j|\nabla x_j|
\]

Advantages:

- Preserves sharp thermal transitions.
- Suitable for detecting localized hotspots.
- Often useful for piecewise-smooth thermal distributions.

Disadvantages:

- Can introduce staircase artifacts.
- Requires careful selection of regularization strength.

### C. Background-subtracted L1 regularization

\[
R(\mathbf{x})=
\|\mathbf{x}-\mathbf{x}_{\mathrm{bg}}\|_1
\]

Advantages:

- Useful for detecting isolated hotspots.
- Suitable when the background radiance is approximately known.

Disadvantages:

- Requires a reliable background estimate.
- Can suppress weak thermal features.

## 4.3 Recommended initial algorithm

Start with non-negative Tikhonov regularization.

Once the forward model has been validated, implement Total Variation regularization.

Recommended software:

- Python.
- NumPy.
- SciPy.
- CVXPY.
- Matplotlib.

No GPU or specialized computing hardware is required for the initial experiment.

## 4.4 Regularization parameter selection

The regularization parameter \(\lambda\) determines the balance between fitting the measurements and suppressing noise.

A small value can produce noisy reconstructions.

A large value can suppress real thermal features.

Test several values using synthetic and experimentally measured datasets.

Where possible, use independent validation measurements or a discrepancy principle rather than choosing the value solely because the reconstructed image looks visually convincing.

---

# 5. Experimental Hardware Architecture

## 5.1 Recommended low-cost sensor

The first sensor candidate is the:

**Melexis MLX90614 thermopile sensor, narrow-FOV variant.**

Reasons for selecting this sensor family:

- Relatively inexpensive.
- Digital SMBus interface.
- Accessible raw IR measurement registers.
- Integrated ambient temperature measurement.
- Established documentation.
- No need for external analog amplification in the basic configuration.

The raw IR channel registers provide additional experimental possibilities beyond the calculated object-temperature output.

The specific sensor variant must be selected carefully. Different MLX90614 variants have different optical FOVs.

A narrow-FOV 5° variant is a useful candidate.

Manufacturer documentation:

https://www.melexis.com/-/media/files/documents/datasheets/mlx90614-datasheet-melexis.pdf

Important: the nominal FOV definition and the actual spatial sensitivity profile are not interchangeable. The PSF must be calibrated for the selected sensor.

## 5.2 Alternative sensor

An alternative is the MLX90640 thermal array.

It provides a 32 × 24 pixel thermal image.

A low-cost thermal array can be useful as an independent comparison instrument, although it does not replace the proposed single-pixel reconstruction experiment.

## 5.3 Hardware components

| Component | Recommended implementation |
|---|---|
| IR sensor | MLX90614 narrow-FOV variant |
| Microcontroller | ESP32 |
| Communication | SMBus / I2C |
| X positioning | Stepper motor and linear guide |
| Y positioning | Stepper motor and linear guide |
| Motor drivers | A4988 or equivalent |
| Motion control | Stepper control firmware |
| Position reference | Limit switches |
| Processing | PC running Python |
| Mechanical frame | DIY aluminium extrusion or reused 3D printer |
| Target | Flat, high-emissivity heated surface |

## 5.4 Indicative prototype budget

These are planning estimates, not verified supplier quotations.

| Component | Estimated cost |
|---|---:|
| MLX90614 sensor | €25–35 |
| Sensor breakout / carrier | €10–20 |
| ESP32 development board | €5–12 |
| Stepper motors and drivers | €20–35 |
| XY mechanical components | €30–70 |
| Power supply, wiring and mounting | €10–20 |
| **Estimated total** | **€100–192** |

A practical planning budget is approximately €105–200.

Reusing an existing 3D printer, CNC platform or linear positioning mechanism can significantly reduce the cost.

The budget excludes laboratory reference instruments and independent temperature calibration equipment.

---

# 6. Mechanical Scanning System

## 6.1 Basic configuration

Mount the IR sensor on an XY positioning mechanism above a fixed target.

The sensor should:

- Maintain a constant distance from the target.
- Maintain approximately normal incidence.
- Remain mechanically stable during measurements.
- Have a known position for every measurement.

A raster scan is recommended.

The measurement sequence is:

1. Position sensor.
2. Allow mechanical vibration to settle.
3. Acquire sensor data.
4. Record coordinates and timestamp.
5. Move to the next position.
6. Repeat until the scan area is covered.

## 6.2 Oversampling strategy

Start with a movement increment of:

\[
\Delta x,\Delta y\approx\frac{D_{\mathrm{FWHM}}}{4}
\]

where \(D_{\mathrm{FWHM}}\) is the experimentally measured full width at half maximum of the spatial sensitivity profile.

This is an initial sampling heuristic, not a guarantee of super-resolution.

The reconstruction grid can initially use a cell size of approximately:

\[
\Delta_{\mathrm{grid}}\approx
\frac{D_{\mathrm{FWHM}}}{3}
\]

The grid can subsequently be refined if the measurement system supports the additional spatial degrees of freedom.

The actual resolution must be established experimentally.

## 6.3 Position accuracy

Mechanical position errors introduce incorrect entries into the sensitivity matrix.

Relevant error sources include:

- Stepper motor backlash.
- Belt elasticity.
- Mechanical vibration.
- Guide misalignment.
- Frame deformation.
- Uncertain sensor-to-target distance.

The positioning system should be calibrated independently.

A useful initial engineering target is positioning uncertainty below 10% of the scan increment.

For a 2 mm scan increment, this corresponds to approximately 0.2 mm.

This is a design target, not a universal requirement.

---

# 7. Critical Experimental Requirement: PSF Calibration

PSF calibration is one of the most important parts of this project.

Manufacturer D:S ratios and nominal FOV specifications are insufficient for accurate inverse reconstruction.

## 7.1 Experimental method

Use a small, high-emissivity heated target against a cooler, uniform background.

Move the sensor across the target in small increments.

Record the raw sensor response at each position.

The resulting spatial response provides an experimental estimate of the sensor's Line Spread Function (LSF).

Repeat the measurement:

- Horizontally.
- Vertically.

If the response is approximately rotationally symmetric, a radial PSF model may be appropriate.

If it is not symmetric, use a two-dimensional PSF.

## 7.2 Recommended calibration target

For the initial experiment:

- Use a matte black, high-emissivity surface.
- Maintain a stable background temperature.
- Use a small heated region.
- Keep the sensor distance constant.
- Avoid reflections from nearby hot objects.

A knife-edge experiment is another option.

Scanning across a sharp thermal boundary produces an edge response. Differentiating this response provides an estimate of the corresponding line spread function.

## 7.3 Calibration limitations

The calibration should be repeated at the actual working distance.

Changing distance can change the spatial sensitivity profile.

Also, the measured PSF can depend on:

- Sensor variant.
- Target geometry.
- Sensor orientation.
- Optical housing.
- Target distance.
- Spectral response.

The experimentally calibrated PSF should therefore be treated as part of the measurement configuration, not as a universal sensor property.

---

# 8. Measurement Speed and Data Acquisition

An important practical limitation is the response time of inexpensive thermopile sensors.

For the MLX90614, measurement filtering and internal configuration influence the effective measurement rate.

Some variants and factory configurations have settling times on the order of hundreds of milliseconds.

The actual acquisition time must be measured for the selected sensor and configuration.

## 8.1 Example scan calculation

Assume:

- Target dimensions: 100 × 100 mm.
- Working distance: 100 mm.
- Nominal FOV: 5°.
- Nominal footprint: approximately 8.7 mm.
- Scan increment: 2 mm.

The number of measurement positions is approximately:

\[
N_x=N_y=51
\]

\[
M=51\times51=2601
\]

At 0.65 seconds per measurement:

\[
t=2601\times0.65
\]

\[
t\approx1691\text{ seconds}
\]

This corresponds to approximately 28 minutes.

This is an illustrative estimate. Actual scan time will depend on sensor filtering, communication, motion speed, settling time and averaging.

The initial project should focus on stationary thermal distributions.

---

# 9. Temperature Reconstruction and Emissivity

After estimating the radiance distribution, convert it into temperature.

For a calibrated narrow-band measurement system, solve:

\[
\hat q_j=
\varepsilon_jL_{\mathrm{band}}(T_j)
+
(1-\varepsilon_j)L_{\mathrm{band}}(T_{\mathrm{refl},j})
\]

for \(T_j\).

The simple fourth-root equation:

\[
T=
\left(
\frac{\hat q-(1-\varepsilon)L_{\mathrm{amb}}}
{\varepsilon\sigma}
\right)^{1/4}
\]

is only suitable under appropriate broadband-radiation assumptions.

It should not be used directly for an uncalibrated narrow-band thermopile measurement.

## 9.1 First-experiment restrictions

To reduce uncertainty:

- Use one surface material.
- Use approximately uniform emissivity.
- Prefer a matte, high-emissivity coating.
- Avoid polished metal.
- Control reflected radiation.
- Keep ambient conditions stable.

The first reconstruction should prioritize relative thermal distribution and hotspot localization.

Absolute temperature accuracy should be treated as a separate validation objective.

---

# 10. Experimental Development Plan

The project should be developed in stages.

Avoid building the complete XY scanner before proving that the sensor measurements contain useful spatial information.

## Phase 1 – Sensor characterization

**Objective:** Determine whether the sensor can detect changes in the spatial distribution of thermal radiation.

Tasks:

1. Obtain the selected MLX90614 variant.
2. Establish SMBus communication.
3. Read raw IR registers.
4. Record ambient temperature.
5. Measure a uniform heated target.
6. Repeat measurements to establish noise and repeatability.
7. Compare raw measurements with calculated object temperature.

Deliverables:

- Sensor communication software.
- Raw measurement dataset.
- Noise characterization.
- Initial sensor performance report.

Acceptance criterion:

The sensor must produce repeatable measurements with sufficient signal-to-noise ratio for subsequent PSF calibration.

## Phase 2 – One-dimensional scanning experiment

**Objective:** Prove that overlapping measurements contain recoverable spatial information.

Use a manually adjustable linear rail.

Tasks:

1. Mount the sensor at a fixed distance.
2. Prepare a small heated region.
3. Move the sensor across the target.
4. Record raw readings and positions.
5. Repeat the experiment.
6. Plot the measured spatial response.

Deliverables:

- One-dimensional measurement dataset.
- Measured Line Spread Function.
- Initial PSF estimate.

Acceptance criterion:

The measured response must change consistently with sensor position and be reproducible.

## Phase 3 – Forward model development

**Objective:** Construct a mathematical model of the measurement process.

Tasks:

1. Define the reconstruction grid.
2. Import the measured PSF.
3. Calculate the spatial footprint for each sensor position.
4. Construct the sensitivity matrix.
5. Simulate measurements from known thermal distributions.
6. Compare simulated and measured sensor responses.

Deliverables:

- Forward-model software.
- Sensitivity matrix generator.
- Synthetic measurement datasets.

Acceptance criterion:

The model should predict measurements of known test patterns within the experimentally established measurement uncertainty.

## Phase 4 – Initial inverse reconstruction

**Objective:** Demonstrate computational recovery of a spatial distribution.

Tasks:

1. Implement constrained least squares.
2. Add Tikhonov regularization.
3. Implement TV regularization.
4. Compare reconstruction results.
5. Test sensitivity to noise.
6. Investigate the influence of scan spacing.

Deliverables:

- Reconstruction software.
- Reconstructed thermal maps.
- Comparison of regularization methods.

Acceptance criterion:

The reconstructed distribution should improve hotspot localization compared with the individual footprint measurements and should remain consistent with the measured data.

## Phase 5 – Automated XY scanner

**Objective:** Automate data acquisition.

Tasks:

1. Build or adapt an XY positioning system.
2. Integrate the sensor and ESP32.
3. Calibrate positioning.
4. Implement raster scanning.
5. Synchronize measurements with position.
6. Save complete scan datasets.

Recommended data structure:

| Field | Description |
|---|---|
| Timestamp | Measurement time |
| X | Sensor X position |
| Y | Sensor Y position |
| Raw IR 1 | Raw infrared channel 1 |
| Raw IR 2 | Raw infrared channel 2, if available |
| Ambient temperature | Sensor ambient reading |
| Object temperature | Calculated sensor output |
| Configuration | Sensor settings and scan configuration |

Deliverables:

- Automated scanner.
- Measurement firmware.
- Position-synchronized datasets.

Acceptance criterion:

Repeated scans of a stationary target should produce consistent measurements and reconstructed distributions.

## Phase 6 – Experimental validation

**Objective:** Determine the actual spatial-resolution improvement.

Prepare a target containing two or more known heated regions.

Test different hotspot diameters and separations.

Compare:

1. Individual sensor measurements.
2. Reconstructed radiance distribution.
3. Independent reference temperature measurements.

Evaluate:

- Hotspot localization error.
- Temperature reconstruction error.
- Minimum resolvable separation.
- Repeatability.
- Sensitivity to measurement noise.
- Sensitivity to position uncertainty.
- Reconstruction stability.

Acceptance criterion:

The system must demonstrate a measurable improvement in spatial discrimination relative to individual measurements.

The improvement must be repeatable and supported by independent reference measurements.

---

# 11. Experimental Validation Methodology

A visually sharp thermal map is not sufficient evidence of improved spatial resolution.

The reconstructed output grid can be made arbitrarily fine, but this does not mean that the underlying information supports that resolution.

Validation must establish whether the recovered features correspond to real physical thermal features.

## 11.1 Recommended test patterns

Use three configurations.

**Test A – Single hotspot**

One heated region against a cooler background.

Purpose: evaluate PSF calibration and localization accuracy.

**Test B – Two hotspots**

Two heated regions separated by a controlled distance.

Purpose: establish the minimum resolvable separation.

**Test C – Multiple thermal regions**

Several heated areas with different sizes and temperatures.

Purpose: evaluate reconstruction stability and the influence of neighboring features.

## 11.2 Comparison with reference measurements

Use an independent calibrated reference where possible.

Suitable options include:

- Contact temperature sensors attached to the target.
- A calibrated thermal camera.
- A reference thermocouple array.

The reference measurement should not be used to generate the reconstruction itself.

## 11.3 Quantitative performance metrics

Temperature reconstruction error:

\[
RMSE=
\sqrt{
\frac{1}{N}
\sum_{j=1}^{N}
(\hat T_j-T_j)^2
}
\]

Hotspot localization error:

\[
E_{\mathrm{position}}=
\sqrt{
(x_{\mathrm{estimated}}-x_{\mathrm{reference}})^2+
(y_{\mathrm{estimated}}-y_{\mathrm{reference}})^2
}
\]

Additional metrics:

- Peak temperature error.
- Contrast recovery.
- Minimum resolvable hotspot separation.
- Repeatability across scans.
- Measurement-to-model residual.
- Effective spatial resolution.

The effective spatial resolution should be reported separately from the reconstruction pixel size.

---

# 12. Optional Enhancement: Multi-Distance Measurements

After the initial system works, investigate measurements at different sensor-to-target distances.

At larger distances, the footprint becomes wider.

At smaller distances, the footprint becomes narrower.

Combining different footprint sizes can provide additional measurement diversity.

However, this is not guaranteed to improve reconstruction.

The additional measurements must provide sufficiently independent information to improve the conditioning of the inverse problem.

For this reason, multi-distance scanning should be introduced only after the fixed-distance forward model has been validated.

---

# 13. Optional Enhancement: Non-Planar Surfaces

The initial project assumes a flat target.

For non-planar surfaces, the measurement footprint must be projected onto the actual surface geometry.

This requires:

- Surface geometry information.
- Accurate sensor position.
- Accurate sensor orientation.
- Ray-surface intersection calculations.
- Geometry-dependent sensitivity weights.

The inverse model can then be extended to non-planar surfaces.

However, the IR thermometer alone does not provide sufficient information to reconstruct unknown 3D geometry.

External geometric information is necessary.

---

# 14. Main Technical Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Incorrect PSF model | High reconstruction error | Experimental PSF calibration |
| Insufficient sensor SNR | Poor spatial recovery | Averaging and controlled thermal contrast |
| Mechanical positioning errors | Spatial artifacts | Position calibration and rigid mechanics |
| Low emissivity | Temperature errors | High-emissivity test surface |
| Reflected radiation | Incorrect temperature estimates | Controlled ambient environment |
| Sensor filtering | Slow acquisition | Optimize filtering and scan speed |
| Ill-conditioned inverse problem | Unstable reconstruction | Regularization and measurement diversity |
| Excessive reconstruction resolution | Artificial spatial detail | Independent resolution validation |
| Changing target temperature | Inconsistent measurements | Use stationary thermal test conditions |

---

# 15. Scientific Background and Related Work

The proposed methodology is related to several established research areas.

## 15.1 Thermal image deconvolution

Lai et al. (2018), *Thermal Image Enhancement through the Deconvolution Methods for Low-Cost Infrared Cameras*.

This work investigates PSF-based thermal image enhancement using deconvolution and Total Variation regularization.

It is relevant to the reconstruction and calibration methodology.

Reference:

https://pmc.ncbi.nlm.nih.gov/articles/PMC6287927/

## 15.2 Infrared single-pixel microscanning

Sun et al. (2015), *Infrared single-pixel imaging utilising microscanning*.

This research investigates spatial reconstruction using a single-element infrared detector and subpixel scanning.

It is particularly relevant to the central experimental concept.

Reference:

https://arxiv.org/abs/1511.02637

## 15.3 Passive radiometer resolution enhancement

Long et al. (2023), *Evaluating the effective resolution of enhanced resolution SMAP brightness temperature image products*.

This research demonstrates enhanced spatial reconstruction using overlapping radiometer measurements.

It provides useful theoretical background for the inverse problem.

Reference:

https://www.frontiersin.org/journals/remote-sensing/articles/10.3389/frsen.2023.1073765/full

Important distinction: a finer output grid does not necessarily correspond to equivalent physical resolution.

## 15.4 Geometry-aware thermopile measurements

The proposed geometry-dependent measurement model is also related to research on thermopile-array and stereo-vision fusion for small-object temperature measurement.

Such approaches demonstrate the importance of modeling the actual measurement footprint rather than relying exclusively on nominal spot-size specifications.

These methods are related but are not direct experimental validation of the proposed single-sensor scanning system.

---

# 16. Feasibility Assessment

The project is considered technically feasible as a low-cost experimental instrumentation project.

| Subsystem | Feasibility |
|---|---|
| Low-cost IR measurement | High |
| Digital raw-data acquisition | High |
| XY positioning | High |
| Sensitivity matrix generation | High |
| PSF calibration | Moderate |
| Regularized reconstruction | High |
| Accurate sub-spot recovery | Challenging |
| Absolute temperature accuracy | Moderate to challenging |
| Dynamic thermal reconstruction | Low for the initial hardware |
| Non-planar reconstruction | Possible with external geometry |

## 16.1 Realistic initial expectations

The first implementation should aim to:

- Produce a spatially resolved 2D radiance map.
- Detect and localize thermal hotspots.
- Demonstrate improved spatial discrimination.
- Compare different reconstruction algorithms.
- Quantify the influence of measurement overlap.
- Establish experimentally achievable resolution.

It should not initially claim:

- Arbitrary sub-spot resolution.
- Metrology-grade temperature accuracy.
- Real-time thermal imaging.
- Reliable reconstruction of unknown 3D geometry.

---

# 17. Recommended Minimum Viable Prototype

The recommended first implementation is deliberately simple.

**Configuration:**

- One MLX90614 narrow-FOV thermopile sensor.
- Manual linear positioning rail.
- Fixed sensor-to-target distance.
- Flat, matte black heated target.
- ESP32 or PC-based sensor acquisition.
- Python-based PSF calibration.
- Python-based inverse reconstruction.

The first experiment should be one-dimensional.

The objective is to demonstrate that a single-point sensor can distinguish the presence and position of a small heated feature by combining multiple overlapping measurements.

Only after this is demonstrated should the project proceed to automated XY scanning.

This approach minimizes hardware expenditure and isolates the fundamental scientific question.

---

# 18. Final Project Objective and Success Criteria

The final experimental objective is:

**To develop and experimentally validate a low-cost spatial thermal reconstruction system using a single-point infrared thermometer, controlled mechanical scanning, calibrated optical sensitivity modeling and regularized inverse reconstruction.**

The principal research question is whether overlapping measurements from a single thermopile detector contain sufficient independent spatial information to reconstruct thermal features smaller than the nominal measurement footprint.

The project will be considered successful if it demonstrates:

1. Repeatable raw IR measurements.
2. An experimentally calibrated spatial sensitivity function.
3. A forward model that predicts actual sensor measurements.
4. Stable regularized spatial reconstruction.
5. Improved hotspot localization or separation compared with individual sensor measurements.
6. Quantified spatial resolution and temperature reconstruction errors.
7. A reproducible experimental procedure.

The most important result is not the appearance of the reconstructed thermal map.

It is the experimentally demonstrated ability to recover real spatial thermal information that was not directly distinguishable in the original individual measurements.

---

# 19. Initial Experimental Checklist

## Hardware

- [ ] Select the exact MLX90614 variant and FOV.
- [ ] Obtain sensor and breakout board.
- [ ] Establish raw IR register access.
- [ ] Prepare a stable heated test target.
- [ ] Obtain a linear positioning mechanism.
- [ ] Prepare a high-emissivity target surface.

## Sensor characterization

- [ ] Measure uniform-target repeatability.
- [ ] Determine raw-data noise.
- [ ] Test sensor filtering configurations.
- [ ] Establish measurement settling time.
- [ ] Compare raw signal and calculated temperature.

## Calibration

- [ ] Measure the spatial sensitivity profile.
- [ ] Perform horizontal and vertical scans.
- [ ] Estimate FWHM.
- [ ] Construct the initial PSF.
- [ ] Repeat calibration at the intended working distance.

## Software

- [ ] Implement measurement acquisition.
- [ ] Record coordinates and timestamps.
- [ ] Generate the sensitivity matrix.
- [ ] Implement forward simulation.
- [ ] Implement non-negative Tikhonov reconstruction.
- [ ] Implement TV reconstruction.
- [ ] Compare simulated and measured datasets.

## Validation

- [ ] Test a single hotspot.
- [ ] Test two separated hotspots.
- [ ] Compare reconstruction with independent reference measurements.
- [ ] Calculate localization error.
- [ ] Calculate temperature RMSE.
- [ ] Determine experimentally achievable spatial resolution.

---

**Project recommendation:** Proceed with the one-dimensional proof of concept before purchasing or constructing a complete XY scanning system. The central uncertainty is the recoverable spatial information in the thermopile measurement, not the availability of inexpensive motion hardware or reconstruction software.
