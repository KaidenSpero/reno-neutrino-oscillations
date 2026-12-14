# Measuring θ₁₃ and Δm² from RENO reactor antineutrino data

Electron antineutrinos from the reactors at the Hanbit nuclear power plant in Korea partly change flavour before they reach RENO's far detector. I fit a two-flavour oscillation model to RENO's published far-detector spectrum and recover both oscillation parameters.

![RENO data with the best-fit survival probability, and the allowed region in sin²2θ₁₃ and Δm²](figures/reno_fit.png)

## Result

| | sin²2θ₁₃ | Δm² (10⁻³ eV²) |
| --- | --- | --- |
| This analysis | 0.092 ± 0.005 | 2.70 ± 0.13 |
| RENO 2018 (stat. only) | 0.0896 ± 0.0048 | 2.68 ± 0.12 |

The step that makes this work is converting the detector's prompt energy to the true antineutrino energy (E_ν ≈ E_prompt + 0.784 MeV for inverse beta decay). Without it, the fitted model misses the low-energy bins and χ² is 64.8 for 25 degrees of freedom; with it, χ² falls to 10.6 and Δm² can be measured from the data.

## How the notebook is laid out

- **Building the model:** the survival probability, its limits, and how Δm² moves the dips while sin²2θ sets their depth
- **The data:** importing and plotting RENO's far-detector spectrum, and a by-eye estimate of the amplitude
- **A χ² fit of the amplitude:** gives sin²2θ₁₃ = 0.087 ± 0.004, with the uncertainty from the Δχ² = 1 crossings
- **Going further:**
  - The poor fit at low energy comes from using prompt energy as neutrino energy
  - Correcting it brings χ² from 64.8 down to 10.6
  - A two-parameter fit with 68% and 95% contours then measures Δm² too
- **Limitations:** a single effective baseline, bin-centre evaluation, and no energy resolution or systematic uncertainties

## Run it

```bash
pip install -r requirements.txt
jupyter notebook reno_oscillation_fit.ipynb
```


## Data

`data/reno_far_spectrum.dat` is the far-detector spectrum from Figure 2 of G. Bak *et al.* (RENO Collaboration), "Measurement of Reactor Antineutrino Oscillation Amplitude and Frequency at RENO", *Phys. Rev. Lett.* **121**, 201801 (2018).

## About

I'm Kaiden Spero, a physics student at the University of Glasgow. This project started as a data-analysis exercise in autumn 2026. I've since extended it to correct the energy scale and fit the mass splitting.
