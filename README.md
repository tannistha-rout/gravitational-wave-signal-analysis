# Gravitational Wave Signal Analysis: A Computational Study of Binary Inspirals

## Overview

This project presents a simplified computational study of gravitational waves emitted by a binary black-hole system during the inspiral phase.

The primary objective is to understand how the orbital evolution of a compact binary system leads to an increasing gravitational-wave frequency and amplitude, and how the resulting signal can be studied using numerical and signal-processing techniques.

## Objectives

- Study the physical parameters of a binary black-hole system.
- Understand the relationship between orbital frequency and gravitational-wave frequency.
- Numerically simulate the frequency evolution during inspiral.
- Calculate the gravitational-wave amplitude.
- Generate a time-domain gravitational-wave waveform.
- Introduce simulated Gaussian noise.
- Analyse the frequency spectrum using the Fast Fourier Transform (FFT).
- Estimate the signal-to-noise ratio using a simplified time-domain approach.

## Physical Model

The simulation uses a binary system with component masses:

- \(m_1 = 50 M_\odot\)
- \(m_2 = 30 M_\odot\)

The gravitational-wave frequency evolution is modelled using the leading-order chirp equation:

\[
\frac{df}{dt} =
\frac{96}{5}\pi^{8/3}
\left(\frac{G\mathcal{M}}{c^3}\right)^{5/3}
f^{11/3}
\]

where \(\mathcal{M}\) is the chirp mass of the binary.

The waveform is constructed using a time-dependent amplitude and phase:

\[
h(t)=h_0(t)\cos(\phi(t))
\]

## Computational Tools

- Python
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook

## Methodology

1. Define the physical constants and binary parameters.
2. Calculate the total mass, reduced mass and chirp mass.
3. Derive the initial gravitational-wave frequency.
4. Numerically solve the frequency evolution equation.
5. Calculate the gravitational-wave amplitude.
6. Construct the time-domain waveform.
7. Add simulated Gaussian white noise.
8. Apply the Fast Fourier Transform to study the frequency spectrum.
9. Calculate a simplified time-domain signal-to-noise ratio.
10. Visualise and interpret the results.

## Limitations

This is a simplified inspiral model based on Newtonian orbital dynamics and the leading-order quadrupole approximation. It does not include the merger and ringdown phases or higher-order relativistic corrections.

The noise model uses simulated Gaussian white noise rather than realistic detector noise. The SNR calculation is a simplified time-domain estimate and does not implement matched filtering.

## Future Improvements

- Incorporate post-Newtonian corrections.
- Implement matched filtering.
- Introduce realistic detector noise using a frequency-dependent power spectral density.
- Compare simulated signals with publicly available gravitational-wave observations.

## References

1. Schutz, B. F., *A First Course in General Relativity*, Cambridge University Press.
2. Sathyaprakash, B. S. and Schutz, B. F. (2009), *Physics, Astrophysics and Cosmology with Gravitational Waves*, Living Reviews in Relativity.
3. Maggiore, M., *Gravitational Waves, Volume 1: Theory and Experiments*, Oxford University Press.
4. [NumPy Documentation](https://numpy.org/doc/)
5. [SciPy Documentation](https://docs.scipy.org/doc/scipy/)
6. [Matplotlib Documentation](https://matplotlib.org/stable/)

---

**Project Status:** Version 1.0 — Initial computational model completed.
