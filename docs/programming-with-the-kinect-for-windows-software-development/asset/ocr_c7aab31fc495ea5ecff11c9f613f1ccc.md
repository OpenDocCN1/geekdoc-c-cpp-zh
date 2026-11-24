```
GetCoordinates(centerID, joints, out centerX, out centerY);

const double diameter = 8;

Ellipse ellipse = new Ellipse
{
    Width = diameter,
    Height = diameter,
    HorizontalAlignment = HorizontalAlignment.Left,
    VerticalAlignment = VerticalAlignment.Top,
    StrokeThickness = 4.0,
    Stroke = new SolidColorBrush(Colors.Green),
    StrokeLineJoin = PenLineJoin.Round
};

Canvas.SetLeft(ellipse, centerX - ellipse.Width / 2);
Canvas.SetTop(ellipse, centerY - ellipse.Height / 2);

rootCanvas.Children.Add(ellipse);
}
```

```
void Trace(JointType sourceID, JointType destinationID, JointCollection joints)
{
    Float sourceX;
    Float sourceY;

    GetCoordinates(sourceID, joints, out sourceX, out sourceY);

    Float destinationX;
    Float destinationY;

    GetCoordinates(destinationID, joints, out destinationX, out destinationY);

    Line line = new Line
    {
        X1 = sourceX,
        Y1 = sourceY,
        X2 = destinationX,
        Y2 = destinationY,
        HorizontalAlignment = HorizontalAlignment.Left,
        VerticalAlignment = VerticalAlignment.Top,
        StrokeThickness = 4.0,
        Stroke = new SolidColorBrush(Colors.Green),
        StrokeLineJoin = PenLineJoin.Round
    };

    rootCanvas.Children.Add(line);
}
```

The main point to remember here is that WPF shapes (Line or Ellipse) are created to represent parts of the skeleton. After the shape is created, it is added to the canvas.