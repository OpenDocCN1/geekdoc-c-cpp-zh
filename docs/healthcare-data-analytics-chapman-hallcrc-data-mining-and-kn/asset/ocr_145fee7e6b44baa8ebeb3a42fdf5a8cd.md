![](bbox=[0.145, 0.055, 0.855, 0.445])

FIGURE 5.24: Typical processing pipeline for rs-fMRI processing.

# 5.6.1 Preprocessing of rs-fMRI

The overall processing pipeline for rs-fMRI analysis is shown in Figure 5.24. Each step in the preprocessing and the analysis stage will be discussed in subsequent subsections.

# 5.6.1.1 Slice Acquisition Time Correction

In rs-fMRI, a series of whole-brain 3D images are obtained over a period of 5 to 15 minutes, with each 3D brain image acquired with an approximate duration of 2 seconds. Each 3D brain image in turn is acquired as a stack of 2D images, i.e., the 3D image is not acquired in one instant but slice by slice over 2 seconds. Depending on the order of slices during acquisition, each slice will have a time shift relative to the other slices. This lag can be compensated by shifting the time courses by the difference in acquisition times with respect to a reference slice as shown in Figure 5.25. A fast implementation of shift in time domain is achieved by multiplication in the Fourier domain. A shift of \(\delta\) in a signal x is achieved by transforming the signal to the Fourier domain, multiplying with a constant \(e^{-j\omega\delta}\) and transforming it back to the time domain.

\(x(n - \delta) = F^{-1}\{X(\omega)e^{-j\omega\delta}\}\) (5.55)

Boundary effects are minimized by making the signal circular by adding a linear trend of length \((2^M - N)\) from the initial to the final sample, where M is the n-point FFT used.

# 5.6.1.2 Motion Correction

Since the acquisition of multiple 3D images occurs over several minutes, the participant in the scanner is likely to move, introducing motion artifacts. Submillimeter motion can have profound