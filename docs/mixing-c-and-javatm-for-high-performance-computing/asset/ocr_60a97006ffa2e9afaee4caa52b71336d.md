and queue the kernel chain for each iteration of the test. It shows that it takes about 2 µs more for Java than for C to set up and enqueue each kernel. Since the Java OpenCL code must invoke the native/C underpinning, these 2 µs are the overhead of the JavaCL library tier and its callout overhead.

This is the final comparison. For this Linux kernel, on this hardware, and with this GPU one would be limited to approximately 105,000 kernel enqueues per second from C. With Java, one would be limited to approximately 87,000 kernel enqueues per second. Only hundreds of kernel enqueues per second are required for many types of problems.

# Enqueue Time

![](bbox=[0.175, 0.275, 0.87, 0.6])

Figure 5-3. Enqueue Time Using JavaCL