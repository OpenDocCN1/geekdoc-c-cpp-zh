```
if ((vector2 - lastKnownPosition.Value).Length > 0.1f)
{
    impostor.Progression = 0;
    isMagnetized = false;
    previousMagnetizedElement = null;
}

// Looking for nearest magnetic control
float mindistance = float.MaxValue;
FrameworkElement nearestElement = null;
var impostorPosition =
    new Vector2((float)(vector2.X * impostorCanvas.ActualWidth),
        (float)(vector2.Y * impostorCanvas.ActualHeight));

foreach (FrameworkElement element in MagneticsControl)
{
    // Getting the four corners
    var position = element.TransformToAncestor(rootVisual).Transform(new Point(0, 0));
    var p1 = new Vector2((float)position.X, (float)position.Y);
    var p2 = new Vector2((float)(position.X + element.ActualWidth), (float)position.Y);
    var p3 = new Vector2((float)(position.X + element.ActualWidth), (float)(position.Y +
        element.ActualHeight));
    var p4 = new Vector2((float)position.X, (float)(position.Y + element.ActualHeight));

    // Minimal distance
    float previousMinDistance = minDistance;
    minDistance = Math.Min(minDistance, (impostorPosition - p1).Length);
    minDistance = Math.Min(minDistance, (impostorPosition - p2).Length);
    minDistance = Math.Min(minDistance, (impostorPosition - p3).Length);
    minDistance = Math.Min(minDistance, (impostorPosition - p4).Length);

    if (minDistance != previousMinDistance)
    {
        nearestElement = element;
    }
}

// If a control is at a sufficient distance
if (minDistance < MagneticRange || isMagnetized)
{
    // Magnetic control found
    var position =
nearestElement.TransformToAncestor(rootVisual).Transform(new Point(0, 0));

    Canvas.SetLeft(impostor, position.X + nearestElement.ActualWidth / 2 -
        impostor.CanvasWidth / 2);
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
```