**EXAMPLE 3.8** The program in Fig. 3.31 draws a happy face (Fig. 3.32). It begins by completing an outer circle (radius headRadius), then it draws three smaller circles (radius eyeNoseRadius) representing the eyes and nose. Finally, it draws the smile as an

# FIGURE 3.31 Program to Draw a Happy Face

```
1. /* Draws a happy face */
2.
3. #include <graphics.h>
4.
5. int
6. main(void)
7. {
8.     int midX, midY,              /* coordinates of center point */
9.         leftEyeX, rightEyeX, eyeY,   /* eye center points */
10.        noseX, noseY,            /* nose center point */
11.        headRadius,              /* head radius */
12.        eyeNoseRadius,           /* eye/nose radius */
13.        smileRadius,             /* smile radius */
14.        stepX, stepY;            /* x and y increments */
15.
16.    initwindow(500, 400,
17.        "Happy Face - press key to close", 200, 150);
18.
19.    /* draw head */
20.    midX = getmaxx() / 2;        /* center head in x-direction */
21.    midY = getmaxy() / 2;        /* center head in y-direction */
22.    headRadius = getmaxy() / 4;  /* head will fill half the window */
23.    circle(midX, midY, headRadius); /* draw head */
24.
25.    /* draw eyes */
26.    stepX = headRadius / 4;      /* x-offset for eyes */
27.    stepY = stepX;               /* y-offset for eyes and nose */
28.    leftEyeX = midX - stepX;     /* x-coordinate for right eye */
29.    eyeY = midY - stepY;           /* y-coordinate for both eyes */
30.    eyeNoseRadius = headRadius / 10;
31.    circle(leftEyeX, eyeY, eyeNoseRadius); /* draw left eye. */
32.    circle(rightEyeX, eyeY, eyeNoseRadius); /* draw right eye. */
33.
```