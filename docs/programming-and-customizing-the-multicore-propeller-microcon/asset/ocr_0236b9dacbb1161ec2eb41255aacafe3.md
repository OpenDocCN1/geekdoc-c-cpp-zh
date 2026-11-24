# Multicore Defined

A multicore processor is a system composed of two or more independent CPUs, usually in the same die, that achieves multiprocessing in a single physical package (see Fig. 1-1). Put simply, a multicore chip can do many things simultaneously!

# MULTIPROCESSING VERSUS MULTITASKING

Are you thinking “multitasking?” For computers, multitasking is a method of sharing a single CPU for multiple, possibly unrelated tasks. A single-core device that is multitasking fast enough gives the illusion of things happening at once.
A multicore device, however, achieves true multiprocessing: performing multiple tasks simultaneously. In comparison, a multicore device can run at a slower speed, consume less power, and achieve better results than a fast-running single-core device can.
In this book we will usually refer to “tasks,” “functions,” and “processes” in the context of multiprocessing, rather than multitasking.

It may seem quite daunting to get multiple processors all working together in a single, coherent application. In fact, once upon a time the task was notably treacherous since it was unclear exactly how to apply multicore technology. Many complex systems were devised that either stripped developers of power or burdened them with unruly multithread obstacles.

![](bbox=[0.15, 0.58, 0.58, 0.9])

Figure 1-1 Close-up of multicore Propeller chip silicon.