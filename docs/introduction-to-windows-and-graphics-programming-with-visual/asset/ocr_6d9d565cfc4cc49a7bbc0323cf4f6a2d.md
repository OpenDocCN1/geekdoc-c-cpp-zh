![](bbox=[0.12, 0.13, 0.9, 0.49])

Figure 8.9 A Sequence of Images from the Robot Animation

button on the menu bar is clicked. The Single Step button on the menu bar allows a single step in the animation to take place. Notice also that the arrow keys allow the whole image to be moved around the window. We will now describe the program operation rather carefully but in order to appreciate the full detail you will have to carefully explore the project files in Chap85_MiniRobot.

# 8.5.1 The robot model

The OnNewDocument function for the MiniRobot is shown in Table 8.14. It begins in lines 07 and 08 with an initial definition of the document member variables BaseXo and BaseYo which serve to locate the overall image in the window. Lines 09–19 are then used to define a pair of two dimensional polygons in window coordinates which are intended to give the impression of a three dimensional floor with a hole