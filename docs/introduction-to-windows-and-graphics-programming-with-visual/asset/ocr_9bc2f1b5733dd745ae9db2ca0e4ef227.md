# Table 7.4 Listing of OnSize from SnapDrawView.cpp (Ver. 2.0)

```
01 /* This is the listing of OnSize */
02 void CSnapDrawView::OnSize(UINT nType, int cx, int cy)
03 {
04   CView::OnSize(nType, cx, cy);
05   // TODO: Add your message handler code here
06   m_XLimit = cx;
07   m_YLimit = cy;
08 }
```

the pixel drawing process especially at small grid size. If you have trouble seeing the difference and wonder if the OnSize function is doing its job, try setting the limits in OnSize to something smaller than the window size (e.g. try XLimit = cx – 100). With a build and execute, and a few adjustments of window size, you should be able to see that, in fact, the limits are working.

# 7.4 Using Radio Control Buttons (Version 3.0)

Version 3 of SnapDraw includes radio control buttons which turn snap-to-grid on and off and which control the appearance of the pixel grid. You can find SnapDraw 3.0 in the folder Chap73_SnapDraw. When you build and execute the program, you will see that a menu bar item has been added with the label Snap and Grid. If you click on this item a dialog window appears which contains two groups of radio buttons. One set controls the snap-to-grid process, the other switches the pixel display to a light gray color or turns the pixels off completely. The buttons are referred to as radio control buttons because they mimic the behavior of older radios (particularly car radios) with mechanical buttons. Only one button could be depressed at a time. Pressing a second button caused the first to “pop out”. Exercise the program. Notice that the initial default is to have snap “on” and a black pixel grid. Also note that the snap-to-grid and pixel grid controls are separate so that, for example, you can turn off the pixels and still have snap-to-grid.