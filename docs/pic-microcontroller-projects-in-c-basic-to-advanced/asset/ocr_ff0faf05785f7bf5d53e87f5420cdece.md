![](bbox=[0.26, 0.08, 0.78, 0.26])

# Cooperative Scheduling

This is perhaps the simplest algorithm (Figure 7.150) where tasks voluntarily give up the central processing unit (CPU) usage when they have nothing useful to do, or when they are waiting for some resources to become available (e.g. a key to be pressed and a timer to expire). This algorithm has the disadvantage that certain tasks can use excessive CPU times, and thus will not allow some other important tasks to run when needed. Cooperative scheduling is used in simple multitasking systems with no time critical applications. A variation of the pure cooperative scheduling is to prioritize the tasks and run the highest priority computable task when the CPU becomes available. As we shall see in an example project later, cooperative scheduling can easily be implemented in microcontrollers using the switch statement.

# Round-robin Scheduling

Round-robin scheduling (Figure 7.151) allocates each task an equal share of the CPU time. In its simplest form, tasks are in a circular queue and when a task's allocated CPU time

![](bbox=[0.26, 0.7, 0.78, 0.92])