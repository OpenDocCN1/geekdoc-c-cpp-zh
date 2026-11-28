gnome desktop is popular, but at the time of this writing, there is no consensus standard.

The lack of standardization on Unix systems is a result of modular development. This allows users maximum flexibility and, to some degree, provides for more consistent interfacing between the various parts of the system. The system software for an MS Windows system is largely monolithic and integrated. The advantage to this approach is that a user can expect a system and its applications to appear and operate in a somewhat predictable manner. This typically decreases the time necessary for a user to become proficient with a new computer, or even a new application. The user does not need to spend time becoming familiar with new icons, menu operations or placements, or appearances. This is one of the strengths of an MS Windows system; it helps allow relatively inexperienced users to operate the system. At the time of this writing, there is growing momentum toward standardizing the Unix user and system interfaces. These decisions, of course, have direct impact upon the libraries a system programmer can expect to use.

# 8.5.1 Windows

The basic construct in X library programming is a window. A window is a virtual monitor or display created for a program. It allows multiple programs to operate sharing the same physical monitor or display, each using its own window. In this paradigm, a program must create and manage a window where the output will be displayed. The window also controls input to the program. Typically, a system will send keyboard and mouse input to a program only when the program's window is active. Commonly, a window is active when the user selects the window by clicking on it, or when the user moves the mouse into the onscreen area of the window. Window activation depends upon the particular system interface.

The following code demonstrates the basic steps involved in a program using the X library to create a window:

```
#include <stdio.h>
#include <stdlib.h>
#include <X11/Xlib.h>        /* X library definitions */

main(int argc, char *argv[])
{
    Display    *Monitor;        /* screen to display on */
    Window     DrawWindow;    /* the window to be created */
    GC         WindowGC;        /* graphics context */
}
```