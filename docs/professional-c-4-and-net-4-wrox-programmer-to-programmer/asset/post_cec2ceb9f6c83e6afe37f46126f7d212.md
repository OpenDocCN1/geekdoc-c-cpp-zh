
```
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" SharedSizeGroup="MiddleColumn" />
        <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <Grid.RowDefinition Height="60" />
    </Grid.RowDefinitions>
    <TextBlock FontSize="16" VerticalAlignment="Center" Margin="5"
        FontStyle="Italic" Grid.Column="0" Text="Country:" />
    <TextBlock FontSize="16" VerticalAlignment="Center" Margin="5"
        FontWeight="Bold" FontFamily="Bold"
        Grid.Column="1" />
    <Border Margin="4,0" Grid.Column="2" BorderThickness="2"
        CornerRadius="4">
        <Border.BorderBrush>
            <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                <GradientStop Offset="0" Color="#aaaa" />
                <GradientStop Offset="1" Color="#222" />
            </LinearGradientBrush>
        </Border.BorderBrush>
        <Border.BorderBrush>
            <Rectangle.Fill>
                <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                    <GradientStop Offset="0" Color="#444" />
                    <GradientStop Offset="1" Color="#fff" />
                </LinearGradientBrush>
            </Rectangle.Fill>
        </Border.BorderBrush>
        <Image Width="48" Margin="2,2,2,1"
            Source="{Binding ImagePath}" />
    </Border>
</Grid>
</DataTemplate>
</Setter.Value>
</Setter>
<Setter Property="Grid.IsSharedSizeScope" Value="True" />
</Style>
```

code snippet TemplateDemo/Styles.xaml

## Control Templates for ListBox Elements

It is not necessary that a ListBox have items that follow vertically, one after the other. You can give the user a different view with the same functionality. The next style, ListBoxStyle2, defines a template in which the items are shown horizontally with a scrollbar.

In the previous example, only an ItemTemplate was created to define how the items should look in the default ListBox. Now, a template is created to define a different ListBox. The template contains a ControlTemplate element to define the elements of the ListBox. The element is now a ScrollViewer — a view with a scrollbar — that contains a StackPanel. As the items should now be listed horizontally, the Orientation of the StackPanel is set to horizontal. The stack panel will contain the items that are defined with the ItemTemplate. As a result, the IsItemsHost of the StackPanel element is set to true. IsItemsHost is a property that is available with every Panel element that can contain a list of items. The ItemTemplate that defines the look for the items in the stack panel is taken from the style ListBoxStyle1 where ListBoxStyle2 is based.

Figure 35-27 shows the ListBox styled with ListBoxStyle2 where the scrollbar appears automatically when the view is too small to display all items in the list:

```
<Style x:Key="ListBoxStyle2" TargetType="{x:Type ListBox}" BasedOn="{StaticResource ListBoxStyle1}">
<Setter Property="Template">
<ControlTemplate TargetType="{x:Type ListBox}">
<ScrollViewer HorizontalScrollBarVisibility="Auto" VerticalScrollBarVisibility="Auto" IsItemsHost="True" />
</ControlTemplate>
</Setter>
<Setter Property="VerticalAlignment" Value="Center" />
</Style>
```

![](img/70ec1e507fa16a933b9a183760a019c9_1080_0.png)

### FIGURE 35-27

Certainly you see the advantages of separating the look of the controls from their behavior. You may already have many ideas about how you can display your items in a list that best fits the requirements of your application. Perhaps you just want to display as many items as will fit in the window, position them horizontally, and then continue to the next line vertically. That’s where a WrapPanel comes in. And, of course, you can have a WrapPanel inside a template for a ListBox, as shown in ListBoxStyle3. Figure 35-28 shows the result of using the WrapPanel:

![](img/70ec1e507fa16a933b9a183760a019c9_1080_1.png)

### FIGURE 35-28

```
<Style x:Key="ListBoxStyle3" TargetType="{x:Type ListBox}">
<Setter Property="ItemTemplate">
<DataTemplate>
<Grid>
<Grid.ColumnDefinitions>
<Grid.ColumnDefinition Width="140" />
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition Height="60" />
<RowDefinition Height="30" />
</Grid.RowDefinitions>
<Grid Grid.Row="0" Width="48" Margin="2,2,2,1">
<Image Source="{Binding ImagePath}" />
<TextBlock Grid.Row="1" FontSize="14"
HorizontalAlignment="Center" Margin="5"
Text="{Binding Name}" />
</Grid>
</Grid>
</DataTemplate>
</Setter>
</Setter>
</Style>
```

## ANIMATIONS

With animations you can make a smooth transition using moving elements, color changes, transforms, and so on. WPF makes it easy to create animations. You can animate the value of any dependency property. Different animation classes exist to animate values of different properties, depending on their type.

The major elements of animations are as follows:

- **Timeline** — Defines how a value changes over time. Different kinds of timelines are available for changing different types of values. The base class for all timelines is Timeline. To animate a double, the class DoubleAnimation can be used. Int32Animation is the animation class for int values. PointAnimation is used to animate points, and ColorAnimation to animate colors.
- **Storyboard** — Used to combine animations. The Storyboard itself is derived from the base class TimelineGroup, which derives from Timeline. With DoubleAnimation you can animate a double value; with Storyboard you combine all the animations that belong together.
- **Triggers** — Start and stop animations. You’ve seen property triggers previously. They fire when a property value changes. You can also create an event trigger. An event trigger fires when an event occurs.

> The namespace for animation classes is System.Windows.Media.Animation.

### Timeline

A Timeline defines how a value changes over time. The first example animates the size of an ellipse. Here a DoubleAnimation timeline changes to a double value. The Triggers property of the Ellipse class is set to an EventTrigger. The event trigger is fired when the ellipse is loaded as defined with the RoutedEvent property of the EventTrigger. BeginStoryboard is a trigger action that begins the storyboard. With the storyboard, a DoubleAnimation element is used to animate the Width property of the Ellipse class. The animation changes the width of the ellipse from 100 to 300 within three seconds, and reverses the animation after three seconds. The animation ColorAnimation animates the color from the ellipseBrush which is used to fill the ellipse:

```
<Ellipse Height="50" Width="100">
<Ellipse.Fill>
<SolidColorBrush x:Name="ellipseBrush" Color="SteelBlue" />
</Ellipse.Fill>
<Ellipse.Triggers>
<EventTrigger RoutedEvent="Ellipse.Loaded" >
<EventTrigger.Actions>
<BeginStoryboard>
<Storyboard Duration="00:00:06" RepeatBehavior="Forever">
<DoubleAnimation
Storyboard.TargetProperty="(Ellipse.Width)"
Duration="0:0:3" AutoReverse="True"
    FillBehavior="Stop"
    RepeatBehavior="Forever"
    AccelerationRatio="0.9" DecelerationRatio="0.1"
    From="100" To="300" />
<ColorAnimation Storyboard.TargetName="ellipseBrush"
    Storyboard.TargetProperty="(SolidColorBrush.Color)"
    Duration="0:0:1" AutoReverse="True"
    FillBehavior="Stop" RepeatBehavior="Forever"
    From="Yellow" To="Red" />
</Storyboard>
</BeginStoryboard>
</EventTrigger.Actions>
</EventTrigger>
</Ellipse.Triggers>
</Ellipse>
```

code snippet AnimationDemo/EllipseWindow.xaml

Figures 35-29 and 35-30 show two states from the animated ellipse.

Animations are far more than typical window-dressing animation that appears onscreen constantly and immediately. You can add animation to business applications that make the user interface more responsive.

The following example demonstrates a decent animation and also shows how the animation can be defined in a style. Within the Window resources you can see the style AnimatedButtonStyle for buttons. In the template, a rectangle-named outline is defined. This template has a thin stroke with the thickness set to 0.4.

The template defines a property trigger for the IsMouseOver property. The EnterActions property of this trigger applies as soon as the mouse is moved over the button. The action to start is BeginStoryboard. BeginStoryboard is a trigger action that can contain and thus start Storyboard elements. The Storyboard element defines a DoubleAnimation to animate a double value. The property value that is changed in this animation is the Rectangle.StrokeThickness of the Rectangle element with the name outline. The value is changed in a smooth way by 1.2, as the By property specifies, for a time length of 0.3 seconds as specified by the Duration property. At the end of the animation, the stroke thickness is reset to its original value because AutoReverse="True". To summarize: as soon as the mouse moves over the button, the thickness of the outline is incremented by 1.2 for 0.3 seconds. Figure 35-31 shows the button without mouse over it, and Figure 35-32 shows the button with the mouse moved over it. (It's just not possible to show the smooth animation and intermediate looks in a print medium.)

![](img/70ec1e507fa16a933b9a183760a019c9_1082_0.png)

![](img/70ec1e507fa16a933b9a183760a019c9_1082_1.png)

![](img/70ec1e507fa16a933b9a183760a019c9_1082_2.png)

![](img/70ec1e507fa16a933b9a183760a019c9_1082_3.png)

```
<Window x:Class="AnimationDemo.ButtonAnimation"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="ButtonAnimation" Height="300" Width="300">
<Window.Resources>
<Style x:Key="AnimatedButtonStyle" TargetType="{x:Type Button}">
<Setter Property="Template">
<Setter.Value>
<ControlTemplate TargetType="{x:Type Button}">
<Grid>
<Rectangle Name="outline" RadiusX="9" RadiusY="9"
    Stroke="Black" Fill="{TemplateBinding Background}"
    StrokeThickness="1.6"/>
</Rectangle>
```
