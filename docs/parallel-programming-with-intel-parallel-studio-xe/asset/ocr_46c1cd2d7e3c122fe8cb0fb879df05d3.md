Looking at CPI of different programs is entertaining, but there is a serious part to exercise as well. Apart from CPI spotting, you can use the same system-wide analysis to see if one particular program is hogging all the CPU time, as the following story illustrates.

In a recent code-optimization training session at a university, a student complained that his “optimized” applications ran unexpectedly slow. By running a system-wide analysis with Amplifier XE, the reason for the slowdown became obvious. Another user was logged on to the same node and running an MP3 player; the player had been running for the last five days! After a little further exploration, the user of the MP3 software was identified as being someone from the university’s IT department. Once the MP3 player was killed, the application ran as expected.

> When installing Amplifier XE on a cluster or other high-performance computing (HPC) environment, make sure your administrator knows Amplifier XE’s capabilities.

# ACTIVITY 12-1: CONDUCTING A SYSTEM-WIDE ANALYSIS

In this activity you perform a system-wide analysis to see how well the programs are running on your machine. You can run this activity on Linux or Windows.

+   1. Start Amplifier XE GUI from the command line:
+      amplxe-gui
+   2. Create a new Chapter 12 project by selecting File > New > Project. In the Project Properties dialog, select Profile System from the Target tab.
+   3. Carry out a Hotspot Analysis by selecting File > New > Analysis... > Algorithm Analysis > Lightweight Hotspots.
+   4. Stop the data collector after about ten seconds or so.
+   5. Explore the results and find the following:
+      - The application with the largest CPI
+      - Any fields highlighted in pink

# CONDUCTING A HOTSPOT ANALYSIS

Once it is established that someone is not well, a more detailed diagnosis is needed, with the doctor prodding, poking, and asking appropriate questions. The doctor will need to work out what the problem is in order to decide on the best treatment. Someone complaining of feeling hot