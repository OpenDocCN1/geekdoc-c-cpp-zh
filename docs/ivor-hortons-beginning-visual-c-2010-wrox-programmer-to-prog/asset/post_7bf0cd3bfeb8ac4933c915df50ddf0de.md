
```
CBrush* pOldBrush = (CBrush*)pDC->SelectStockObject( NULL_BRUSH );

// draw something...

pDC->SelectObject( pOldBrush ); // Restore the old brush
```

You’ll be using this pattern in an example later in the chapter.

## DRAWING GRAPHICS IN PRACTICE

You now know how to draw lines and arcs, so it’s about time to consider how the user is going to define what he or she wants drawn in Sketcher. In other words, you need to decide how the user interface is going to work.

Because the Sketcher program is to be a sketching tool, you don’t want the user to bother about coordinates. The easiest mechanism for drawing is using just the mouse. To draw a line, for instance, the user could position the cursor and press the left mouse button where he or she wanted the line to start, and then define the end of the line by moving the cursor with the left button held down. It would be ideal if you could arrange for the line to be continuously drawn as the cursor was moved with the left button down (this is known as “rubber-banding” to graphic designers). The line would be fixed when the left mouse button was released. This process is illustrated in Figure 16-6.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1000_0.png)

FIGURE 16-6

You could allow circles to be drawn in a similar fashion. The first press of the left mouse button would define the center, and as the cursor was moved with the button down, the program would track it. The circle would be continuously redrawn, with the current cursor position defining a point on the circumference of the circle. Like the line, the circle could be fixed when the left mouse button was released. You can see this process illustrated in Figure 16-7.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1001_0.png)

FIGURE 16-7

You can draw a rectangle as easily as you draw a line, as illustrated in Figure 16-8.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1001_1.png)

FIGURE 16-8

The first point is defined by the position of the cursor when the left mouse button is pressed. This is one corner of the rectangle. The position of the cursor when the mouse is moved with the left button held down defines the diagonal opposite corner of the rectangle. The rectangle actually stored is the last one defined when the left mouse button is released.

A curve is somewhat different. An arbitrary number of points may define a curve. The mechanism you'll use is illustrated in Figure 16-9.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1002_0.png)

FIGURE 16-9

As with the other shapes, the first point is defined by the cursor position when the left mouse button is pressed. Successive positions recorded when the mouse is moved are connected by straight line segments to form the curve, so the mouse track defines the curve to be drawn.

Now that you know how the user is going to define an element, clearly, the next step in understanding how to implement this process is to get a grip on how the mouse is programmed.

## PROGRAMMING FOR THE MOUSE

To be able to program the drawing of shapes in the way that I have discussed, you need to focus on how the mouse will be used:

- Pressing a mouse button signals the start of a drawing operation.
- The location of the cursor when the mouse button is pressed defines a reference point for the shape.
- A mouse movement after detecting that a mouse button has been pressed is a cue to draw a shape, and the cursor position provides a defining point for the shape.
- The mouse button's being released signals the end of the drawing operation and that the final version of the shape should be drawn according to the cursor position.

As you may have guessed, all this information is provided by Windows in the form of messages sent to your program. The implementation of the process for drawing lines and circles consists almost entirely of writing message handlers.

## Messages from the Mouse

When the user of our program is drawing a shape, he or she will interact with a particular document view. The view class is, therefore, the obvious place to put the message handlers for the mouse. Right-click the `CSketchView` class name in Class View and then display its properties window by selecting Properties from the context menu. If you then click the messages button (wait for the button tooltips to display if you don't know which it is) you'll see the list of message IDs for the standard Windows messages sent to the class, which are prefixed with `WM_` (see Figure 16-10).

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1003_0.png)

FIGURE 16-10

You need to know about the following three mouse messages at the moment:

| MESSAGE | DESCRIPTION |
|---|---|
| WM_LBUTTONDOWN | A message occurs when the left mouse button is pressed. |
| WM_LBUTTONUP | A message occurs when the left mouse button is released. |
| WM_MOUSEMOVE | A message occurs when the mouse is moved. |

These messages are quite independent of one another and are being sent to the document views in your program even if you haven't supplied handlers for them. It's quite possible for a window to receive a `WM_LBUTTONUP` message without having previously received a `WM_LBUTTONDOWN` message. This can happen if the button is pressed with the cursor over another window and the cursor is then moved to your view window before being released, so you must keep this in mind when coding handlers for these messages.

If you look at the list in the Properties window, you'll see there are other mouse messages that can occur. You can choose to process any or all of the messages, depending on your application requirements. Let's define in general terms what we want to do with the three messages we are currently interested in, based on the process for drawing lines, rectangles, and circles that you saw earlier.

### WM_LBUTTONDOWN

This starts the process of drawing an element. You should do the following:

1. Note that the element-drawing process has started.
2. Record the current cursor position as the first point for defining an element.

### WM_MOUSEMOVE

This is an intermediate stage in which you want to create and draw a temporary version of the current element, but only if the left mouse button is down. Complete the following steps:

1. Check that the left button is down.
2. If it is, delete any previous version of the current element that was drawn.
3. If it isn't, then exit.
4. Record the current cursor position as the second defining point for the current element.
5. Cause the current element to be drawn using the two defining points.

### WM_LBUTTONUP

This indicates that the process for drawing an element is finished. All that you need to do is as follows:

1. Store the final version of the element defined by the first point recorded, together with the position of the cursor when the button is released for the second point.
2. Record the end of the process of drawing an element.

Now you are ready to generate handlers for these three mouse messages.

### Mouse Message Handlers

You can create a handler for one of the mouse messages by clicking the ID to select it in the Properties window for the view class and then selecting the down arrow in the adjacent column position; try selecting <add> OnLButtonUp for the WM_LBUTTONUP message, for example. Repeat the process for each of the messages WM_LBUTTONDOWN and WM_MOUSEMOVE. The functions generated in the CSketcherView class are OnLButtonDown(), OnLButtonUp(), and OnMouseMove(). You don't get the option of changing the names of these functions, because you're adding overrides for versions that are already defined in the base class for the CSketcherView class. Now, we can look at how you implement these handlers.

You can start by looking at the WM_LBUTTONDOWN message handler. This is the skeleton code that's generated:

```
void CSketcherView::OnLButtonDown(UINT nFlags, CPoint point)
{
  // TODO: Add your message handler code here and/or call default

  CView::OnLButtonDown(nFlags, point);
}
```
