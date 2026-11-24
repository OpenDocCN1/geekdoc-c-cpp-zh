![](bbox=[0.11, 0.08, 0.89, 0.3])

Figure 14.1 (a) Noisy signal, NS(t) = noise + 0.5sin(2π(60t)) + 1 sin(2π(120t)) + 2sin(2π(30t)). (b) The amplitude spectrum |NS(f)|. You can read off the amplitudes and frequencies. Increase the number of sampling points, Ns, in the program to increase accuracy.

Example 14.1.1. A common use of Fourier transforms is to find the frequency components of a signal buried in a noisy time domain signal. Consider data sampled at 800Hz. Take a signal containing a 60Hz sinusoid of amplitude 0.5, a 120Hz sinusoid of amplitude 1, and a 30Hz sinusoid of amplitude 2. Corrupt it with some zero-mean random noise. Use Python to plot a graph of the signal and write a program that plots an amplitude spectrum for the signal.

Solution. Figure 14.1(a) shows the sum of three sinusoids corrupted with zero-mean random noise, NS(t) say, and Figure 14.1(b) displays the amplitude spectrum of NS(t). The program for plotting the figures is listed in Program.14a.py.

```
# Program_14a.py: Fast Fourier transform of a noisy signal.
import numpy as np
import matplotlib.pyplot as plt
from scipy.fftpack import fft
Ns = 1000    # Number of sampling points
Fs = 800     # Sampling frequency
T = 1/Fs     # Sampling time
t = np.linspace(0, Ns*T, Ns)
amp1, amp2, amp3 = 0.5 , 1 , 2
freq1, freq2 , freq3 = 60 , 120 , 30
# Sum a 30Hz, 60Hz and 120 Hz sinusoid
x = amp1 * np.sin(2*np.pi * freq1*t) + amp2*np.sin(2*np.pi * freq2*t) \
    +amp3 * np.sin(2*np.pi * freq3*t)
NS = x + 0.5*np.random.randn(Ns)    # Add noise.
fig1 = plt.figure()
plt.plot(t, NS)
plt.xlabel("Time (ms)", fontsize=15)
plt.ylabel("NS(t)", fontsize=15)
```