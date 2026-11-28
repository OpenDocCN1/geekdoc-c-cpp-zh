
initscr();
noecho(); /* turn off echoing */
for (i=0; i<5; i++)
    getch(); /* wait for user input */
endwin();
}

The noecho() function call turns echoing off. When this program is run, characters typed are not seen on the screen. Echoing can be turned back on using the echo() function.

## 8.4.1.3 Blocking

Blocking refers to the process of how the program will wait for bytes to appear on the input stream. Figure 8.5 shows the process. When blocking is turned on, every function call for input will wait until data appears on the input stream. The program will not continue until input is received. When blocking is turned off, the function call will check to see if data is present. If data is present, the read occurs normally, just as if blocking were turned on. However, if no data is present, the function call will return immediately and inform the program that no data was present. This allows the program to continue whether input data is present or not.

By default, the scanf() function is a blocking function; it will wait until input is received. The same is true of the curses library. The following example demonstrates turning blocking off:

```
#include <curses.h>

main()
{
    int i;
    initscr();
    nodelay(stdscr,TRUE); /* turn off blocking */
    for (i=0; i<5; i++)
    {
        getch(); /* wait for user input? */
        sleep(1);
    }
    endwin();
}
```

![](img/3bfbcfb46d240f555427c57f41220558_281_0.png)

Figure 8.5 Types of blocking on an input stream.

When this program is run, even if the user does not touch the keyboard, the program finishes in 5 seconds.

Blocking does not have to be on (indefinite) or off (immediate). Blocking can occur for a preselected amount of time, allowing the program to continue if no input is received during that time. The following example demonstrates timed blocking:

```
#include <curses.h>
main()
{
    int i;
    initscr();
    halfdelay(5); /* blocking = 5/10 second */
    for (i=0; i<5; i++)
    {
        getch(); /* wait for user input */
        endwin();
    }
}
```

In this example, blocking is set to 0.5 seconds. Each getch() function call will wait 0.5 seconds for input to appear, but if nothing appears in that time, the function returns and the program continues. Thus, if this program is run without touching the keyboard, it will run for 2.5 seconds and then end.

Being able to control blocking is important in a number of situations. For example, a banking machine typically does not wait forever for a user to provide a password, or to command a transaction. After waiting a fixed amount of time, a banking machine program typically continues to a portion of the program that ends the banking session, in order to protect the user. This is an example of timed blocking. For another example, consider a movie-playing program. A user expects to be able to rewind, pause, and interact with a film while it is playing back. This can be accomplished through nonblocking input. This will be explored more in the next section.

## 8.4.2 Dynamic Graphics

The curses library is most commonly used for menus and basic user interaction. However, it can be used to create dynamic or moving graphics, albeit of a limited nature. In this section, we study a few techniques to create dynamic graphics. Although the techniques are demonstrated using the curses library, the same techniques can be applied using other graphics libraries as well.

### 8.4.2.1 Motion

The most basic technique in creating a moving graphic is to erase the screen at the graphic's previous location, immediately redrawing it at an adjacent location. Repeating this process over and over provides the illusion of motion. The following code demonstrates the technique:

```
#include <curses.h>

main()
{
int i;

initscr();
clear(); /* clear screen */

for (i=0; i<30; i++)
{
move (10,i);
addstr("Hello world");
refresh(); /* flush buffer */
usleep(100000); /* pause 0.1 seconds */
move (10,i); /* back to previous spot */
addstr(" "); /* draw empty space */
}

getch();
endwin();
}
```

Running this program, the user will see the phrase "Hello world" move horizontally across the screen. The usleep() function call is used to control the rate of motion. The usleep() function pauses the program for the given number of microseconds, allowing for finer control of pausing as compared to the sleep()

![](img/3bfbcfb46d240f555427c57f41220558_284_0.png)

Figure 8.6 Steps in creating a moving graphic. It is often convenient to start the loop with the "erase graphic" step.

function. Note that the output buffer must be flushed (using the refresh() function) at the appropriate time or the technique will not work. If the refresh() function call were moved to the bottom of the loop, then the graphic would never be seen. The same is true of the pause (using the sleep() function). The correct order of operation is (1) draw the graphic, (2) flush the buffer, (3) pause the program, (4) erase the graphic, and (5) move to a new location. Figure 8.6 illustrates these steps. Because it is cyclical, the process can be started at any point. It is often convenient to put all the code involving a single graphic together, with the flush and pause at the end. In this case, the loop would start with the step that erases the graphic. We will see this again below.

### 8.4.2.2 User Input During Motion

Moving graphics generally require loops, as described above. The graphic stays in motion only as long as the loop keeps iterating. If we require that the user be able to provide input to the program while the graphic is in motion, then we must turn blocking off. Otherwise, any function call for input will wait until input is received. Meanwhile, the motion of the graphic will seem to pause. Using a fixed time blocking is also generally a bad idea, unless the fixed-time is very small. Otherwise, during iterations where the user immediately provides input, the graphic will move faster than during iterations where the program waits for the blocking to time out.

The following code demonstrates polling for user input while a graphic is in motion. Polling refers to the process of using a nonblocking function call to check for user input, and acting upon the input if given, but otherwise continuing program execution.

```
#include <curses.h>

main()
{
    int  i,row;
    char ch;

    initscr();
    clear();
    nodelay(stdscr,TRUE);    /* turn off blocking */
    row=10;

    for (i=0; i<30; i++)
    {
        move (row,i);
        addstr("Hello world");
        refresh();
        usleep(100000);
        move (row,i);
        addstr("   ");
        ch=getch();          /* poll for input */
        if (ch == 'z')       /* act on input */
            row++;
    }
    endwin();
}
```

This program works similarly to the last example, but if the user presses "z," then the graphic will move down a line. With or without input, the graphic will continually move rightward across the screen. Executing this program, the user will notice that when the input "z" is given, it is also displayed on the screen, near the moving graphic. This is a consequence of echoing. In most programs that use dynamic graphics, echoing is turned off. This feature can easily be added to this example by calling noecho() before the loop starts.

### 8.4.2.3 Varying-Rate Graphics

Using the basic loop structure outlined above, graphics move at the rate defined by the amount of time spent paused in each iteration. Increasing the usleep() causes the graphics to move more slowly, while decreasing the usleep() causes the graphics to move faster. However, if multiple graphics are displayed, they would all move at the same rate. How can different graphics be moved at different rates?

One answer is to use modulus arithmetic on the loop counter to control when the motion of each graphic occurs. If one graphic moves every iteration, but another graphic moves only every other iteration, then the first graphic is moving twice as fast as the second. The following code demonstrates this technique:

```
#include <curses.h>

main()
{
    int i;

    initscr();
    clear();

    for (i=0; i<30; i++)
    {
        move (10,i);
        addstr(" ");
        move (10,i+1);
        addstr("Hello");
        addstr("Hello");
        if (i%2 == 0) /* every 2nd iteration */
        {
            move (12,i/2);
            addstr(" *");
            move (12,i/2+1);
            addstr("world");
        }
        move (LINES-1,0);
        refresh();
        usleep(100000);
    }

    getch();
    endwin();
}
```

As mentioned previously, it is convenient to start the loop with the step that erases the graphic. In this way, all the code involving a single graphic can be grouped together, and the flush and pause happen at the end of the loop. The
