The distance between the start and end locations is determined by subtracting the end from the start, as in these two calculations:

```
(tox - frx)
(toy - fry)
```

If the start is before the end then the result of a calculation is a negative number, otherwise it is positive. The results are then divided by the result of the previous calculation to divide the distance by the steps required to determine the amount of movement for each axis, for each step of animation.

# Setting Up the Repeating Interrupts

The last four lines of the setup portion of the plug-in set the local variable count to zero; it will count each step, and inform the plug-in when it's time to stop. Then the new SL_Int property of id is set to the value in interruptible. This causes any call that attempts to interrupt the slide to be prevented unless it has the value true or 1. Next, the new SL_Flag property of id is given the value true to tell this and any other plug-ins that a slide is currently in progress on the object id.

Finally, setInterval() is called, passing it the DoSlide function name and the value in INTERVAL. Because the brackets are left off the end of the function name, the function itself is passed to setInterval(). If brackets were placed after the name then the result of calling the DoSlide() function would be passed to setInterval(), which is another value altogether.

This statement has the effect of initiating an interrupt call to the DoSlide() function every INTERVAL (30 by default) milliseconds. The value returned by the function is stored in SL_IID (IID stands for Interrupt ID), so that it can be used as an argument to clearInterval() when the slide has completed (or if it is interrupted). The code to do all this is as follows:

```
var count = 0
O(id).SL_Int = interruptible
O(id).SL_Flag = true
O(id).SL_IID = setInterval(DoSlide, INTERVAL)
```

# Performing the Slide

The portion of code that performs the animation is the DoSlide() subfunction. Subfunctions retain access to the main function's local variables and are, therefore, a neat way to create a repeating interrupt without having to keep passing the arguments required.

The first thing the subfunction does is call the GoTo() plug-in to move the object to its next location, as follows:

```
GoTo(id, frx + stepx * count, fry + stepy * count)
```

The two values stepx and stepy were calculated earlier in the plug-in, so this simply takes the value in frx and adds to it the result of multiplying stepx by count (the current step number). The same is also calculated for the vertical location.

Next, an if() section of code is entered, in which the value of count is tested against the result of the calculation msecs / INTERVAL. The current value of count is tested, but