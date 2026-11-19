the necessary places — compile and link your program and draw an interesting image.

+   2. Table 5.11 shows the OnMouseMove message handler for the project SimpleDrawRBnd from the folder Chap5\SimpleDrawRBnd. Modify the project so that this message handler creates the rubber-banding effect by using a white pen (m_WhitePen) for erasing and the blue pen (m_BluePen) for drawing. Use this strategy to replace the use of the function SetROP2 in OnMouseMove.

+   3. Consider the SimpleAnimate project in Chap5\SimpleAnimate. Modify it so that the response to striking a “C” on the keyboard draws a large circle in the window. It should also start a timer which starts the smiling face on a path around the circle with the nose tip touching it. You may wish to make use of the DrawCirc function in Table 5.19, of course, making modifications as necessary.

+   4. Modify the SimpleDrawCirc project so that both circles and lines are drawn by rubber-banding. The SimpleDrawCirc project is located in the folder Chap5\SimpleDrawCirc.

+   5. Modify the SimpleDrawCirc project in the folder Chap5\SimpleDrawCirc to include the drawing of rectangles. When the user presses a “R”, a prompt with rectangle drawing instructions should appear. The first mouse click should define the upper left corner of the rectangle, the second mouse click should define the lower right. Create your own rectangle drawing function similar to DrawCirc or use the MFC function “Rectangle”.

+   6. Consider the project SimpleDrawSnap located in Chap5\SimpleDrawSnap. Modify this project to include drawing lines, circles and rectangles. Follow the pattern suggested in Exercise 5 above but include snap-to-grid for each drawing operation. Also, make provisions to save drawings containing lines, circles and rectangles in a file and be able to recover a drawing by reading its file.