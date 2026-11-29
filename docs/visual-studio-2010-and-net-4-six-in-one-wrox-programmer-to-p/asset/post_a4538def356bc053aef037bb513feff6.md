
## Styles

You have already seen how you can change the look of controls via the Background, Stroke, and other properties. For example, you can change how a TextBlock looks and behaves with the following XAML:

```xaml
<TextBlock Text="I am stylish, am I not?" HorizontalAlignment="Center"
    VerticalAlignment="Center" FontFamily="Comic Sans MS"
    FontSize="20" FontStyle="Italic"
    FontWeight="Bold" TextTrimming="WordEllipsis" Width="199">
    <TextBlock.Foreground>
        <LinearGradientBrush EndPoint="0.5,1" StartPoint="0.5,0">
            <GradientStop Color="Black" Offset="0" />
            <GradientStop Color="Gray" Offset="1" />
        </LinearGradientBrush>
    </TextBlock.Foreground>
    <TextBlock.Effect>
        <BlurEffect Radius="2" />
    </TextBlock.Effect>
</TextBlock>
```

When rendered, this XAML looks like Figure 8-18.

![](img/82380937858cf194794c233587bd3c1e_371_0.png)

FIGURE 8-18: Text with style

When the styles are specified within the element, they are called inline styles. There are several problems with inline styles. The first problem is that they are verbose, and make it difficult to read the XAML and concentrate on the actual control tree. The second one is that they cannot be reused easily — you must repeat the styles for every control. The third problem is that if you want to change the look and feel of the entire application, there is no one central place where you can do it.

Luckily, the Silverlight styling features go way beyond inline styles or property setters. You can create resources that contain brushes, styles, templates, or even entire objects. Resources can be local to a control, or they can be placed into an external file. Listing 8-10 extracts some of the styles to a resource within the parent UserControl.

### LISTING 8-10: Font, Blur Effect, and Foreground Brush Extracted to a UserControl Resource

```xaml
<UserControl x:Class="Styles.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400" FontStretch="Normal">
    <UserControl.Resources>
        <FontFamily x:Key="FontFamily">Comic Sans MS</FontFamily>
        <BlurEffect x:Key="Effect" Radius="2" />
        <LinearGradientBrush x:Key="ForegroundBrush" EndPoint="0.5,1"
            StartPoint="0.5,0">
            <GradientStop Color="Black" Offset="0" />
            <GradientStop Color="Gray" Offset="1" />
        </LinearGradientBrush>
    </UserControl.Resources>
    <Grid x:Name="LayoutRoot" Background="White">
        <TextBlock Text="I am stylish, am I not?" HorizontalAlignment="Center"
            VerticalAlignment="Center" FontFamily="{StaticResource FontFamily}"
            FontSize="20" FontStyle="Italic" FontWeight="Bold"
            TextTrimming="WordEllipsis" Width="199"
            Effect="{StaticResource Effect}"
            Foreground="{StaticResource ForegroundBrush}" />
    </Grid>
</UserControl>
```

Now, you can reuse the resources in any other control. For example, the resource with the key ForegroundBrush can be reused in another TextBlock, or even to specify the stroke brush of a Rectangle:

```xaml
<Rectangle Fill="White" Height="63" Width="121"
    Stroke="{StaticResource ForegroundBrush}" StrokeThickness="5" />
```

Of course, the Rectangle can only refer to the resource — if it is within the same UserControl. If you want to reuse the resource throughout your entire project, you can create a new resource dictionary and move it there, or make it truly global by putting it into the App.xaml resource directory.

Still, even with resources, if you want all your TextBlocks to look the same, you must set all the important properties to the proper resources. Styles to the rescue! A style is nothing more than a set of property setters. For example, you can collect the properties of the TextBlock into a style:

```xaml
<Style x:Key="TextBlockStyle1" TargetType="TextBlock">
    <Setter Property="Foreground" Value="{StaticResource ForegroundBrush}" />
    <Setter Property="Effect" Value="{StaticResource Effect}" />
    <Setter Property="FontFamily" Value="{StaticResource FontFamily}" />
    <Setter Property="FontStyle" Value="Italic" />
    <Setter Property="FontSize" Value="20" />
    <Setter Property="FontWeight" Value="Bold" />
</Style>
```

The Style definition is placed inside a resource dictionary — either within the UserControl, or an external one (such as the App.xaml). Using the previous style, the TextBlock definition is reduced to the following:

```xaml
<TextBlock Text="I am stylish, am I not?" HorizontalAlignment="Center"
    VerticalAlignment="Center" Width="199"
    Style="{StaticResource TextBlockStyle1}" />
```

Just like with HTML, instead of named styles, you can define a default style for a control since Silverlight 4. If you want to make all TextBlocks have the same default style, just remove the x:Key attribute from the Style definition:

```xaml
<Style TargetType="TextBlock">
    . . .
</Style>
```

Now, you can also remove the Style resource reference from the TextBlock, and still have exactly the same result as the first sample. Of course, just like with HTML cascading styles, the default styles can be overridden by providing implicit values, or within another resource dictionary.

Using BasedOn styles, the previous style can be decomposed to two styles:

```xaml
<Style TargetType="TextBlock" x:Key="TextBlockFontSetterStyle">
    <Setter Property="FontFamily" Value="{StaticResource FontFamily}" />
    <Setter Property="FontSize" Value="20" />
    <Setter Property="FontStyle" Value="Italic" />
    <Setter Property="FontWeight" Value="Bold" />
</Style>
<Style TargetType="TextBlock" BasedOn="{StaticResource TextBlockFontSetterStyle}">
    <Setter Property="Foreground" Value="{StaticResource ForegroundBrush}" />
    <Setter Property="Effect" Value="{StaticResource Effect}" />
    <Setter Property="TextTrimming" Value="WordEllipsis" />
</Style>
```

## Templates

Separating logic and presentation is a key design principle for Silverlight and WPF. Styles are perfect for making small changes to one or more controls, such as setting colors, fonts, and so on. Templates allow the designer to go further, and replace the entire visual tree of a control, or change how data is displayed or laid out in a ListBox.

> While Visual Studio 2010 has no support for editing templates described in this section, this is one of those areas where Blend really shines. You should use Blend for template-related tasks.

### Control Templates

Control templates redefine the template or visual tree for a control. Listing 8-11 shows a very simple ControlTemplate for a Button.

```xaml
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
                <StaticResource ResourceKey="ButtonControlTemplate" />
            </Button.Template>
        </Button>
        <Button Content="Button with losing text" HorizontalAlignment="Center"
            VerticalAlignment="Top" Template="{StaticResource ButtonControlTemplate}"
            Margin="0,79,0,0" />
    </Grid>
</UserControl>
```

Code file [ButtonTemplating.xaml] available for download at Wrox.com

The ControlTemplate is stored as a resource, thus, it can be moved into an external resource dictionary. The template itself is very simple. It consists of a Grid, an Ellipse that fills the Grid, and a ContentPresenter template. The latter uses TemplateBinding to bind itself to the Content property of the Button. This technique can be used to wire up the internals of a control to the settings and properties that the control’s user (the developer or designer) sets.

Thanks to the amazing adaptive layout capabilities of Silverlight and WPF, the previous Button already resizes itself to the size of the content. Since there is no explicit size set for the Grid, it takes on the size of its biggest child, the ContentPresenter — which is the size of the content set in the Button’s properties, plus a 10-pixel margin in every direction. In the next step, the Ellipse gets sized to the Grid, and thus, the entire button is sized according to the size of the content, as shown in Figure 8-19.

![](img/82380937858cf194794c233587bd3c1e_374_0.png)

FIGURE 8-19: Templating a button

Even though the entire visual tree has been completely replaced, the new Button works as expected. Click events fire (as they should), but there is no visual indicator of clicking the mouse, or even hovering over the Button.

To allow complete separation between logic and appearance, Silverlight introduced the concept of visual states, which are basically sets of changes to the properties within the template, controlled
