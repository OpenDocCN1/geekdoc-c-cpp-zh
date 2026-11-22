+   c. print_boxed(find_circum(5.0))

+   d. find_area(1.0)

+   e. scale(find_area(10.0), -2)

+   2. Explain the effect of reversing the function arguments in the call to scale shown in Example 3.6—that is, scale(num_2, num_1).

+   3. How does the use of function arguments make it possible to write larger, more useful programs?

# Programming

+   1. Revise the flat-washer program (Fig. 3.5) to use function subprograms find_area, find_rim_area, find_unit_weight, and instruct. Show the complete program.

+   2. Write a function that computes the time one must leave in order to reach a certain destination by a designated time. You need to deal only with arrivals occurring later in the same day as the departure. Function inputs include the arrival time as an integer on a 24-hour clock (8:30 P.M. = 2030), the distance to the destination in kilometers, and the speed you plan to average in km/hr. The function result should be the required departure time (rounded to the nearest minute) as an integer on a 24-hour clock. Also, write a driver program to test your function.

# 3.6 Introduction to Computer Graphics (Optional)

+   text mode
+   a display mode in which a C program displays only characters
+   graphics mode
+   a display mode in which a C program draws graphical patterns and shapes in an output window

In normal computer display mode (called text mode), we use printf to display lines of characters to the standard output device, or console. In Section 3.3, we showed how to write C functions for drawing simple stick figures using text mode. In several optional sections beginning with this one, we discuss another display mode (called graphics mode) that enables a C program to draw pictures or graphical patterns in an output window. To write graphics programs, you must learn how to use special graphics functions that enable you to draw lines and various geometric shapes (for example, rectangles, circles, and ellipses) anywhere on your screen and color and shade them in different ways.

Several programming languages include graphics libraries. Although there is no standard graphics library for C, several libraries have been developed for use with C. We will study a simple graphics library called WinBGIm, which is based on Borland Turbo Pascal Graphics, with the addition of mouse control. This library was developed by Professor Michael Main of the Computer Science Department, University of Colorado, Boulder. The principles we study will apply to other graphics libraries you may use in the future.