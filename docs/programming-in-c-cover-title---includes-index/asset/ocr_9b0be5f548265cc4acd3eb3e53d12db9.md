+   1. The function initgraph accepts three arguments: the graphics driver, the graphics mode and the path to the driver.

+   2. The argument “graphdriver” is an integer that specifies the graphics driver to be used. The graphics driver constants enumerated in the header file graphics.h are listed in Table E.1.

# Table E.1 | Graphics driver constants and their values

| Graphics driver constant | Value |
| :--- | :--- |
| DETECT | 0 |
| CGA | 1 |
| MCGA | 2 |
| EGA | 3 |
| EGA64 | 4 |
| EGAMONO | 5 |
| IBM8514 | 6 |
| HERCMONO | 7 |
| ATT400 | 8 |
| VGA | 9 |
| PC3270 | 10 |

The graphics driver can be detected automatically by using the macro DETECT. The macro DETECT, defined in the header file graphics.h, requests the function initgraph to automatically determine which graphics driver to load in order to switch to the highest resolution graphics mode.

+   3. The argument “graphmode” is an integer that specifies the graphics mode. If the macro DETECT has been used to determine the graphics driver, the function initgraph sets “graphmode to the highest resolution available for the detected driver.

+   4. The argument pathdriver is a string that specifies the directory path where the function initgraph initially looks for the graphics driver (.BGI files). BGI stands for Borland Graphics Interface. If the drivers are not present in the listed directory, the drivers are searched in the current working directory. If the BGI files are present in the current working directory, an empty string, i.e. “” can be given as an argument for this parameter.

+   5. The function initgraph loads the graphics driver from the disk and initializes the graphics mode. Once the graphics mode is initialized, the coordinate system (with the resolution depending upon the given graphics mode) is established and the screen is cleared. The origin of the established coordinate system is at the top left corner. The x-coordinates increase towards the right and the y-coordinates increase in the downward direction.

+   6. The initgraph function also resets all graphics settings (color, palette, current position, viewport, etc.) to their defaults. Whether the function initgraph has successfully initialized the graphics mode or not can be determined by checking the value returned by the function graphresult. The function graphresult returns 0 if the graphics mode is successfully initialized, otherwise it returns a negative value ranging from -1 to -18 to indicate a graphics error. Various graphics error constants along with their values have been enumerated in the header file graphics.h.