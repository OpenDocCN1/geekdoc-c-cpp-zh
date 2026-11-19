![](bbox=[0.09, 0.12, 0.88, 0.44])

Figure 5.7 Circle Mode Drawing in SimpleDrawCirc

another left click will be processed in circle mode. Figure 5.7 shows the window for SimpleDrawCirc in circle mode and includes an example line and circle drawing. From the appearance of the figure, it’s quite clear that a snap-to-grid option would be useful here to make an accurate drawing. We will discuss snap-to-grid in the next section.

# 5.6 Snap-to-Grid and Saving Data to Files

In Sections 5.1 and 5.2 of this chapter, we presented the most basic ideas for making line drawings in the Windows environment. Section 5.1 showed how to use mouse clicks for drawing and Section 5.2 showed how to use document class member variables to store the drawing and make it available for OnDraw to redraw it as needed for Windows updates. We now return to the original SimpleDraw program of Section 5.2 and extend it to illustrate programming concepts for two other important features of interactive programming: using snap-to-grid to make accurate drawings and saving a drawing to a file.