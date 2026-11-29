```
<UserControl x:Class="TemplateDemos.ButtonTemplating"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <UserControl.Resources>
        <ControlTemplate x:Key="ButtonControlTemplate" TargetType="Button">
            <Grid>
                <Ellipse Fill="White" Stroke="Black" />
                <ContentPresenter Margin="10" Content="{TemplateBinding Content}" />
            </Grid>
        </ControlTemplate>
    </UserControl.Resources>
    <Grid x:Name="LayoutRoot" Background="White">
        <Button Content="Button" HorizontalAlignment="Center"
            VerticalAlignment="Center">
            <Button.Template>
                <StaticResource ButtonControlTemplate" />
            </Button.Template>
        </Button>
        <Button Content="Button with loosing text" HorizontalAlignment="Center"
            VerticalAlignment="Top" Template="{StaticResource ButtonControlTemplate}"
            Margin="0,79,0,0" />
    </Grid>
</UserControl>
```

Code file [ButtonTemplating.xaml] available for download at Wrox.com

The ControlTemplate is stored as a resource, thus, it can be moved into an external resource dictionary. The template itself is very simple. It contains of a Grid, an Ellipse that fills the Grid, and a ContentPresenter template. The latter uses TemplateBinding to bind itself to the Content property of the Button. This technique can be used to wire up the internals of a control to the settings and properties that the control’s user (the developer or designer) sets.

Thanks to the amazing adaptive layout capabilities of Silverlight and WPF, the previous Button already resizes itself to the size of the content. Since there is no explicit size set for the Grid, it takes on the size of its biggest child, the ContentPresenter — which is the size of the content set in the Button’s properties, plus a 10-pixel margin in every direction. In the next step, the Ellipse gets sized to the Grid, and thus, the entire button is sized according to the size of the content, as shown in Figure 8-19.

![](bbox=[0.75, 0.7, 0.88, 0.8])

FIGURE 8-19: Templating a button

Even though the entire visual tree has been completely replaced, the new Button works as expected. Click events fire (as they should), but there is no visual indicator of clicking the mouse, or even hovering over the Button.

To allow complete separation between logic and appearance, Silverlight introduced the concept of visual states, which are basically sets of changes to the properties within the template, controlled