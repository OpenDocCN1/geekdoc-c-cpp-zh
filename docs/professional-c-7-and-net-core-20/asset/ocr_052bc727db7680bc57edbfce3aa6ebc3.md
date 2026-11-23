to an EventTrigger. The event trigger is fired when the ellipse is loaded. BeginStoryboard is a trigger action that begins the storyboard. With the storyboard, a DoubleAnimation element is used to animate the ScaleX, ScaleY, TranslateX, and TranslateY properties of the CompositeTransform class. The animation changes the horizontal scale to 5 and the vertical scale to 3 within ten seconds (code file Animation/SimpleAnimation.xaml):

```
<Ellipse x:Name="ellipse1" Width="100" Height="40"
HorizontalAlignment="Left" VerticalAlignment="Top"
<Ellipse.Fill>
<SolidColorBrush Color="Green" />
</Ellipse.Fill>
</Ellipse>
<Ellipse.RenderTransform>
<CompositeTransform ScaleX="1" ScaleY="1" TranslateX="0" TranslateY="0" />
</Ellipse.RenderTransform>
<Ellipse.Triggers>
<EventTrigger>
<BeginStoryboard>
<Storyboard>
<DoubleAnimation Duration="0:0:10" To="5"
Storyboard.TargetName="ellipse1"
Storyboard.TargetProperty=
"(UIElement.RenderTransform).(CompositeTransform.ScaleX)" />
<DoubleAnimation Duration="0:0:10" To="3"
Storyboard.TargetName="ellipse1"
Storyboard.TargetProperty=
"(UIElement.RenderTransform).(CompositeTransform.ScaleY)" />
<DoubleAnimation Duration="0:0:10" To="400"
Storyboard.TargetName="ellipse1"
Storyboard.TargetProperty=
"(UIElement.RenderTransform).(CompositeTransform.TranslateX)" />
<DoubleAnimation Duration="0:0:10" To="200"
Storyboard.TargetName="ellipse1"
Storyboard.TargetProperty=
"(UIElement.RenderTransform).(CompositeTransform.TranslateY)" />
<ColorAnimation Duration="0:0:10" To="Red"
Storyboard.TargetName="ellipse1"
Storyboard.TargetProperty=
"(Ellipse.Fill).(SolidColorBrush.Color)" />
</Storyboard>
</BeginStoryboard>
</EventTrigger>
</Ellipse.Triggers>
</Ellipse>
```

Using ScaleTransform and TranslateTransform results in animations accessing the collection of the TransformGroup and accessing the ScaleX, ScaleX, X, and Y properties by using an indexer:

```
<DoubleAnimation Duration="0:0:10" To="5" Storyboard.TargetName="ellipse1"
Storyboard.TargetProperty=
"(UIElement.RenderTransform).Children[0].(ScaleTransform.ScaleX)" />
<DoubleAnimation Duration="0:0:10" To="3" Storyboard.TargetName="ellipse1"
Storyboard.TargetProperty=
"(UIElement.RenderTransform).Children[0].(ScaleTransform.ScaleY)" />
<DoubleAnimation Duration="0:0:10" To="400" Storyboard.TargetName="ellipse1"
Storyboard.TargetProperty=
"(UIElement.RenderTransform).Children[1].(TranslateTransform.X)" />
<DoubleAnimation Duration="0:0:10" To="200" Storyboard.TargetName="ellipse1"
Storyboard.TargetProperty=
"(UIElement.RenderTransform).Children[1].(TranslateTransform.Y)" />
```

Instead of using the indexer within the transformation group it would also be possible to access the ScaleTransform element by its name. The following code simplifies the name of the property: