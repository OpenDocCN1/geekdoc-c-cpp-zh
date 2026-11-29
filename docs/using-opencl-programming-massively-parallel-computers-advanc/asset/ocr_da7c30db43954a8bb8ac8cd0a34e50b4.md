![](bbox=[0.27, 0.07, 0.73, 0.27])

![](bbox=[0.13, 0.29, 0.87, 0.67])

number presents a good estimate of how much bandwidth is wasted by suboptimal coalescing of memory accesses. In the presented figure, the theoretical bandwidth is not reached, so the kernel `matrix_mul` can be suspected to be ineffectively written. This tool is very simple, but it can be the first choice for finding some efficiency problems. This is the reason for mentioning it here.

# 3.3.6. Effective Use of Memories – Memory Access Patterns

OpenCL portability is very convenient, but to achieve maximal performance, one has to analyze the hardware on which the application will be executed. For a CPU device, it is relatively simple. In most cases, the OpenCL program that will run on a CPU can be written by removing the outer loops – every kernel that was presented