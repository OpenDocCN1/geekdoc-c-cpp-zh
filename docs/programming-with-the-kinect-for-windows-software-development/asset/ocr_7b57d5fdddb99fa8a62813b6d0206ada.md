```
// Remove too old positions
if (Entries.Count > windowsSize)
{
    Entry entryToRemove = Entries[0];

    if (DisplayCanvas != null)
    {
        DisplayCanvas.Children.Remove(entryToRemove.DisplayEllipse);
    }

    Entries.Remove(entryToRemove);
}
// Look for gestures
    LookForGesture();
}

protected abstract void LookForGesture();

protected void RaiseGestureDetected(string gesture)
{
    // Too close?
    if (DateTime.Now.Subtract(lastGestureDate).TotalMilliseconds >
MinimalPeriodBetweenGestures)
    {
        if (OnGestureDetected != null)
        OnGestureDetected(gesture);
    }
    lastGestureDate = DateTime.Now;
}

    Entries.ForEach(e=>
    {
        if (DisplayCanvas != null)
        DisplayCanvas.Children.Remove(e.DisplayEllipse);
    });
    Entries.Clear();
}
}
}
```

# Detecting linear gestures

Inheriting from the GestureDetector class, you are able to create a class that will scan the recorded positions to determine if all the points follow a given path. For example, to detect a swipe to the right, you must do the following:

+   - Check that all points are in progression to the right (x axis).
+   - Check that all points are not too far from the first one on the y and z axes.
+   - Check that the first and the last points are at a good distance from each other.
+   - Check that the first and last points were created within a given period of time.