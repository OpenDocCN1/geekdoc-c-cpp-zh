```
(int)(((DateTime.Now - magnetizationStartDate).TotalMilliseconds * 100) / 2000.0);
        }
    }
    else
    {
        Canvas.SetLeft(impostor, impostorPosition.X - impostor.ActualWidth / 2);
        Canvas.SetTop(impostor, impostorPosition.Y);
    }

    if (isMagnetized)
    {
        lastKnownPosition = vector2;
        previousMagnetizedElement = nearestElement;
    }
    else
    {
        MouseInterop.ControlMouse((int)((vector2.X - lastKnownPosition.Value.X) * Screen.
        PrimaryScreen.Bounds.Width * GlobalSmooth), (int)((vector2.Y - lastKnownPosition.Value.Y) *
        Screen.PrimaryScreen.Bounds.Height * GlobalSmooth), isClicked);
        lastKnownPosition = vector2;
    }

    previousDepth = joint.Position.Z;
    clickGestureDetected = false;
}
```

The intent here is to track the position of each corner and the relative distance of the corners to the cursor. If a control is near the cursor (meaning at a distance lesser than the *MagneticRange* property), the cursor is moved to the center of the control and the progression value of the impostor is updated, indicating that a click is in progress.

# Simulating a click

You also need to change the *ImpostorCanvas* property to handle the *OnProgressionCompleted* of the impostor (to raise a click):

```
using System.Windows.Automation.Peers;
using System.Windows.Automation.Provider;

public Canvas ImpostorCanvas
{
    set
    {
        if (value == null)
        {
            if (impostorCanvas != null)
            impostorCanvas.Children.Remove(impostor);

            impostor.OnProgressionCompleted -= impostor_OnProgressionCompleted;

            impostor = null;
            rootVisual = null;
            return;
        }

        impostorCanvas = value;
        rootVisual = impostorCanvas.Parent as Visual;
}
```