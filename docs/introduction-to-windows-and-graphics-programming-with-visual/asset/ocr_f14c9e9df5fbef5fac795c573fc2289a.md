# Table 11.11 Listing of OnGesturePan from Touch2DShapesView.cpp

```
01 /* This is a listing of OnGesturePan */
02 BOOL CTouch2DShapesView::OnGesturePan(CPoint ptFrom, CPoint ptTo)
03 {
04     m_DeltaPoint = ptTo - ptFrom;
05     RedrawWindow();
06     return TRUE;
07 }
```

OnDraw to move Shape1 appropriately. We will leave this as an exercise for the reader to inspect the OnLButtonDown function and the OnMouseMove function of the Touch2DShapes project to see the details.

# 11.2.2 Adding touch screen capability to the MiniRobot

The MiniRobot project of Section 8.5 demonstrated the use of the C2DShapes class as a tool for creating a rather complex animation. We created a variety of objects and developed the calculations that linked them together and provided an animated robot motion. In this section we begin with the original MiniRobot project and add gesture functions that enhance its operation. We do suggest that you review the MiniRobot development in Section 8.5 before exploring the touch screen enhancements below.

The project folder Chap11\13_TouchMiniRobot contains the modified MiniRobot project. If you click on the MiniRobot.sln file in this folder, you can bring it into the development environment and then build and execute the project. You will find the original robot appearance (Figure 8.9) and the original project features intact so that, for example, mouse clicks of the menu bar activate an animation or allow single stepping. In addition, two touch screen features have now been added and can be exercised. First, try a press and tap gesture and you will see that the center of the robot base at the start is repositioned to the press point. Then, swipe your fingers across the screen in a two finger panning gesture. The robot animation will follow your panning motion in swiping to the left or to the right. Notice that panning via OnMouseMove has not been included here (it has been left as an exercise). At this point, you will