The buffers between the front-end and back-end help to mitigate against delays known as *stalls*. As long as micro-operations are stored in the buffer, even if there is a stall in the front-end, the back-end can still be fed micro-operations from the buffer. This reduces the chance of a front-end stall causing a back-end stall. In fact, many buffers throughout the CPU are not shown in Figure 12-13.

# Categories of Execution Behavior

As mentioned previously (in the section “What Causes A High CPI?”), a program’s cycles can be split between cycles where something useful is done and cycles where nothing useful is done. The different cycle categories are caused by how the code is executing on the CPU. The categories of execution can be split into the following four types, all of which can indicate that there are tuning optimizations to be had:

+   - Retirement-dominated execution
+   - Front-end-bound execution
+   - Back-end-bound execution
+   - Cancellation-dominated execution

In each of the following diagrams (Figures 12-14 to 12-17), the flow of instructions through the CPU is shown by the arrow. The thickness of the arrow represents the volume of throughput. Some of the blocks within the diagrams are shaded, which represents a lot of activity (or bottlenecks), whereas others have no shading, which indicates that the blocks are doing very little.

Your program could display all these characteristics in different parts of the program, or it could be dominated by one particular type of behavior.

# Retirement-Dominated Execution

In retirement-dominated execution, all the different stages of the CPU are working efficiently with no significant stalls (see Figure 12-14). Typically, the CPI will be low (less than, say, 0.4), and the percentage of CPU utilization will be approaching 100 percent. The main opportunity for optimization is in reducing the amount of code that needs to be executed.

![](bbox=[0.078, 0.683, 0.735, 0.812])

# Front-End-Bound Execution

As shown in Figure 12-15, front-end-bound code does not provide enough micro-operations to the back-end. Front-end problems are usually caused by:

+   - Delays in fetching code — for example, due to instruction cache misses
+   - Time taken to decode instructions