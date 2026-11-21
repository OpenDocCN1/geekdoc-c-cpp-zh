For example, suppose you want to create the illusion of a flipping coin. If you create an ellipse that starts as a circle and continues to become flatter until it is just a line, it appears to be a coin that changes from a full front view to a side view. Figure 18-44 shows a sequence of images. As you watch the screen, an Ellipse's height transitions from its original height down to 0 in a few seconds.

![](bbox=[0.01, 0.23, 0.92, 0.44])

Figure 18-44 Execution of the FlippingEllipse project

You start to create the flipping coin demonstration program by creating an Ellipse, as shown in Figure 18-45.

```
```xml
<Grid>
<Ellipse
    Name="flippingEllipse"
    Width="100"
    Height="100"
    Fill="Black">
</Ellipse>
</Grid>
```
```

Figure 18-45 Defining an Ellipse in a Grid

You add a Triggers collection to the object you want to animate. The collection can contain an EventTrigger that names an event that starts animation. For example, the animation might begin when the user releases a clicked button; if so, you would write the following EventTrigger code:

```
`<EventTrigger RoutedEvent="Ellipse.MouseUp">`
```

To begin an animation as soon as the animated object is loaded, you can declare the EventTrigger RoutedEvent to be the Loaded event, as shown in the shaded code in Figure 18-46.

**NOTE** A RoutedEvent is a type of event that can occur on more than one listeners rather than just on the object that raised the event.