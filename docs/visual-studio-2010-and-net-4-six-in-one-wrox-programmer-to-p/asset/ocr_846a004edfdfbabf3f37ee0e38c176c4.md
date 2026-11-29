# Styles

You have already seen how you can change the look of controls via the Background, Stroke, and other properties. For example, you can change how a TextBlock looks and behaves with the following XAML:

```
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

![](bbox=[0.67, 0.43, 0.85, 0.46])

FIGURE 8-18: Text with style

When the styles are specified within the element, they are called inline styles. There are several problems with inline styles. The first problem is that they are verbose, and make it difficult to read the XAML and concentrate on the actual control tree. The second one is that they cannot be reused easily — you must repeat the styles for every control. The third problem is that if you want to change the look and feel of the entire application, there is no one central place where you can do it.

Luckily, the Silverlight styling features go way beyond inline styles or property setters. You can create resources that contain brushes, styles, templates, or even entire objects. Resources can be local to a control, or they can be placed into an external file. Listing 8-10 extracts some of the styles to a resource within the parent UserControl.

# LISTING 8-10: Font, Blur Effect, and Foreground Brush Extracted to a UserControl Resource

```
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
```