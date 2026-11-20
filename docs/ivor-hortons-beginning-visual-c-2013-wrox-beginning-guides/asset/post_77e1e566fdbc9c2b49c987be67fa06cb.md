
childGrid->RenderTransformOrigin = Point(0.5, 0.5); // Center of object
childGrid->RenderTransform = scaleTransform;
}
}

This iterates over all the children of cardGrid that are the outer Grid elements. The scaling for the inner Grid element that houses the shapes needs to be different, depending on whether the game is displayed in landscape or portrait orientation. You define the height and width of the inner to be 80% of the ratio of the outer and inner Grid heights in landscape, or the ratio of the widths in portrait orientation. Scaling is achieved using a ScaleTransform object. The ScaleTransform class is defined in the Windows::UI::Xaml::Media namespace. The ScaleX and ScaleY property values specify a scaling factor to be applied in the x and y directions. You apply the scaling transform by defining the RenderTransform property value for childGrid to be the ScaleTransform object that you created. The RenderTransform property value specifies a transformation that is to be applied when childGrid is rendered along with its children. The transform is applied relative to the origin that is specified by the RenderTransformOrigin property value, where a value of 0.0 is the top-left corner of the element and 1,1 is the bottom-right corner.

The RenderTransform property is inherited from UIElement, so you can define a transform for any element type that has UIElement as a base and the transform will be applied to the element as well as any child elements when it is rendered. The transform can do other things to an element. Setting ScaleX to -1 for instance will flip the element about the render transform origin. If you try the game again and rotate to portrait mode it doesn't look good. You can improve this by changing the value of the Width property for the left column to 200:

```
<Grid.ColumnDefinitions>
<ColumnDefinition Width="200"/>
<ColumnDefinition Width="*"/>
</Grid.ColumnDefinitions>
```

Of course there's huge potential for enhancing the game further. I'll finish by introducing one more thing you can do in a Windows Store app.

## TRANSITIONS

Transitions are elements that provide the capability for animation of UI elements. The WinRT types for transition elements are in the Windows::UI::Xaml::Media::Animation namespace. I'll just introduce you to a couple of animations in MemoryTest.

### Application Startup Transitions

The EntranceThemeTransition element provides animation for controls when they are first displayed. When you apply it to an element with children such as cardGrid, the child elements will appear in sequence, rather than all together. This makes the initial presentation of the game window more pleasing. Here's how you can implement an EntranceThemeTransition for cardGrid child elements:

```
<Grid x:Name="cardGrid" Grid.Row="1" Grid.Column="1" Margin="32">
<Grid.RowDefinitions>
<!-- Elements defining the rows... -->
</Grid.RowDefinitions>

<Grid.ColumnDefinitions>
<!-- Elements defining the columns... -->
</Grid.ColumnDefinitions>

<!-- Animate the display of the cards -->
<Grid.ChildrenTransitions>
<TransitionCollection>
<EntranceThemeTransition/>
</TransitionCollection>
</Grid.ChildrenTransitions>

<!-- Child elements defining the cards... -->
</Grid>
```

Grid.ChildrenTransitions is an attached property for a Grid element that is inherited from the Panel class. It has a property value of type TransitionCollection that represents a collection of one or more transitions. Transitions are objects that have Transition as a base class. The Transition class is in the Windows::UI::Xaml::Media::Animation namespace. There is just one element in the TransitionCollection for cardGrid and that is an EntranceThemeTransition. This transition does what you see for elements when they are first displayed. With these additional elements in cardGrid, the cards will animate into view in sequence when the application starts. You can apply this to any element or set of elements to get this behavior when the application is first displayed.

### Storyboard Animations

I hope the second transition I'll introduce will open the door to you exploring more possibilities. I'll apply this transition to the button that shows how to play the game. This is much more complicated than the cardGrid transition because it introduces several elements involved in defining transitions. The transition applies to a transform for the button in the StackPanel element in the game controls grid. The Button element with the Content value "How to Play" will have a child element that specifies the transform. The XAML for the button is now to this:

```
<Button Content="How to Play" FontSize="20" Foreground="Red"
        Background="Gray" BorderBrush="Black" Height="90" Width="150"
        HorizontalAlignment="Center" Tapped="Show_How_Tapped">

<!-- This defines a transform that applies to the button -->
<Button.RenderTransform>
<RotateTransform x:Name="buttonRotate" />
</Button.RenderTransform>
</Button>
```

Button.RenderTransform is an attached property that has a value of type RotateTransform here. The content can be of any type that has Transform as a base, which includes ScaleTransform, SkewTransform, or TranslateTransform. A transform element can be subject to an animation that operates on a property of the transform. In the case of the RenderTransform, you are going to animate the Angle property value, which is the angle through which the element to which the transform applies — the button in this case — is rotated.

The mechanism for animating the Angle property value for the RotateTransform that is applied to the button will be provided by a Storyboard element that controls one or more animations that are specified as its children. You'll define the Storyboard element as a resource for the StackPanel parent of the button. It will be a child of a StackPanel.Resources element, which is an attached property of the StackPanel element.

> NOTE The Resource element that is an attached property value for the StackPanel element is local, but you can also define resources at a global level for your application.

A Storyboard element has child elements that each define an animation. A Storyboard element can control the start time and duration of the animations that are its children through its Duration and BeginTime property values, and the child elements can also specify these properties independently. You are going to keep it very simple and just apply one animation. This will be a DoubleAnimation element that can animate any property value of type double. This animation varies the value to which it applies linearly between two limits. You specify the range by the From and To property values for the DoubleAnimation element. You specify the time over which the variation will occur by its Duration property value, which is of the form "hh:mm:ss[.fractional second]" where hh is from 0 to 23 hours, mm is from 0 to 59 minutes, and ss is from 0 to 59 seconds and you can optionally specify fractions of a second. You specify the BeginTime value in the same way. The BeginTime property value is the delay before the animation starts.

Here's the complete set of XAML for the grid element that contains the buttons, including the animation:

```
<!-- Game controls -->
<Grid Grid.Row="1" Grid.RowSpan="2" Background="Bisque" Margin="0,10,0,0">
<Grid.RowDefinitions>
<RowDefinition Height="1*" />
<RowDefinition Height="1*" />
</Grid.RowDefinitions>
<Button Grid.Row="0" Content="Start" FontSize="32" Foreground="Red" Background="Gray" BorderBrush="Black" Height="90" Width="150" HorizontalAlignment="Center" VerticalAlignment="Center" Tapped="Start_Tapped" />
<StackPanel x:Name="ButtonPanel" Grid.Row="1">
<!-- This Child element contains resources that can be used in the panel -->
<StackPanel.Resources>
<!-- This defines one or more animations as a resource.
The value for x:Name is the name you use in C++ to start
the animation.
-->
<Storyboard x:Name="playButtonTurn">
<!-- This defines an animation that will start 5 seconds after
the animation is initiated. The animation and its reverse
will each last 3 seconds.
```
