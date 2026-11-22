
and pseudocode. A couple of other members should prepare scenarios and data sets for testing the program along with predicted results. You will likely want to pick a team for your next meeting and designate a manager who will check on everyone's progress.

- At the second meeting, try running the program with different data sets. Verify that the results are correct. Discuss whether the data sets test all boundary conditions, and create additional test cases if needed. Always predict the correct results for a data set. Have the pair of members who designed the test data begin the implementation of the pseudocode: the one typing is the “driver” and the observer is the “navigator,” who is watching out for typos, logic errors, and flaws in readability. The two should switch roles frequently. This “pair programming” technique has been demonstrated to produce more reliable and readable code than solo coding. Moreover, having people other than the primary designers do the initial implementation brings fresh (and skeptical) eyes to the design, helping to guard against the natural human inclination to believe that our design does indeed do what we intended it to do. If the project divides naturally into multiple sections, your team could have more than one pair working on coding. As soon as possible, run small tests on the completed portions of code.

- When your program seems to be approaching completion, run all the data sets prepared above and verify that the results produced are correct. Then as a team try testing the code on some unreasonable data and discuss whether or not you have the programming tools yet to make the code robust enough to trap these data and provide an error message rather than allowing the program to abort with a system error message or to run to completion with incorrect results. Write a summary for your instructor of each of these scenarios and your reasons for allowing your program to handle them as it does.

It is unlikely that your team will consist of members with uniform programming and communication skills. Working with a team can make software development more fun, but initially students may find it time-consuming and frustrating to work with others. If you are a student with more programming experience or aptitude than other members of the team, we encourage you to recognize that novices can help you identify areas in which you may have developed a style that is hard for others to read or a tendency to rush into coding without considering design options. It really is worth everyone’s time to have to explain clearly to one another why you feel certain design choices are better than others. If you find that one or two students are feeling left out of the programming process, you are feeling tested, it is important to speak up and insist that team members discuss their reasoning until the team can reach consensus that the best design/code/test plan has been created. As you work together you will come to recognize each individual’s strengths and be better able to take advantage of these in future projects.

## 5.11 Loops in Graphics Programs (Optional)

You can form many interesting geometric patterns on your screen by using a loop in a graphics program to repeatedly draw similar shapes. Each shape can have a different size, color, fill pattern, and position. Using a loop, you can also draw a sequence of frames to move an object across the screen.

### EXAMPLE 5.11

The program in Fig. 5.22 draws a "quilt" consisting of nested filled rectangles (see Figure 5.21). It first draws a large black bar, which fills the output window. Each subsequent bar is centered inside the previous one, overwriting its pixels in a new color, so only a border from the previous rectangle remains on the screen.

Before switching to graphics mode, the program prompts the user to specify the number of bars. The statements

```
stepX = width / (2 * numBars);    /* x increment */
stepY = height / (2 * numBars);   /* y increment */
```

define the change in x and y values for the corners of each bar and are computed so that there will be room to display all the bars.

In the for loop, the statements

```
foreColor = i % 16;        /* 0 <= foreColor <= 15 */
setcolor(foreColor);
setfillstyle(i % 12, foreColor); /* set fill style. */
bar(x1, y1, x2, y2);       /* draw a bar. */
```

### FIGURE 5.21
Nested Rectangles for a Quilt Pattern

![](img/944e01ebbdc28f505e9d5f582696b394_312_0.png)

### FIGURE 5.22 Program to Draw a Quilt

```
/*
* Display a pattern for a quilt -- a set of nested rectangles
*/
#include <graphics.h>
#include <stdio.h>

int
main(void)
{
   int x1, y1, x2, y2;      /* coordinates of corner points */
   int stepX, stepY;        /* change in coordinate values */
   int foreColor;           /* foreground color */
   int numBars;             /* number of bars */
   int width, height;       /* screen width and height */

   printf("Enter number of bars> ");
   scanf("%d", &numBars);

   width = getmaxwidth();
   height = getmaxheight();

   initwindow(width, height, "Quilt");

   /* set corner points of outermost bar
      and increments for inner bars */
   x1 = 0;      y1 = 0;      /* top left corner */
   x2 = width;  y2 = height; /* bottom right corner */
   stepX = width / ( 2 * numBars);   /* x increment */
   stepY = height / ( 2 * numBars);  /* y increment */

   for (int i = 1; i <= numBars; ++i)
   {
      foreColor = i % 16;          /* 0 <= foreColor <= 15 */
      setcolor(foreColor);
      setfillstyle(i % 12, foreColor); /* Set fill style */
      bar(x1, y1, x2, y2);         /* Draw a bar */
      x1 = x1 + stepX; y1 = y1 + stepY; /* Draw top left corner */
      x2 = x2 - stepX; y2 = y2 - stepY; /* Change bottom right */
   }

   getch();           /* pause for user */
   closegraph();
   return (0);
}
```

set the foreground color to one of 16 colors, based on the value of loop control variable i. Similarly, function setfillstyle sets the fill pattern to one of 12 possible patterns. After each bar is drawn, the statements

```
x1 = x1 + stepX; y1 = y1 + stepY; /* change top left corner */
x2 = x2 - stepX; y2 = y2 - stepY; /* change bottom right corner */
```

change the top-left corner (point x1, y1) and the bottom-right corner (point x2, y2) for the next bar, moving them closer together. For interesting effects, try running this program with different values assigned to stepX and stepY.

### Animation

graphics animation motion achieved by displaying series of frames with object in a slightly different position from one frame to the next

Loops are used in graphics programs to create animation. In graphics animation, motion is achieved by displaying a series of frames in which the object is in a slightly different position from one frame to another, so it appears that the object is moving. Each frame is displayed for a few milliseconds. This is analogous to the flip-books you may have seen in which objects are drawn in slightly different positions on each page of the book. As you flip the pages, the object moves.

The program in Fig. 5.23 draws a ball that moves around the screen like the ball in a pong game. It starts moving down the screen and to the right until it reaches a

### FIGURE 5.23 Program to Draw a Moving Ball

```
/*
* Draw a ball that moves around the screen
*/
#include <graphics.h>
#define TRUE 1

int
main(void)
{
const int PAUSE = 20; /* delay between frames */
const int DELTA = 5; /* change in x or y value */
const int RADIUS = 30; /* ball radius */
const int COLOR = RED;

int width; /* width of screen */
int height; /* height of screen */
int x; int y; /* center of ball */
int stepX; /* increment for x */
int stepY; /* increment for y */
```

### FIGURE 5.23 (continued)

```
/* Open a full-screen window with double buffering */
width = getmaxwidth();
height = getmaxheight();
initwindow(width, height,
"Pong – close window to quit", 0, 0, TRUE);
x = RADIUS; y = RADIUS; /* Start ball at top-left corner */
stepX = DELTA; stepY = DELTA; /* Move down and to the right */

/* Draw the moving ball */
while (TRUE) /* Repeat forever */
{
/* Clear the old frame and draw the new one. */
clearviewport();
setfillstyle(SOLID_FILL, COLOR);
fillellipse(x, y, RADIUS, RADIUS); /* Draw the ball */

/* After drawing the frame, swap the buffers */
swapbuffers();
delay(PAUSE);

/* If ball is too close to window edge, change direction */
if (x <= RADIUS) /* Is ball too close to left edge? */
stepX = DELTA; /* Move right */
else if (x >= width - RADIUS) /* Is ball too close to right edge? */
stepX = -DELTA; /* Move left */

if (y <= RADIUS) /* Is ball too close to top? */
stepY = DELTA; /* Move down */
else if (y >= height - RADIUS) /* Is ball too close to bottom? */
stepY = -DELTA; /* Move up */

/* Move the ball */
x = x + stepX;
y = y + stepY;
}

closegraph();
return (0);
}
