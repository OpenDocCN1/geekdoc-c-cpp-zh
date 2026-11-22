# Composition of a Window

In text mode, you don't pay much attention to the position of each line of characters displayed on the screen. In graphics programming, you control the location of each line or shape that you draw in a window. Consequently, you must know your window size and how to reference the individual picture elements (called pixels) in a window.

pixel a picture element on a computer screen

You can visualize a window as an x-y grid of pixels. Assume that your window has the dimensions 400 x 300. Figure 3.26 shows the coordinates for the four pixels at the corners. The pixel at the top-left corner has x-y coordinates (0, 0), and the pixel at the top-right corner has x-y coordinates (400, 0).

Notice the pixels in the y-direction are numbered differently from how we are accustomed. The pixel (0, 0) is at the top-left corner of the screen, and the y-coordinate values increase as we move down the screen. In a normal x-y coordinate system, the point (0, 0) is at the bottom-left corner.

# Some Common Graphics Functions

A graphics program is a sequence of statements that call graphics functions to do the work. Figure 3.27 is a program that uses several key functions. The functions getmaxwidth and getmaxheight return position of the last pixel in the X- and Y-directions on your computer screen. Some typical screen dimensions are 640 x 480 for 14-inch screens and 1366 x 768 for 15-inch screens, but the largest window will be slightly smaller. Therefore, the statements

```
bigx = getmaxwidth();    /* get largest x-coordinate. */
bigy = getmaxheight();   /* get largest y-coordinate. */
initwindow(bigx, bigy,   "Full screen window – press a character to close window");
```

# FIGURE 3.26 Referencing Pixels in a Window

![](bbox=[0.43, 0.66, 0.78, 0.89])