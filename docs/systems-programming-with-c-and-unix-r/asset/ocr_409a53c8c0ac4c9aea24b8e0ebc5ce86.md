# 8.5.3 Graphics Properties

The properties controlling how graphics are drawn are stored in the graphics context (GC). The Win32 library has a similar construct called a device context (DC). The following code demonstrates changing the color of the lines drawn from the default (black) to blue:

```
#include <stdio.h>
#include <stdlib.h>
#include <X11/Xlib.h>

main(int argc, char *argv[])
{
    Display        *Monitor;
    Window         DrawWindow;
    GC             WindowGC;
    int            x1,y1,x2,y2;
    XGCValues      GCValues;
    unsigned long  GCmask;
    int
        i;

    Monitor=XOpenDisplay(NULL);
    DrawWindow=XCreateSimpleWindow(Monitor,RootWindow(Monitor,0),
        10,10,
        100,50,
        2,
        BlackPixel(Monitor,0),
        WhitePixel(Monitor,0));
    WindowGC=XCreateGC(Monitor,DrawWindow,0,NULL);
    XMapWindow(Monitor,DrawWindow);
    XFlush(Monitor);

    /* change the foreground color to blue */
    GCmask=GCforeground;
    GCValues.foreground=0x0000FF; /* red is 0xFF0000 .... */
    i=XChangeGC(Monitor,WindowGC,GCmask,&GCValues);
    if (i == 0)
    {
        printf("Unable to change GC values\n");
        exit(1);
    }
}
```