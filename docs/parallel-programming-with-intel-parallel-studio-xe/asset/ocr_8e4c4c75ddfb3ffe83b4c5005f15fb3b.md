# WINDOWS

```
nmake clean
nmake 14-1
```

+   5. Run the program 14-1.exe and record the results.

Notice the message on the screen tells you that you are running a Release build of the Serial version with 1024 bodies. When the program runs, it first initializes the bodies with a random value and then runs the simulation. In the serial version no significant time is spent on initializing the bodies.

```
Running with 1024 bodies
Running Serial Release version
Body initialization took 0.0000 seconds
Simulation took 19.218 seconds
Number of Calculations: 524299776
```

# Performing a Hotspot Analysis

+   6. Start an Amplifier XE GUI from the command line:

```
amplxe-gui
```

+   7. Create a new project named Chapter 14.

+   Select File > New > Project.

In the Project Properties dialog, make sure the Application field points to your 14-1.exe application.

+   8. Carry out a Hotspots analysis by selecting File > New > Hotspots Analysis. You should find that the main hotspot is a call to addAcc().

# Using a Tree-Based N-Bodies Simulation

The trick in the Barnes-Hut algorithm is to group together clusters of particles and treat them as a single body. When calculating the effect of such a group on a nearby particle, the distance of the particle to the group is first examined. If a group is greater than a certain distance away, the combined mass of the group is used rather than the mass of the individual particles within the group. Because of this grouping, the time taken to calculate the effect of particles on each other is reduced significantly.

The first stage in building up the simulation model is to create a single cube that represents the entire space of the environment. As the model is populated, this cube is partitioned into smaller cubes. Each cube can contain at most only one particle, so when two particles would occupy the same cube, the cube is split into sub-cubes so that each particle can be in its own cube. Figure 14-3 shows how this cube division takes place:

+   The first particle is placed into the single cube. This is represented by the head node in the octree.