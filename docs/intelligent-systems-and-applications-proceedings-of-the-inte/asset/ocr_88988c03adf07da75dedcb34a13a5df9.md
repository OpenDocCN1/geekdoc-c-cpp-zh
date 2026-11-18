![](bbox=[0.26, 0.08, 0.74, 0.3])

Fig. 4. Radix-4 64-Point Butterfly

![](bbox=[0.25, 0.35, 0.75, 0.46])

Fig. 5. 64-Point Architecture

![](bbox=[0.2, 0.52, 0.8, 0.7])

Fig. 6. Twiddle Factor Computational Circuit

# ## 3.2 Reconfigurable System and Model Design

FFT computation follow radix algorithm. Radix-2 can compute FFT point multiple of 2, and Radix-4 can compute FFT point multiple of 4. Mix radix is more flexible than single radix, so, if there is a requirement for computing 128-Point, it must use Radix-2 and Radix-4 at the same time. This work design 64-Point to 512-Point FFT circuits with FPGA reconfigurable. Fig. 7 shows the FFT architecture of this work