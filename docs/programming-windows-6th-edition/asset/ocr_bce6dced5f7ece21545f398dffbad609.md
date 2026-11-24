```
Text = (x / 96).ToString("F0"),
FontSize = RULER_WIDTH - 2
};
txtblk.Measure(new Size());
Canvas.SetLeft(txtblk, RULER_WIDTH + x - txtblk.ActualWidth / 2);
Canvas.SetTop(txtblk, 0);
rulerCanvas.Children.Add(txtblk);
}

// Tick marks every 1/8"
else
{
    Line line = new Line
    {
        X1 = RULER_WIDTH + x,
        Y1 = x % 48 == 0 ? 2 : 4,
        X2 = RULER_WIDTH + x,
        Y2 = x % 48 == 0 ? 2 : RULER_WIDTH - 2 : RULER_WIDTH - 4,
        Stroke = this.Foreground,
        StrokeThickness = 1
    };
    rulerCanvas.Children.Add(line);
}

// Heavy line underneath the tick marks
Line topline = new Line
{
    X1 = RULER_WIDTH - 1,
    Y1 = RULER_WIDTH - 1,
    X2 = rulerCanvas.ActualWidth,
    Y2 = RULER_WIDTH - 1,
    Stroke = this.Foreground,
    StrokeThickness = 2
};
rulerCanvas.Children.Add(topline);

// Ruler down the left side
for (double y = 0; y < gridLinesGrid.ActualHeight - RULER_WIDTH; y += 12)
{
    // Numbers every inch
    if (y > 0 && y % 96 == 0)
    {
        TextBlock txtblk = new TextBlock
        {
            Text = (y / 96).ToString("F0"),
            FontSize = RULER_WIDTH - 2,
        };

        txtblk.Measure(new Size());
        Canvas.SetLeft(txtblk, 2);
        Canvas.SetTop(txtblk, RULER_WIDTH + y - txtblk.ActualHeight / 2);
        rulerCanvas.Children.Add(txtblk);
    }
}
```