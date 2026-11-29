by the control's logic. Visual states can define animations (for example, the size of the button can pulse while the mouse is over it), transitions (for example, smoothly change the background color when mouse is hovered), or just plain property setters (for example, make the border wider when the button is focused).

Visual states are controlled by the VisualStateManager. To transition between two states from within your code, you can use the GoToState method, as shown here:

```
VisualStateManager.GoToState(control, stateName, useTransitions);
```

This moves the control to the state specified by the string parameter stateName. The useTransitions parameter is Boolean — setting it to false skips the transition animations between the states.

So, the logic determines the transitions between states. But how do you define the states themselves? Listing 8-12 shows an example that has transitions and property setters.

![](bbox=[0.05, 0.4, 0.09, 0.44])

# LISTING 8-12: ButtonTemplating.xaml

```
<UserControl x:Class="TemplateDemos.ButtonTemplating"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation*"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml*"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008*"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006*"
    mc:Ignorable="d*"
    Width="300" d:DesignWidth="400">
    <UserControl.Resources>
        <ControlTemplate x:Key="ButtonControlTemplate1" TargetType="Button">
            <Grid>
                <VisualStateManager.VisualStateGroups>
                    <VisualStateGroup x:Name="CommonStates">
                        <VisualStateGroup.Transitions>
                            <VisualTransition GeneratedDuration="0:0:0.3"/>
                        </VisualStateGroup.Transitions>
                        <VisualState x:Name="Normal"/>
                        <VisualState x:Name="Pressed">
                            <Storyboard>
                                <ColorAnimationUsingKeyFrames
                                    Storyboard.TargetProperty="(Shape.Fill).(SolidColorBrush.Color)"
                                    Storyboard.TargetName="ellipse">
                                    <DiscreteColorKeyFrame KeyTime="0" Value="#FFFFFF00"/>
                                </ColorAnimationUsingKeyFrames>
                            </Storyboard>
                        </VisualState>
                        <VisualState x:Name="Disabled"/>
                        <VisualState x:Name="MouseOver">
                            <Storyboard>
                                <ColorAnimationUsingKeyFrames
                                    Storyboard.TargetProperty="(Shape.Fill).(SolidColorBrush.Color)"
                                    Storyboard.TargetName="ellipse">
                                    <EasingColorKeyFrame KeyTime="0" Value="#FFDFDFB3"/>
                                </ColorAnimationUsingKeyFrames>
                            </Storyboard>
                        </VisualState>
                    </VisualStateGroup>
                </VisualStateManager.VisualStateGroups>
            </Grid>
        </ControlTemplate>
    </UserControl.Resources>
</UserControl>
```