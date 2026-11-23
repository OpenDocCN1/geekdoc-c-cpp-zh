
```
<Trigger Property="IsMouseOver" Value="True">
<Trigger.EnterActions>
<BeginStoryboard>
<Storyboard>
<DoubleAnimation Duration="0:0:0.3" AutoReverse="True"
Storyboard.TargetProperty="(Rectangle.StrokeThickness)"
Storyboard.TargetName="outline" By="1.2" />
</Storyboard>
</BeginStoryboard>
</Trigger.EnterActions>
</Trigger>
</ControlTemplate.Triggers>
</ControlTemplate>
<Setter.Value>
<Setter>
<Style>
<Window.Resources>
<Grid>
<Button Style="{StaticResource AnimatedButtonStyle}" Width="200"
Height="100" Content="Click Me!" />
</Grid>
</Window>
```

The following table describes what you can do with a timeline.

| TIMELINE PROPERTIES | DESCRIPTION |
| :--- | :--- |
| AutoReverse | Use this property to specify whether the value that is animated should return to its original value after the animation. |
| SpeedRatio | Use this property to transform the speed at which an animation moves. You can define the relation in regard to the parent. The default value is 1; setting the ratio to a smaller value makes the animation move slower, setting the value greater than 1 makes it move faster. |
| BeginTime | Use this to specify the time span from the start of the trigger event until the moment the animation starts. You can specify days, hours, minutes, seconds, and fractions of seconds. This might not be real time, depending on the speed ratio. For example, if the speed ratio is set to 2, and the beginning time is set to six seconds, the animation will start after three seconds. |
| AccelerationRatio DecelerationRatio | An animation's values need not be changed in a linear way. You can specify an AccelerationRatio and DecelerationRatio to define the impact of acceleration and deceleration. The sum of both values must not be greater than 1. |
| Duration | Use this property to specify the length of time for one iteration of the animation. |
| RepeatBehavior | Assigning a RepeatBehavior struct to the RepeatBehavior property enables you to define how many times or for how long the animation should be repeated. |
| FillBehavior | This property is important if the parent timeline has a different duration. For example, if the parent timeline is shorter than the duration of the actual animation, setting FillBehavior to Stop means that the actual animation stops. If the parent timeline is longer than the duration of the actual animation, HoldEnd keeps the actual animation active before resetting it to its original value (if AutoReverse is set). |

Depending on the type of the Timeline class, more properties may be available. For example, with DoubleAnimation you can specify From and To properties for the start and end of the animation. An alternative is to specify the By property, whereby the animation starts with the current value of the Bound property and is incremented by the value specified by By.

## Nonlinear Animations

One way to define nonlinear animations is by setting the speed of AccelerationRatio and DecelerationRatio animation at the beginning and at the end. .NET 4.5 has more flexible possibilities than that.

Several animation classes have an EasingFunction property. This property accepts an object that implements the interface IEasingFunction. With this interface, an easing function object can define how the value should be animated over time. Several easing functions are available to create a nonlinear animation. Examples include ExponentialBase, which uses an exponential formula for animations; QuadraticEase, CubicEase, QuarticEase, and quinticEase, with powers of 2, 3, 4, or 5; and PowerEase, with a power level that is configurable. Of special interest are SineEase, which uses a sinusoid curve, BounceEase, which creates a bouncing effect, and ElasticEase, which resembles animation values of a spring oscillating back and forth.

Such an ease can be specified in XAML by adding the ease to the EasingFunction property of the animation as shown in the following code (code file AnimationDemo/ElipseWindow.xaml). Adding different ease functions results in very interesting animation effects:

```xml
<DoubleAnimation Storyboard.TargetProperty="(Ellipse.Width)"
    Duration="0:0:3" AutoReverse="True"
    From="100" To="300" RepeatBehavior="Forever"
    From="100" To="300">
    <DoubleAnimation.EasingFunction>
        <BounceEase EasingMode="EaseInOut" />
    </DoubleAnimation.EasingFunction>
</DoubleAnimation>
```

## Event Triggers

Instead of having a property trigger, you can define an event trigger to start the animation. The property trigger fires when a property changes its value; the event trigger fires when an event occurs. Examples of such events are the Load event from a control, the Click event from a Button, and the MouseMove event.

The next example creates an animation for the face that was created earlier with shapes. It is now animated so that the eye moves as soon as a Click event from a button is fired.

Inside the Window element, a DockPanel element is defined to arrange the face and buttons to control the animation. A StackPanel that contains three buttons is docked at the top. The Canvas element that contains the face gets the remaining part of the DockPanel.

The first button is used to start the animation of the eye; the second button stops the animation. A third button is used to start another animation to resize the face.

The animation is defined within the DockPanel.Triggers section. Instead of a property trigger, an event trigger is used. The first event trigger is fired as soon as the Click event occurs with the buttonBeginMoveEyes button defined by the RoutedEvent and SourceName properties. The trigger action is defined by the BeginStoryboard element that starts the containing Storyboard. BeginStoryboard has a name defined because a name is needed to control the storyboard with pause, continue, and stop actions. The Storyboard element contains four animations. The first two animate the left eye, the last two animate the right eye. The first and third animation change the Canvas.Left position for the eyes, and the second and fourth animation change Canvas.Top. The animations in the x and y axes have different time values that make the eye movement very interesting using the defined repeated behavior.

The second event trigger is fired as soon as the Click event of the buttonStopMoveEyes button occurs. Here, the storyboard is stopped with the StopStoryboard element, which references the started storyboard BeginMoveEyes.

The third event trigger is fired by clicking the buttonResize button. With this animation, the transformation of the Canvas element is changed. Because this animation doesn't run endlessly, there's no stop. This storyboard also makes use of the EaseFunction explained previously (code file AnimationDemo/EventTriggerWindow.xaml):

```xml
<Window x:Class="AnimationDemo.EventTriggerWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="EventTrigger Window" Height="300" Width="300">
  <DockPanel>
    <DockPanel.Triggers>
      <EventTrigger RoutedEvent="Button.Click" SourceName="buttonBeginMoveEyes">
        <BeginStoryboard>
          <Storyboard x:Name="beginMoveEyes">
            <DoubleAnimation RepeatBehavior="Forever" DecelerationRatio=".8"
              Storyboard.TargetName="eyeLeft" Duration="0:0:1"
              AutoReverse="True" By="-6"
              Storyboard.TargetProperty="(Canvas.Left)" />
          </Storyboard>
        </BeginStoryboard>
      </EventTrigger>
      <EventTrigger RoutedEvent="Button.Click" SourceName="buttonStopMoveEyes">
        <BeginStoryboard>
          <Storyboard>
            <DoubleAnimation RepeatBehavior="Forever" DecelerationRatio=".8"
              By="-6" Duration="0:0:5"
              Storyboard.TargetName="eyeLeft"
              Storyboard.TargetProperty="(Canvas.Top)" />
            <DoubleAnimation RepeatBehavior="Forever" DecelerationRatio=".8"
              AutoReverse="True" By="-6" Duration="0:0:3"
              Storyboard.TargetName="eyeRight"
              Storyboard.TargetProperty="(Canvas.Left)" />
            <DoubleAnimation RepeatBehavior="Forever" AutoReverse="True"
              By="-6" Duration="0:0:6"
              Storyboard.TargetName="eyeRight"
              Storyboard.TargetProperty="(Canvas.Top)" />
          </Storyboard>
        </BeginStoryboard>
      </EventTrigger>
      <EventTrigger RoutedEvent="Button.Click" SourceName="buttonResize">
        <BeginStoryboard>
          <DoubleAnimation RepeatBehavior="2" AutoReverse="True"
            Storyboard.TargetName="scale1"
            Storyboard.TargetProperty="(ScaleTransform.ScaleX)"
            From="0.1" To="3" Duration="0:0:5">
            <EasingFunction>
              <ElasticEase EasingMode="EaseInOut" Oscillations="2" Springiness="2" />
            </EasingFunction>
          </DoubleAnimation>
          <DoubleAnimation RepeatBehavior="2" AutoReverse="True"
            Storyboard.TargetName="scale1"
            Storyboard.TargetProperty="(ScaleTransform.ScaleY)"
            From="0.1" To="3" Duration="0:0:5">
            <EasingFunction>
              <ElasticEase EasingMode="EaseInOut" Oscillations="2" Springiness="2" />
            </EasingFunction>
          </DoubleAnimation>
        </BeginStoryboard>
      </EventTrigger>
    </DockPanel.Triggers>
  </DockPanel>
</Window>
```
