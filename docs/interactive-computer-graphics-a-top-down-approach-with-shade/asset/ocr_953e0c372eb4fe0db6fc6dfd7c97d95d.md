![](bbox=[0.06, 0.12, 0.43, 0.31])

# FIGURE 3.62 Computation of the plane of rotation.

the approximation

sin θ ≈ θ.

We can implement the virtual trackball through use of the idle, motion, and mouse callbacks in GLUT. We can think of the process in terms of three logical variables, or flags, that control the tracking of the mouse and of the display redrawing. These are set initially as follows:

```
bool trackingMouse = false;
bool trackballMove = false;
bool redrawContinue = false;
```

If redrawContinue is true, the idle function posts a redisplay. If trackingMouse is true, we update the trackball position as part of the motion callback. If trackballMove is true, we update the rotation matrix that we use in our display routine.

The changes in these variables are controlled through the mouse callback. When we push a mouse button—either a particular button or any button, depending on exactly what we want—we start updating the trackball position by initializing it, and then letting the motion callback update it and post redisplayes in response to changes in the position of the mouse. When the mouse button is released, we stop tracking the mouse. We can use the two most recent mouse positions to define a velocity vector so that we can continually update the rotation matrix. Thus, once the mouse button is released, the object will continue to rotate at a constant velocity—an effect that we