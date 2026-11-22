# TABLE 12-1: Objects Used in the Bottom-up Results Grouping

| OBJECT | LIGHTWEIGHT | USER MODE |
|---|---|---|
| Process | Y | N |
| Module | Y | Y |
| Thread | Y | Y |
| Source file | Y | Y |
| Function | Y | Y |
| Basic nlock | Y | N |
| Code location | Y | N |
| Class | Y | Y |
| H/W context | Y | N |
| Package | Y | N |
| Frames | Y | Y |
| Call stack | N | Y |
| OpenMP regions | N | Y |
| Task type | N | Y |

Figure 12-6 shows an example of lightweight hotspots grouped by module/function.

![](bbox=[0.09, 0.625, 0.64, 0.785])

# FIGURE 12-6: Lightweight hotspots grouped by module/function

# The Top-down Tree Tab

Only the User Mode Hotspots analysis has a top-down view. This view displays the call stack and timeline view as shown in Figure 12-7.