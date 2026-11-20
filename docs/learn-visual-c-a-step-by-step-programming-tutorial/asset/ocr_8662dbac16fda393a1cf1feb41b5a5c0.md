# Mouse Events

In Chapter 8, we learned about the graphics object, the rectangle structure and many drawing methods. We learned how to draw lines, rectangles, ellipses and pie segments. We learned how to incorporate these drawing elements into methods for line charts, bar charts and pie charts. Everything drawn with these elements was static; there was no user interaction. We set the parameters in code and drew our shapes or plots. We (the users) just sat there and watched pretty things appear.

In this chapter, the user becomes involved. To provide user interaction with an application, we can use the mouse as an interface for drawing graphics with Visual C#. To do this, we need to understand mouse events. Mouse events are similar to control events. Certain event methods are invoked when certain mouse actions are detected. Here, we see how to use mouse events for drawing on forms and panel controls.

We've used the mouse to click on controls in past applications. For example, we've written code for many button control Click events. To use the mouse for drawing purposes, however, a simple click event is not sufficient. We need to know not only that a control was clicked, but also need to know where it was clicked to provide a point to draw to. The mouse event that provides this information is the MouseDown event. The MouseDown event method is triggered whenever a mouse button is pressed while the mouse cursor is over a control. The form of this method is:

```
private void controlName_MouseDown(object sender, MouseEventArgs e) {
}
```

The arguments are:

+   - **sender**: Control clicked to invoke method
+   - **e**: Event handler revealing which button was clicked and the coordinate of mouse cursor when button was pressed.

We are interested in three properties of the event handler e:

+   - **e.Button**: Mouse button pressed. Possible values are: MouseButtons.Left, MouseButtons.Center, MouseButtons.Right
+   - **e.X**: X coordinate of mouse cursor when mouse was clicked
+   - **e.Y**: Y coordinate of mouse cursor when mouse was clicked

In drawing applications, the MouseDown event is used to initialize a drawing process. The point clicked is used to start drawing a line and the button clicked is often used to select line color.

Another common task for drawing with the mouse is moving the mouse while holding down a mouse button. The mouse event that provides this information is the MouseMove event. The MouseMove event is continuously triggered whenever the mouse is being moved over a control. The form of this method is:

```
private void controlName_MouseMove(object sender, MouseEventArgs e) {
```