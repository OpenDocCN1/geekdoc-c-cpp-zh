
Looking at CPI of different programs is entertaining, but there is a serious part to exercise as well. Apart from CPI spotting, you can use the same system-wide analysis to see if one particular program is hogging all the CPU time, as the following story illustrates.

In a recent code-optimization training session at a university, a student complained that his “optimized” applications ran unexpectedly slow. By running a system-wide analysis with Amplifier XE, the reason for the slowdown became obvious. Another user was logged on to the same node and running an MP3 player; the player had been running for the last five days! After a little further exploration, the user of the MP3 software was identified as being someone from the university’s IT department. Once the MP3 player was killed, the application ran as expected.

> When installing Amplifier XE on a cluster or other high-performance computing (HPC) environment, make sure your administrator knows Amplifier XE’s capabilities.

## ACTIVITY 12-1: CONDUCTING A SYSTEM-WIDE ANALYSIS

In this activity you perform a system-wide analysis to see how well the programs are running on your machine. You can run this activity on Linux or Windows.

- 1. Start Amplifier XE GUI from the command line:
  - amplxe-gui
- 2. Create a new Chapter 12 project by selecting File > New > Project. In the Project Properties dialog, select Profile System from the Target tab.
- 3. Carry out a Hotspot Analysis by selecting File > New > Analysis... > Algorithm Analysis > Lightweight Hotspots.
- 4. Stop the data collector after about ten seconds or so.
- 5. Explore the results and find the following:
  - The application with the largest CPI
  - Any fields highlighted in pink

## CONDUCTING A HOTSPOT ANALYSIS

Once it is established that someone is not well, a more detailed diagnosis is needed, with the doctor prodding, poking, and asking appropriate questions. The doctor will need to work out what the problem is in order to decide on the best treatment. Someone complaining of feeling hot and having stomach pain should be dealt with quite differently from someone with a suspected broken leg. Knowing the location and nature of any discomfort or pain is essential for a correct diagnosis.

In the same way, once you’ve identified that your program is running poorly by looking at the CPU and the time the program took to run, you should conduct a hotspot analysis to find out where the bottlenecks are in your code. After identifying the hotspots, you then need to find the cause of the hotspots and apply suitable remedies.

### Hotspot Analysis Types

Amplifier XE has two hotspot analysis types:

- Lightweight Hotspots analysis — This uses hardware event-based sampling and samples all the processes running on a system. The overhead of this type of collection is very low. No stack information is collected in this analysis type. The lightweight hotspot analysis can be applied either to a single application or to the whole system, depending on whether you choose Profile System or Launch Application in the project properties. If you choose Launch Application, only information about the application will be displayed; the rest will be filtered out.

- Hotspots analysis — This employs user-mode sampling and, unlike lightweight hotspots, will collect stack and call tree information. You cannot use this kind of analysis to do a system-wide analysis; it is used to analyze a single application or process. You can find more information on this kind of analysis in Chapter 6, “Where to Parallelize.”

> To reduce confusion about the terms “Lightweight Hotspots analysis” and “Hotspots analysis,” the rest of this chapter refers to the latter as User Mode Hotspots analysis.

### User Mode Hotspots Versus Lightweight Hotspots

It’s worth spending a few minutes looking at the difference between the two types of analysis. The screenshots in this section use the code from matrix.cpp in Listing 12-3 (at the end of the chapter). The machine used has a second-generation Intel Core Architecture (aka Intel Sandy Bridge) 3.0 GHz processor, 8GB of memory running Centos 5 (64-bit 2.6.18 Kernel). The CPU has 4 cores and supports hyper threading, giving a total availability of 8 logical CPUs.

### The Results Tabs

Amplifier XE displays the data collected from a hotspot analysis in different tabs (see Figure 12-4). Notice that the User Mode Hotspots analysis has five tabs, whereas the Lightweight Hotspots analysis has only four tabs. The extra tab, Top-down Tree, is available only in the User Mode Hotspots analysis because only this analysis collects stack and call graph information.

![](img/95510668a15e5b51abb9eb70491c7c24_380_0.png)

FIGURE 12-4: The results tabs

### The Summary Tab

When you select the Summary tab, the Lightweight Hotspots analysis gives two extra pieces of information: Instructions Retired and CPI Rate (see Figure 12-5). Notice that the Lightweight Hotspots analysis lists what seems to be two OS-related functions: vmlinux and _dl_relocate_object. The Paused Time records the amount of time the analysis ran with the collector paused.

![](img/95510668a15e5b51abb9eb70491c7c24_380_1.png)

FIGURE 12-5: A summary page showing the two types of hotspot analysis

### The Bottom-up Tab

You can group and display the results in the Bottom-up tab according to different objects, such as Process, Module, Thread, and so on. Table 12-1 lists the different objects used in the two types of hotspot analysis. Most terms will be familiar to you or will be explained later; however, the following two terms need a quick explanation now:

- Package refers to the physical CPUs. A dual-CPU system has two packages.
- H/W context refers to logical CPUs.

### TABLE 12-1: Objects Used in the Bottom-up Results Grouping

| OBJECT | LIGHTWEIGHT | USER MODE |
|---|---|---|
| Process | Y | N |
| Module | Y | Y |
| Thread | Y | Y |
| Source file | Y | Y |
| Function | Y | Y |
| Basic block | Y | N |
| Code location | Y | N |
| Class | Y | Y |
| H/W context | Y | N |
| Package | Y | N |
| Frames | Y | Y |
| Call stack | N | Y |
| OpenMP regions | N | Y |
| Task type | N | Y |

![](img/95510668a15e5b51abb9eb70491c7c24_381_0.png)

FIGURE 12-6: Lightweight hotspots grouped by module/function

### The Top-down Tree Tab

Only the User Mode Hotspots analysis has a top-down view. This view displays the call stack and timeline view as shown in Figure 12-7.

![](img/95510668a15e5b51abb9eb70491c7c24_382_0.png)

FIGURE 12-7: The Top-down Tree tab of the User Mode Hotspots analysis

### Viewpoints

All analysis types have a default view. You can change the view by clicking the spinner next to the analysis title (see Figure 12-8). The Lightweight Hotspots analysis has four views, whereas the User Mode Hotspots analysis is only two views. Viewpoints are simply different ways of presenting the collected data. Because the User Mode Hotspots analysis does not collect any hardware events, only two viewpoints are available.

![](img/95510668a15e5b51abb9eb70491c7c24_382_1.png)

(a) Lightweight Hotspot

![](img/95510668a15e5b51abb9eb70491c7c24_382_2.png)

(b) User Mode Hotspot

FIGURE 12-8: Different viewpoints for the two types of analysis

To summarize, the major differences between the two types of hotspot analysis are as follows:

> Lightweight Hotspots analysis is system wide but does not collect call stack information. It collects CPU events, and therefore can display metrics such as CPI.

> User Mode Hotspots analysis is not system wide but does provide call stack information. This type of analysis is primarily concerned with the amount of time each part of a program takes. It cannot display events or CPI.

## Finding Hotspots in Code

Back to the task at hand. The purpose of doing a hotspot analysis is to determine the health of your code and to understand the nature of any bottlenecks. For this type of analysis you need to use a Lightweight Hotspots analysis rather than a User Mode Hotspots analysis.

As shown in Figure 12-6, the biggest lightweight hotspot in `ijq_gcc.exe` is the `main()` function, which is using just over 7.5 seconds of CPU time. This is the sum of how much time each individual hardware thread used. The CPI is 2.293, indicating that there may be a problem. By clicking on the hotspot, you can drill down to the source code (see Figure 12-9).

![](img/95510668a15e5b51abb9eb70491c7c24_383_0.png)

FIGURE 12-9: The Source view

Looking at the C code of the hotspot, you can see that three arrays (a, b, and c) are accessed:

```
for (i = 0; i < N; i++) {
    for (j=0; j<N; j++) {
        for (k=0; k<N; k++) {
            c[N*i+j] += a[N*i+k] * b[N*k+j];
        }
    }
}
```
