You can draw lines, circles, rectangles, and curves in any of the four colors the program supports. A typical window is shown in Figure 14-17.

![](bbox=[0.155, 0.175, 0.63, 0.535])

FIGURE 14-17

Try experimenting with the user interface. Note that you can move the window around and that the elements are drawn automatically if you expose them after they are hidden. However, all is not as it should be. If you try drawing a shape while dragging the cursor outside the client view area, you'll notice some peculiar effects. Outside the view window, you lose track of the mouse, which stops the rubber-banding mechanism from working while the cursor is not in the client area. What's going on?

# # Capturing Mouse Messages

The problem is caused by Windows sending the mouse messages to the window under the cursor. As soon as the cursor leaves the client area of the application view, the WM_MOUSEMOVE messages are being sent elsewhere. You can fix this with the aid of some inherited members of the CSketchView class.

The view class inherits the SetCapture() function from CWnd. You call this function to tell Windows that you want your view window to receive all mouse messages until such time as you say otherwise. This is referred to as capturing the mouse. You can stop capturing the mouse by calling another inherited function, ReleaseCapture().