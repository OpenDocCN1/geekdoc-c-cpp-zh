```
}
void OnOrientationChanged(Orientation oldOrientation, Orientation newOrientation)
{
    // Shouldn't be necessary, but...
    if (newOrientation == oldOrientation)
        return;

    if (newOrientation == Orientation.Horizontal)
    {
        coldef1.Width = rowdef1.Height;
        coldef2.Width = rowdef2.Height;

        coldef1.MinWidth = this.MinimumSize;
        coldef2.MinWidth = this.MinimumSize;

        coldef1.Height = new GridLength(1, GridUnitType.Star);
        rowdef2.Height = new GridLength(0);

        rowdef1.MinHeight = 0;
        rowdef2.MinHeight = 0;

        thumb.Width = 12;
        thumb.Height = Double.NaN;

        Grid.SetRow(thumb, 0);
        Grid.SetColumn(thumb, 1);

        Grid.SetRow(grid2, 0);
        Grid.SetColumn(grid2, 2);
    }
    else
    {
        rowdef1.Height = coldef1.Width;
        rowdef2.Height = coldef2.Width;

        rowdef1.MinHeight = this.MinimumSize;
        rowdef2.MinHeight = this.MinimumSize;

        coldef1.Width = new GridLength(1, GridUnitType.Star);
        coldef2.Width = new GridLength(0);

        coldef1.MinWidth = 0;
        coldef2.MinWidth = 0;

        thumb.Height = 12;
        thumb.Width = Double.NaN;

        Grid.SetRow(thumb, 1);
        Grid.SetColumn(thumb, 0);

        Grid.SetRow(grid2, 2);
        Grid.SetColumn(grid2, 0);
    }
}
```