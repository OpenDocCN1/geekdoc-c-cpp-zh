+   4. Create a DoubleAnimation that varies the width of the Ellipse from 50 to 200 for two seconds.

```
<DoubleAnimation
    Storyboard.TargetName="anEllipse"
    Storyboard.TargetProperty="Width"
    From="50"
    To="200"
    Duration="0:0:2"
/>
```

+   5. Create a second DoubleAnimation that varies the height of the Ellipse from 50 to 200 for two seconds.

```
<DoubleAnimation
    Storyboard.TargetName="anEllipse"
    Storyboard.TargetProperty="Height"
    From="50"
    To="200"
    Duration="0:0:2"
/>
```

+   6. Create a ColorAnimation that varies the color of the Ellipse from yellow to red for two seconds.

```
<ColorAnimation
    Storyboard.TargetName="aSolidColorBrush"
    Storyboard.TargetProperty="Color"
    From="Yellow"
    To="Red"
    Duration="0:0:2"
/>
```

+   7. Add the end tags for each element of the XAML code that was started:

```
</Storyboard>
</BeginStoryboard>
</EventTrigger>
</Ellipse.Triggers>
</Ellipse>
```

+   8. Save the project and execute it. The application displays a small yellow circle. When you place your mouse over it, it grows to a large red circle. Experiment using the mouse with the application, especially holding it near the border of the ellipse. Experiment with altering some of the attributes in the XAML code and observe the effects.

+   9. Dismiss the window and close Visual Studio.