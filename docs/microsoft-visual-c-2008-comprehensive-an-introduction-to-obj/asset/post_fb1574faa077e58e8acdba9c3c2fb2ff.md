
For example, suppose you want to create the illusion of a flipping coin. If you create an ellipse that starts as a circle and continues to become flatter until it is just a line, it appears to be a coin that changes from a full front view to a side view. Figure 18-44 shows a sequence of images. As you watch the screen, an Ellipse's height transitions from its original height down to 0 in a few seconds.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_860_0.png)

Figure 18-44 Execution of the FlippingEllipse project

You start to create the flipping coin demonstration program by creating an Ellipse, as shown in Figure 18-45.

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

Figure 18-45 Defining an Ellipse in a Grid

You add a Triggers collection to the object you want to animate. The collection can contain an EventTrigger that names an event that starts animation. For example, the animation might begin when the user releases a clicked button; if so, you would write the following EventTrigger code:

`<EventTrigger RoutedEvent="Ellipse.MouseUp">`

To begin an animation as soon as the animated object is loaded, you can declare the EventTrigger RoutedEvent to be the Loaded event, as shown in the shaded code in Figure 18-46.

**NOTE** A RoutedEvent is a type of event that can occur on more than one listeners rather than just on the object that raised the event.

```xml
<Grid>
<Ellipse
Name="flippingEllipse"
Width="100"
Height="100"
Fill="Black">
<Ellipse.Triggers>
<EventTrigger RoutedEvent="Ellipse.Loaded">
More code will go here.
</Ellipse.Triggers>
</Ellipse>
</Grid>
```

Figure 18-46 Defining the Ellipse's Triggers collection

In moviemaking, a **storyboard** is a series of drawings that depicts the general plot outline of the movie. One way to create animation in WPF is to create a Storyboard object. A Storyboard is a type of container that provides timelines for animation. To apply an animation to an object, you can create a Storyboard and use the TargetName and TargetProperty attributes to specify which object and which of its properties to animate. For example, if you want the height of the flippingEllipse object to be the property that is altered when the ellipse is loaded, enter the following code.

```
Storyboard.TargetName="flippingEllipse"
Storyboard.TargetProperty="Height"
```

Several types of animations are available for a Storyboard to use. Commonly used animations include the following:

- DoubleAnimation to vary a numeric property of an object. For example, to vary the Height, Width, Top, Left, Bottom, Right, StrokeThickness, or Opacity property of an object, you use a DoubleAnimation.
- ColorAnimation to vary the color of an object. For example, to animate a shape to vary between Blue and Red, displaying a transition that uses each color value between the two extremes, you use a ColorAnimation.
- PointAnimation to vary the value of a Point attribute of an object; for example, a point that defines a polygon.

Because the height of the Ellipse must change to give the illusion of a flipping coin, and because the Height property of an Ellipse is a double, you need to use an animation that produces double values. Therefore, you use a DoubleAnimation to create a transition between two doubles.

You can set several DoubleAnimation attributes to various values to achieve a variety of effects. For example:

To specify a starting value for a DoubleAnimation transition, you set its From attribute. To specify its ending value, you set its To attribute. For example, to vary the height of the ellipse from 100 to 0, you code the following:

`From="100" To="0"`

You can also specify a By attribute that indicates a value to add to the starting value.

To specify how long a transition takes, you use the Duration attribute. The duration is set in hours, minutes, and seconds. For example, to set a transition duration of 4 seconds, you code the following:

`Duration="0:0:4"`

If you do not code a value for Duration, it assumes a default value of 1 second.

To specify a waiting period after the trigger event occurs and before the animation should begin, you code a Begin attribute. By default, the value of Begin is "0:0:0".

To make an element's transition perform in both directions, you set its AutoReverse property to True. For example, to cause the ellipse height to go from 200 to 0, and then immediately from 0 to 200 again when the duration is complete, you code the following:

`AutoReverse="True"`

By default, AutoReverse is False.

To make an animation repeat indefinitely, you set its RepeatBehavior to "Forever".

To specify the number of times the animation should repeat, you use a numeric value followed by "x". For example, to repeat an animation two times, you code the following:

`RepeatBehavior="2x"`

To repeat an animation for a specified amount of time, you can designate the time span. For example, to repeat an animation for one minute, you code the following:

`RepeatBehavior="0:1:0"`

If you do not set a RepeatBehavior value, the animation plays one time.

Figure 18-47 shows the complete code that animates an Ellipse, varying its height from 100 to 0 and back again, taking four seconds for each transition, and repeating forever. The new code is shaded.

The complete project that contains the code shown in Figure 18-47 is stored on your Student Disk as FlippingEllipse.

You do not need to set properties for the Ellipse in the fifth line of code in Figure 18-47 because the Height is varied from 200 to 0 in the animation. That initial assignment is omitted from the code with no difference in the outcome.

```xml
<Grid>
    <Ellipse
        Name="flippingEllipse"
        Width="100"
        Height="100"
        Fill="Black">
        <Ellipse.Triggers>
            <EventTrigger RoutedEvent="Ellipse.Loaded">
                <BeginStoryboard>
                    <Storyboard>
                        <DoubleAnimation
                            Storyboard.TargetName="flippingEllipse"
                            Storyboard.TargetProperty="Height"
                            From="100"
                            To="0"
                            Duration="0:0:4"
                            AutoReverse="True"
                            RepeatBehavior="Forever" />
                    </Storyboard>
                </BeginStoryboard>
            </EventTrigger>
        </Ellipse.Triggers>
    </Ellipse>
</Grid>
```

Figure 18-47 Code that creates a flipping ellipse

## TWO TRUTHS AND A LIE: CREATING ANIMATION

- 1. WPF provides tools that help you time the transitions of animated images from an original appearance to a final one, without requiring you to create every image that falls between them.
- 2. You add a Triggers collection to the object you want to animate. The collection can contain an EventTrigger that names an event that starts animation.
- 3. To apply an animation to an object in WPF, you create a series of separate images and access them in sequence using an ImageBrush.

The lie is statement #3. To apply an animation to an object you can create a Storyboard and use the TargetName and TargetProperty attributes to specify which object and which of its properties to animate.

## YOU DO IT

## CREATING IDENTICAL SHAPES USING XAML AND C#

In the next steps, you will create a Rectangle Shape using XAML. Then you will create the same Rectangle using C#. When you develop projects, you will frequently have the choice of which tool to use.

### To create a Rectangle using XAML:

- 1. Open a new WPF project in Visual Studio and name it MyRectangle, as shown in Figure 18-48.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_864_0.png)

Figure 18-48 Opening the MyRectangle project in Visual Studio

- 2. In the XAML code area, locate the <Grid> and </Grid> tags. Within the <Grid> tag, designate a background color as follows: <Grid Background="Yellow">

![](img/eb7f478c8faf5839c481ed4df6f56c8b_864_1.png)

Figure 18-49 Output of the MyRectangle project

- 3. Between the <Grid> tags, add the following code that creates a rectangle:

```xml
<Rectangle
Width="80"
Height="120"
StrokeThickness="3"
Stroke="Black"
Fill="Red"
/>
```

- 4. Execute the program. You see a red rectangle on a yellow background like the one in Figure 18-49.
