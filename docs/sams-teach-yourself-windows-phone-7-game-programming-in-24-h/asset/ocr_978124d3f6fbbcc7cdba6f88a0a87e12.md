To use gesture input, we have to enable it, because gesture input is not automatic. There are obvious problems with input if all gestures are enabled by default, because the game will behave erratically with flic gestures in a game using a lot of “drag”-style input to move and interact with the game. Even the simplest of arcade-style or puzzle games will interpret some dragging of the finger across the screen for input, and this could be misinterpreted as a flick if the intended movement is too fast. To enable both tap and flick gestures, add this line to the constructor, Game1(), or LoadContent():

```
TouchPanel.EnabledGestures = GestureType.Tap | GestureType.Flick;
```

A simple example can be added to the Update() method of the Touch Demo to see how it works. Note that the first condition is required. Trying to read a gesture when none is available will cause an exception!

```
if (TouchPanel.IsGestureAvailable)
{
    GestureSample gesture = TouchPanel.ReadGesture();
    if (gesture.GestureType == GestureType.Tap)
    {
        position = new Vector2(gesture.Position.X - size.X / 2,
            gesture.Position.Y - size.Y / 2);
    }
}
```

Running this code, you might be surprised to find that the tap gesture is more like a mouse click-and-release event. Click-dragging does not produce the gesture! You can see for yourself by commenting out the touch input code in the Touch Demo program, and running just the gesture code instead. If you’re really interested in gesture input, a real WP7 device is a must-have! The emulator just doesn’t satisfy. If you are doing WP7 development for profit, a dev device or an actual Windows Phone device (with carrier subscription) is a good investment.

# Summary

Touch input can be quite satisfying to a game designer after working with the traditional keyboard and mouse, because it offers the potential for very creative forms of input in a game. Although regular multitouch input will be the norm for most Windows Phone games, the ability to use gestures also might prove to be fun.