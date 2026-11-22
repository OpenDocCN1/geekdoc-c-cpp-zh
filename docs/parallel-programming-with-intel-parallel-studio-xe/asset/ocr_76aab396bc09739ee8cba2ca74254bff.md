![](bbox=[0.153, 0.113, 0.679, 0.283])

FIGURE 12-4: The results tabs

# The Summary Tab

When you select the Summary tab, the Lightweight Hotspots analysis gives two extra pieces of information: Instructions Retired and CPI Rate (see Figure 12-5). Notice that the Lightweight Hotspots analysis lists what seems to be two OS-related functions: vmlinux and _dl_relocate_object. The Paused Time records the amount of time the analysis ran with the collector paused.

![](bbox=[0.153, 0.463, 0.65, 0.683])

FIGURE 12-5: A summary page showing the two types of hotspot analysis

# The Bottom-up Tab

You can group and display the results in the Bottom-up tab according to different objects, such as Process, Module, Thread, and so on. Table 12-1 lists the different objects used in the two types of hotspot analysis. Most terms will be familiar to you or will be explained later; however, the following two terms need a quick explanation now:

+   - Package refers to the physical CPUs. A dual-CPU system has two packages.

+   - H/W context refers to logical CPUs.