```
// If a control is at a sufficient distance
if ((minDistance < MagneticRange || isMagnetized)
{
    // Magnetic control found
    // var position =
    nearestElement.TransformToAncestor(rootVisual).Transform(new Point(0, 0));

    Canvas.SetLeft(impostor, position.X +
    nearestElement.ActualWidth / 2 - impostor.ActualWidth / 2);
    Canvas.SetTop(impostor, position.Y + nearestElement.ActualHeight / 2);
    lastKnownPosition = vector2;

    if ((isMagnetized || previousMagnetizedElement != nearestElement)
    {
        isMagnetized = true;
        magnetizationStartDate = DateTime.Now;
    }
    else
    {
        impostor.Progression =
        (int)((DateTime.Now - magnetizationStartDate).TotalMilliseconds * 100) / 2000.0;
    }
    else
    {
        Canvas.SetLeft(impostor, impostorPosition.X - impostor.ActualWidth / 2);
        Canvas.SetTop(impostor, impostorPosition.Y);
    }

    if ((isMagnetized)
    {
        lastKnownPosition = vector2;
        previousMagnetizedElement = nearestElement;
    }
    else
    {
        MouseInterop.ControlMouse((int)
        ((vector2.X - lastKnownPosition.Value.X) * Screen.PrimaryScreen.Bounds.Width * GlobalSmooth),
        (int)((vector2.Y - lastKnownPosition.Value.Y)
        * Screen.PrimaryScreen.Bounds.Height * GlobalSmooth), isClicked);
        lastKnownPosition = vector2;
    }

    previousDepth = joint.Position.Z;
    clickGestureDetected = false;
    }
}
```

You now have everything you need to create a Kinect-ready application. Using these new controls and tools, you can introduce a more adapted user interface that takes into account the precision available when working with the Kinect sensor.