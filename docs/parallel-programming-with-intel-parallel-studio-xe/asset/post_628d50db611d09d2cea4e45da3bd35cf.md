
## Nine Tips to Parallel-Programming Heaven

### WHAT'S IN THIS CHAPTER?

- Improving the application heuristics
- Doing an architectural analysis
- Adding parallelism

This chapter is like a TV program with three interweaving plots running in parallel. It includes the following:

- A set of tips on how to write successful parallel programs, based on an interview with Dr. Yann Golanski of York.
- A description of Dr. Golanski's n-bodies research project looking at star formation.
- A set of hands-on exercises. Note that the code is not the same code that Dr. Golanski used, but it is written to show some of the key elements of his work.

### THE CHALLENGE: SIMULATING STAR FORMATION

The original research project investigated how adding coolants to the interstellar medium (ISM) could induce the medium to collapse and thus increase the likelihood of star formation. The problem is a classic n-bodies simulation problem, where calculations are made on how particles interact with each other. As new particles are added to the model, the number of calculations required increases by N², where N is the number of particles in the model. Because of this N² relationship, the number of calculations that have to be performed on any decent-size model expands to an almost unmanageable figure.

Using brute force to calculate how the particles interact with each other is practical for small numbers of particles, but for a large collection of particles the time needed to perform all the calculations becomes too long to be useful. Dr. Golanski puts it like this:

> The simulation works fine for 12 particles; it even works fine for 100 particles.
> If you try to use 1,000 particles, it takes ages; if you try to use 10,000 particles,
> forget it! If you try to use 100K or one million particles, then that's just a joke.

You can employ the following strategies to overcome the “order-of-magnitude” problem:

- 1. Modify the algorithm of the n-bodies calculation so that the number of calculations required becomes an N-log-N relationship rather than N².
- 2. Use VTune Amplifier XE to analyze the code for bottlenecks.
- 3. Use VTune Amplifier XE to find hotspots in the code, and then parallelize them to take advantage of multi-core workstations.

The simulation code was written in C and based on the Barnes-Hut force calculation, where the whole environment to be simulated is split into a hierarchical set of boxes or cubes.

In the original research project, the development of the code was initially done on a single-core machine, the program being written in a single thread. After the model was sufficiently developed, the code was migrated to an 8-core workstation and the code was parallelized. The final step in the development was to enable the application to work on a cluster of machines. Synchronous process communication between the different nodes on the cluster handled the Message Passing Interface APIs.

### The Formation of Stars

It is thought that stars are formed from the interstellar medium (ISM), an area that is populated with particles of predominantly hydrogen and helium. Within the ISM are dense clouds. These clouds are normally in equilibrium, but can be triggered by various events to collapse.

In the research work done by Dr. Golanski, the model simulates the collapse of the ISM by seeding it with coolants from a supernova – the coolants being atoms and molecules other than hydrogen (H) and helium (He), notably gaseous water (H₂O), carbon monoxide (CO), molecular oxygen (O₂), and atomic carbon (C).

The collapsing cloud, known as a protostellar cloud, continues to collapse until equilibrium is reached. Further contraction and fusion of the protostellar cloud takes place, resulting in the eventual formation of a star. Figure 14-1 shows a picture of an interstellar cloud taken from the Hubble telescope.

![](img/95510668a15e5b51abb9eb70491c7c24_431_0.png)

FIGURE 14-1: A cloud of cold interstellar gas PHOTO CREDIT: NASA, ESA, and M. Livio and the Hubble 20th Anniversary Team (STScI)

### THE HANDS-ON ACTIVITIES

The n-bodies project contains the following files:

- main.cpp and main.h — Contain the top-level function main() that drives the simulation.
- hash.cpp and hash.h — Contain the hashed octree simulation code.
- n-bodies.cpp and n-bodies.h — Contain the code to initialize the array of body particles and to perform a serial simulation.
- octree.cpp and octree.h — Contain the octree simulation code.
- Makefile — Used to build the application. There are seven targets, 14-1 to 14-7, which correspond to the seven hands-on activities.
- print.cpp and print.h — Used to print position of bodies (only for debugging purposes).

The Makefile is used to build the n-bodies project, which you can use in either Windows or Linux. Following are the different targets that are used for each of the hands-on activities. Notice that Step 6 uses the Debug build — to give maximum amount of information when tracking down data races. In each of the steps, all the required code changes are already included in the sources and are controlled by a series of #defines.

- 14-1 — Serial version of n-bodies application, built with optimization enabled. Use it to perform a Hotspot analysis with Amplifier XE.
- 14-2 — Uses octree heuristic.
- 14-3 — Uses hashed octree heuristic
- 14-4 — Same as 14-3 but with optimized division code.
- 14-5 — Same as 14-5 with Cilk Plus parallelism. You must use the Intel compiler for this and the following targets. This version contains data races.
- 14-6a — A debug version of 14-5 but with a smaller data set. Use this version to perform a Data Race analysis with Inspector XE.
- 14-6b — Same as 14-6a but with data races fixed with a cilk::reducer_opadd reducer.
- 14-7 — Same as 14-6b but with a full-size data set. This is the final version of the n-bodies.

To use the Cilk Plus part of the hands-on (Activities 14-5 to 14-7), you must build the project using the Intel compiler, because the Microsoft compiler does not support Cilk Plus at this time. You can build all the other steps with either the Intel or the Microsoft compiler (GCC on Linux).

> All the screenshots and source code in this case study are taken from the hands-on activities, not the original research project.

### Performance Tuning

The original project used Intel VTune Performance Analyzer to profile the application. The XE version of Intel Parallel Studio includes the latest version of VTune, referred to as Amplifier XE. Amplifier XE works by “listening” to various performance counters while the application runs. The workflow involves the following steps:

- 1. Build the release version of the application.
- 2. Run a Hotspot analysis using Amplifier XE.
- 3. Examine the results, and then apply changes to the code or environment to improve the performance of the code.
- 4. Keep repeating steps 1–3, fixing one performance issue on each iteration.

Using the preceding steps to optimize an application, it is good practice to perform the tuning at three different scopes, or levels:

- System-wide — First, look at how the application is interacting with the system.
- Application-level — Once you have corrected any system-wide problems, try to improve any application heuristics.
- Architectural-level — Finally, having completed system-wide and application-level tuning, focus on any architectural bottlenecks.

This case study concentrates on the application heuristics and architectural bottlenecks. Once these two areas are improved, the program is then parallelized.

### APPLICATION HEURISTICS

Intuitive judgment can often be used to reduce the computational effort needed to solve a problem. The brute-force approach using Newton’s law of universal gravitation to calculate the forces on each particle leads to an unacceptable solution. The time needed to calculate such a solution on a reasonable number of particles may be longer than the lifetime of the programmer. Other, more experimental methods must be applied. Many cosmologists have tried a variety of ways of reducing the computational effort, most using some sort of averaging function. This case study uses a variation on this.

### Finding the Hotspots

Any optimization effort should focus on parts of the code with the most intense CPU activity. Figure 14-2 shows the results of an Amplifier XE Hotspot analysis session. The main hotspot consuming most of the CPU activity is the `addAcc()` function. You can try this out for yourself in Activity 14-1.

The fundamental problem of an n-bodies simulation is the number of calculations that need to be performed.

You can easily see how the number of calculations needed rapidly grows by looking at the serial version of the n-bodies code. All the bodies in the simulation are held in the array `body`. The size of the
