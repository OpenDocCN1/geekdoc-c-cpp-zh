Now a Button control can be associated with the style. The new look of the button is shown in Figure 35-13 and uses code file Templates/StyledButtons.xaml:

```
```xml
<Button Style="{StaticResource RoundedGelButton}" Content="Click Me!" />
```
```

The button now has a completely different look. However, the content that is defined with the button itself is missing. The template created previously must be extended to get the content of the button into the new look. What needs to be added is a ContentPresenter. The ContentPresenter is the placeholder for the control's content, and it defines the place where the content should be positioned. In the code that follows, the content is placed in the first row of the Grid, as are the Ellipse elements. The Content property of the ContentPresenter defines what the content should be. The content is set to a TemplateBinding markup expression. TemplateBinding binds the template parent, which is the Button element in this case. (TemplateBinding Content) specifies that the value of the Content property of the Button control should be placed inside the placeholder as content. Figure 35-14 shows the result with the content shown in the here (code file Templates/Styles/ControlTemplates.xaml):

![](bbox=[0.76, 0.15, 0.85, 0.22])

![](bbox=[0.76, 0.25, 0.85, 0.32])

```
```xml
<Setter Property="Template">
    <ControlTemplate TargetType="Button">
        <Grid>
            <Ellipse Name="GelBackground" StrokeThickness="0.5" Fill="Black">
                <Ellipse.Stroke>
                    <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                        <GradientStop Offset="0" Color="#ff7e7e" />
                        <GradientStop Offset="1" Color="Black" />
                    </LinearGradientBrush>
                </Ellipse.Stroke>
            </Ellipse>
            <Ellipse Stroke="Black" StrokeThickness="1" Margin="5,15,5,50">
                <Ellipse.Fill>
                    <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                        <GradientStop Offset="0" Color="#aaffffff" />
                        <GradientStop Offset="1" Color="Transparent" />
                    </LinearGradientBrush>
                </Ellipse.Fill>
            </Ellipse>
        </Grid>
        <ContentPresenter Name="GelButtonContent"
            ContentAlignment="Center"
            HorizontalAlignment="Center"
            VerticalAlignment="Center"
            Content="{TemplateBinding Content}" />
    </ControlTemplate>
</Setter.Value>
```
```

> > NOTE The TemplateBinding allows talking values to the template that are defined by the control. This can not only be used for the content but also can be used for colors and stroke styles and much more.

Such a styled button now looks very fancy on the screen, but there's still a problem: There is no action if the button is clicked or touched, or the mouse moves over the button. This isn't the typical experience a user has with a button. However, there is a solution. With a template-styled button, you must have visual states or triggers that enable the button to have different looks in response to mouse moves and mouse clicks. Visual states also make use of animations; thus, I'm delaying this change to later in this chapter.