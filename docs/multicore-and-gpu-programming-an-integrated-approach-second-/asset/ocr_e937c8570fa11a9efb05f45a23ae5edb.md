![](bbox=[0.27, 0.11, 0.67, 0.34])

FIGURE 1.17 Efficiency curves for different values of $\alpha$ as predicted by Gustafson-Barsis' law.

+   - What is its total memory capacity?
+   - What kind of software tools can be used to program it?

+   2. How many cores are inside the top GPU offerings from NVidia and AMD? What is the GFlop rating of these chips?

+   3. The performance of the most powerful supercomputers in the world is usually reported as two numbers, Rpeak and Rmax, both in TFlops (tera floating point operations per second). Why is this done? What are the factors reducing performance from Rpeak to Rmax? Would it be possible to ever achieve Rpeak?

+   4. A sequential application with a 20% part that must be executed sequentially is required to be accelerated threefold. How many CPUs are required for this task? If the required speedup factor was 5, what would be the number of CPUs required?

+   5. A parallel application running on five identical machines has a 10% sequential part. What is the speedup relative to a sequential execution on one of the machines? If we would like to double that speedup, how many CPUs would be required?

+   6. An application with a 5% non-parallelizable part is to be modified for parallel execution. Currently on the market there are two parallel machines available: machine X with four CPUs, each CPU capable of executing the application in 1 hour on its own, and machine Y with 16 CPUs, with each CPU capable of executing the application in 2 hours on its own. Which is the machine you should buy if the minimum execution time is required?

+   7. Create a simple sorting application that uses the mergesort algorithm to sort a large collection (e.g., 10^3) of 32-bit integers. The input data and output results should be stored in files, and the I/O operations should be considered a sequential part of the application. Mergesort is an algorithm that is considered appropriate