```
#include <curses.h>

main()
{
    initscr();    /* turn on curses  */

    clear();      /* clear screen  */
    move(10,20);  /* row 10, column 20  */
    addstr("Hello world!"); /* add a string  */
    move(LINES-1,0);    /* move to LL  */

    refresh();    /* update the screen  */
    getch();      /* wait for user input  */

    endwin();     /* turn off curses  */
}
```

If this code is stored in a file called hello.c, then the following compiles the program:3

```
gcc -o hello hello.c -lcurses
```

Note that the header file curses.h must be included, and that the library is linked through the command line argument -lcurses (ncurses is the "new curses" library, a rewrite of the traditional curses library and the most current at the time of this writing).

Most graphics libraries use a function to initialize their internal global variables. For example, the library might discover what sort of graphics card or capability the system has, open the device driver for it, and initialize some variables recording its size and other properties. These values will in turn be available to the program using the library through those variables. In the case of curses, the function initscr() performs the initialization. After that, the program can access the global variables COLS and LINES to see the size of the terminal. The program can also access the variable stdscr as the default "window," which can be thought of as the library's name for the terminal. The library is closed (the device driver is closed, and any dynamic memory allocated is freed) through the endwin() function. Curses functions cannot be used prior to calling initscr(), and a program should always call endwin() to close out use of the library.

3. The reader is strongly encouraged to run this program, and all examples in this section, to better learn the concepts.