There are several functions that vary in how events are received by a program. The XNextEvent() function is a blocking function; it will not return until an event has been received. The XPeekEvent() function can be used with appropriate coding to implement nonblocking input polling.

A program can request that multiple types of events be sent to it, and then process them differently. For example:

```
EventMask=ButtonPressMask | KeyPressMask | PointerMotionMask;
/* see /usr/include/X11/X.h for list of all masks */
XSelectInput(Monitor,DrawWindow,EventMask);

while (1)
{
    XNextEvent(Monitor,&SomeEvent);
    /* man XEvent, and its derivatives (e.g., XButtonEvent)
    ** for complete lists of event types and contents */
    if (SomeEvent.type == ButtonPress)
        printf("Button pressed!\n");
    if (SomeEvent.type == KeyPress)
        printf("Key pressed!\n");
    if (SomeEvent.type == MotionNotify)
        printf("Mouse is moving!\n");
}
```

Using these concepts, we can use mouse input to control the drawing of lines. The following code can replace the text-based interface from the example in Section 8.5.2:

```
int WhichPoint;

WhichPoint=0; /* 0=>first point, 1=>second point */
while (1)
{
    XNextEvent(Monitor,&SomeEvent);
    if (SomeEvent.type == ButtonPress)
    {
        if (WhichPoint == 0)
        {
            x1=SomeEvent.xbutton.x;
            y1=SomeEvent.xbutton.y;
            WhichPoint=1;
        }
```