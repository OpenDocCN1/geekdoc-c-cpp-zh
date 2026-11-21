![](bbox=[0.26, 0.11, 0.69, 0.34])

FIGURE 11.15 Average execution time (bars) for the calculation of a 100-frame full-HD resolution sequence, for a variety of thread configurations. The line and number labels represent the time as a percentage of the execution time achieved by the GPU alone.

Our program was tested on a Linux platform, equipped with an AMD Ryzen 3900X 12-core, 24-thread CPU and an RTX 2060 Super GPU card. Fig. 11.15 illustrates the average timing results over 10 runs for the generation of 100 frames at HD resolution (1920 × 1080). The starting frame was set to a maximum iteration limit of 100, and the ending frame was set to a maximum iteration limit of 10,000.

Fig. 11.15 clearly illustrates that the utilized CPU and GPU are roughly on par for the problem at hand. So it comes to no surprise that combining both of them cuts in half the execution time that either of them can achieve.

In conclusion, the above configuration for the hybrid computation of the Mandelbrot set is one of many possible designs. For example, the task queue/tuple space can be active and not passive, i.e., it could detect/pick the tasks appropriate for a type of machine and “push” them along, in contrast to the “pull” setup described above. Although our design is not a tuple space approach, it does illustrate the potential of this paradigm and it can hopefully spark ideas about improved hybrid/heterogeneous computation designs.

Additionally, several improvements could be incorporated into this initial approach. For example, preallocation and explicit memory management of the MandelRegion objects would eliminate much of the host-memory allocation overhead. However, this and other potential improvements just go beyond the scope of the application at hand, which was meant as a concept illustration tool.