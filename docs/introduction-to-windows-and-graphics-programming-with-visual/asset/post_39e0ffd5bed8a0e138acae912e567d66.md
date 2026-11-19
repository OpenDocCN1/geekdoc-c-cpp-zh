
## Table 11.11 Listing of OnGesturePan from Touch2DShapesView.cpp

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

## 11.2.2 Adding touch screen capability to the MiniRobot

The MiniRobot project of Section 8.5 demonstrated the use of the C2DShapes class as a tool for creating a rather complex animation. We created a variety of objects and developed the calculations that linked them together and provided an animated robot motion. In this section we begin with the original MiniRobot project and add gesture functions that enhance its operation. We do suggest that you review the MiniRobot development in Section 8.5 before exploring the touch screen enhancements below.

The project folder Chap11\13_TouchMiniRobot contains the modified MiniRobot project. If you click on the MiniRobot.sln file in this folder, you can bring it into the development environment and then build and execute the project. You will find the original robot appearance (Figure 8.9) and the original project features intact so that, for example, mouse clicks of the menu bar activate an animation or allow single stepping. In addition, two touch screen features have now been added and can be exercised. First, try a press and tap gesture and you will see that the center of the robot base at the start is repositioned to the press point. Then, swipe your fingers across the screen in a two finger panning gesture. The robot animation will follow your panning motion in swiping to the left or to the right. Notice that panning via OnMouseMove has not been included here (it has been left as an exercise). At this point, you will find that a panning gesture with two fingers most reliably triggers the robot motion.

In developing the touch screen version of MiniRobot, we have left in place all of the original MiniRobot coding from Chap8\5_MiniRobot. A few start-up prompts have been added to OnDraw. And the two gesture functions OnGesturePressAndTap and OnGesturePan have been added to the project. This direct modification of the original project explains why the file names in the TouchMiniRobot folder continue to appear as “MiniRobot” instead of showing the name of the current folder.

The functions OnGesturePressAndTap and OnGesturePan were both added to the MiniRobot project by the Add Function Wizard. They were added as virtual functions following the format of the original function declarations in the CWnd class. Table 11.12 shows the listing for the OnGesturePressAndTap function. The function contains only a few statements with line 04 obtaining a document pointer and then lines 05 and 06 setting the document variables BaseXo and BaseYo to the position of the pressed point. These variables position the nominal starting point of the robot base as the animation begins. Line 07 redraws the window. This gesture function only executes once when the press and tap gesture occurs and accordingly repositions the robot scene within the program window locating the robot base at the pressed point. The original arrow key adjustments continue to be available to move the scene position as well.

## Table 11.12 Listing of OnGesturePressAndTap from MiniRobotView.cpp

```
01 /* This is a listing of OnGesturePressAndTap */
02 BOOL CMiniRobotView::OnGesturePressAndTap(CPoint ptPress, long lDelta)
03 {
04    CMiniRobotDoc* pDoc = GetDocument();
05    pDoc->BaseXo = ptPress.x;
06    pDoc->BaseYo = ptPress.y;
07    RedrawWindow();
08    return TRUE;
09 }
```

The OnGesturePan function is shown in Table 11.13. It controls the animated robot motion by incrementing the variable MotionParam as the panning gesture takes place. The pan gesture function executes continually as long as the gesture is detected. At each cycle it increments MotionParam. In Table 11.13, line 05 captures the change dx in horizontal motion resulting from the gesture movement during the current cycle of the pan function. The variable dx is then used in the incrementing of MotionParam at the end of the function in line 11. The variable MotionParam ranges from zero to five. In the normal animation, activated by the Start item on the menu bar, MotionParam is driven from zero to five with time steps controlled by the message handler OnTimer at each timer tick. When MotionParam reaches five, it is reset to zero. The coding in lines 06–10 of the OnGesturePan function shown in Table 11.13 varies MotionParam from zero to five under control of the panning gesture. Changing the direction of the gesture changes the direction of robot motion by changing the increment of MotionParam from positive to negative. The if statements in lines 06–10 hold MotionParam between the limits of zero and five. When necessary, the sign change of m_Sign in line 09 carries out a direction change. This takes place in line 11 where the MotionParam increment includes m_Sign as well as a scaling multiplier (shown as 0.01) that adjusts the speed of the animation relative to the speed of the gesture motion.

## Table 11.13 Listing of OnGesturePan from MiniRobotView.cpp

```
01 /* This is a listing of OnGesturePan */
02 BOOL CMiniRobotView::OnGesturePan(CPoint ptFrom, CPoint ptTo)
03 {
04 CMiniRobotDoc* pDoc = GetDocument();
05 int dx = ptTo.x - ptFrom.x;
06 if (pDoc->MotionParam > 5) pDoc->MotionParam = 0;
07 if (pDoc->MotionParam < 0) {
08 pDoc->MotionParam = 0;
09 m_Sign = -1 * m_Sign;
10 }
11 pDoc->MotionParam += .01 * m_Sign * dx;
12 RedrawWindow();
13 return TRUE;
14 }
```

## 11.3 Displaying Graphs in the Touch Screen Environment

In Section 11.2 we demonstrated the integration of our C2DShapes class with gesture functions and the touch screen environment. As we concluded our introductory material in Chapter 9, we extended the use of classes to plotting and displaying graphs using a class structure to manipulate objects representing curves and graphs themselves. In the same way, we now conclude this discussion of gesture and touch screen capability by showing how gesture and touch screen ideas can be combined effectively with object-oriented graphing tools. Our final example in Section 11.4 will demonstrate a graphing concept adapted for a Windows tablet application.

### 11.3.1 Extending the Grapher project to the touch screen

This material makes use of class structures introduced in Chapter 9. Before beginning this section, you will want to at least make a brief review of the classes and functions developed there for the manipulation and display of graphs and curves. The first graphing project we discussed in Chapter 9 was called Grapher. We have brought this project into the touch screen environment with the demonstration project in the folder Chap11\4_TouchGrapher. If you build and execute TouchGrapher you will see an initial graph plus start-up information confirming that touch input is available along with a few prompts for possible user inputs. Figure 11.5 shows the program window and its sample graph after a mouse click has cleared the start-up information. Gestures for a two finger tap and for press and tap will change the display of the graph. The zoom gesture is also active so that a pinch or zoom will shrink or expand the graph size.

The capabilities provided by the classes CGraphics and CCurves have been used for the interactive and touch screen display of the graph. The

![](img/38091df2d0fa8b61e4b8117934be7c84_456_0.png)

first step in exploring the project is to consider its OnNewDocument function shown in Table 11.14. Here the JustStarting variable is set to begin the first of the added coding in line 07. The for loop of lines 10–13 defines the data for the sine curve at the center of Figure 11.5. Line 14 then uses that data to describe the Curve1 object. In a similar way, lines 16–20 define the Curve 2 object which is the growing sine curve in Figure 11.5. The graph itself is described at the end of OnNewDocument where lines 21 and 22 establish the range of x and y values and line 23 positions and sizes the graph in pixel coordinates. GraphA is then defined as an object by line 24.

| Line | Code |
|------|------|
| 01 | /* This is a listing of OnNewDocument */ |
| 02 | BOOL CTouchGrapherDoc::OnNewDocument() |
| 03 | { |
| 04 | if (!CDocument::OnNewDocument()) return FALSE; |
| 05 | // TODO: add reinitialization code here |
| 06 | // (SDI documents will reuse this document) |
| 07 | JustStarting = "Yes"; |
| 08 | double xPlot[500]; double yPlot[500]; |
| 09 | int nPoints = 100; int i; |
| 10 | for (i = 0; i < nPoints; i++) { |
| 11 | xPlot[i] = -250 + 5 * i; |
