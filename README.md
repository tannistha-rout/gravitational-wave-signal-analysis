# Gravitational Wave Signal Analysis
### A Computational Study of Binary Black Hole Inspirals

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy" />
  <img src="https://img.shields.io/badge/SciPy-Numerical%20Methods-8CAAE6?logo=scipy" />
  <img src="https://img.shields.io/badge/Matplotlib-Visualisation-orange?logo=plotly" />
  <img src="https://img.shields.io/badge/Status-Version%201.1-success" />
</p>

## 1. The Idea

What can the gravitational-wave signal from two merging black holes tell us about their motion?

When two compact objects orbit one another, they lose orbital energy through gravitational-wave emission. As the binary inspirals, its orbital separation decreases, while the gravitational-wave frequency and amplitude increase.

This characteristic signal is known as a **chirp**.

This project develops a numerical model of the inspiral phase of a binary black-hole system. Starting from the physical parameters of the binary, the simulation calculates its frequency evolution, constructs a time-domain gravitational-wave waveform, introduces simulated noise and examines the resulting signal using Fourier analysis.

The aim is to connect the underlying physics of compact binary systems with computational methods used in gravitational-wave signal analysis.

## 2. Physical Model

The simulation considers a binary black-hole system with component masses.

| Parameter | Value |
|---|---:|
| Mass of primary black hole | 50 M☉ |
| Mass of secondary black hole | 30 M☉ |
| Total mass | 80 M☉ |
| Chirp mass | Approximately 33.5 M☉ |

### 2.1 Chirp Mass

The chirp mass is defined as

$$
\mathcal{M} =
\frac{(m_1m_2)^{3/5}}
{(m_1+m_2)^{1/5}}
$$

It is a particularly important parameter because it determines the leading-order evolution of the gravitational-wave frequency.

### 2.2 Frequency Evolution

The leading-order frequency evolution is described by the quadrupole chirp equation:

$$
\frac{df}{dt} =
\frac{96}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}}{c^3}\right)^{5/3}
f^{11/3}
$$

where:

- $f$ is the gravitational-wave frequency.
- $G$ is the gravitational constant.
- $c$ is the speed of light.
- $\mathcal{M}$ is the chirp mass.

The equation describes the increasing frequency of the gravitational-wave signal as the binary inspirals.

### 2.3 Waveform Construction

The time-domain waveform is represented as

$$
h(t)=h_0(t)\cos[\phi(t)]
$$

where $h_0(t)$ is the time-dependent amplitude and $\phi(t)$ is the accumulated phase.

The waveform is constructed numerically using the calculated frequency and amplitude evolution.

## 3. Results and Visualisation

The following figures are generated directly from the simulation.

### 3.1 Simulated Gravitational-Wave Inspiral

![Simulated gravitational-wave waveform](waveform.png)

The waveform displays the characteristic oscillatory behaviour of an inspiralling binary. Its amplitude increases as the system evolves.

### 3.2 Clean and Noisy Signal Comparison

![Clean and noisy gravitational-wave signals](clean_noisy_comparison.png)

Simulated Gaussian noise is added to the clean waveform. The comparison illustrates how noise affects the appearance of a gravitational-wave signal in the time domain.

### 3.3 Frequency-Domain Analysis

![Frequency spectrum](frequency_spectrum.png)

The Fast Fourier Transform (FFT) is used to examine the frequency-domain representation of the simulated signal.

### 3.4 Amplitude Evolution

![Gravitational-wave amplitude evolution](amplitude_vs_time.png)

The amplitude increases throughout the simulated inspiral, consistent with the expected qualitative behaviour of a binary system approaching coalescence.

### 3.5 Frequency and Orbital Separation

![Frequency versus orbital separation](frequency_separation.png)

The plot illustrates the inverse relationship between orbital separation and gravitational-wave frequency: a smaller orbital separation corresponds to a higher frequency.

## 4. Signal and Noise Analysis

To investigate the effect of noise, Gaussian noise is introduced into the simulated gravitational-wave signal.

The signal and noise are characterised using their root-mean-square (RMS) values.

| Quantity | Simulated value |
|---|---:|
| Signal RMS | \(3.1098 \times 10^{-22}\) |
| Noise RMS | \(3.1589 \times 10^{-22}\) |
| Estimated RMS ratio | 0.9844 |

The estimated ratio is calculated as

$$
\mathrm{SNR}_{\mathrm{RMS}} =
\frac{\mathrm{RMS}_{\mathrm{signal}}}
{\mathrm{RMS}_{\mathrm{noise}}}
$$

This is a simplified time-domain RMS ratio, rather than the matched-filter signal-to-noise ratio used in gravitational-wave detection pipelines.

## 5. How the Simulation Works

The computational workflow follows these stages:

1. Define the physical constants and binary parameters.
2. Calculate the total mass, reduced mass and chirp mass.
3. Determine the initial gravitational-wave frequency.
4. Numerically solve the frequency evolution equation.
5. Calculate the gravitational-wave amplitude.
6. Construct the time-domain waveform.
7. Introduce simulated Gaussian white noise.
8. Apply the Fast Fourier Transform to examine the frequency spectrum.
9. Estimate the signal-to-noise ratio using RMS values.
10. Visualise and interpret the results.

## 6. Computational Tools

| Tool | Application |
|---|---|
| Python | Main programming language |
| NumPy | Numerical calculations and array operations |
| SciPy | Numerical methods and signal processing |
| Matplotlib | Scientific visualisation |
| Jupyter Notebook | Interactive computational environment |

## 7. Run the Project

Clone the repository:

```bash
git clone https://github.com/tannistha-rout/gravitational-wave-signal-analysis.git
cd gravitational-wave-signal-analysis
```

Install the required libraries:

```bash
pip install numpy scipy matplotlib jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `gravitational_wave_simulation.ipynb` and run the notebook cells sequentially.

## 8. Limitations

This project is an introductory computational model of the binary inspiral phase.

The current implementation:

- Uses Newtonian orbital dynamics and the leading-order quadrupole approximation.
- Does not model the merger and ringdown phases.
- Does not include higher-order post-Newtonian corrections.
- Uses simulated Gaussian white noise rather than realistic detector noise.
- Estimates the signal-to-noise ratio using a simplified RMS approach rather than matched filtering.

These assumptions define the scope of the present model and provide opportunities for further development.

## 9. Future Directions

Possible extensions include:

- Incorporating higher-order post-Newtonian corrections.
- Implementing matched filtering.
- Introducing realistic detector noise through a frequency-dependent power spectral density.
- Comparing simulated waveforms with publicly available gravitational-wave observations.
- Exploring parameter estimation techniques.

## 10. References

1. Sathyaprakash, B. S. and Schutz, B. F. (2009). *Physics, Astrophysics and Cosmology with Gravitational Waves*. Living Reviews in Relativity.
2. Maggiore, M. *Gravitational Waves, Volume 1: Theory and Experiments*. Oxford University Press.
3. Schutz, B. F. *A First Course in General Relativity*. Cambridge University Press.
4. [NumPy Documentation](https://numpy.org/doc/)
5. [SciPy Documentation](https://docs.scipy.org/doc/)
6. [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)

---

## About the Author

**Tannistha Rout**

Integrated MSc Physics Student, National Institute of Science Education and Research (NISER), Bhubaneswar.

This project was developed as an independent computational study to explore the physics of gravitational-wave generation and the numerical analysis of inspiralling binary systems.

**Project Status:** Version 1.1 — Initial documentation and computation.
