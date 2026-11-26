# User Interface

The user interface for the NavigationMenu control consists of an Accordion control along with several AccordionItem controls. The design called for a vertical list of navigation links. Each link is to have an icon followed by some text for the navigation ink. Each item in the Accordion is also to have a sub-menu that consists of HyperlinkButton controls for navigating to sub-pages. Each Accordion control has an Items property that allows you to add AccordionItem controls. Each AccordionItem control contains a Header and Content property that can be customized to meet your needs. In this case, you will use the Header to display an Icon and Feature text. You will use the Content property to host any sub-menu items. Listing 4-5 shows the code for the NavigationMenu that includes an AccordionItems collection that will lead the user to the Dashboard, Food Log, Exercise Log, Measurement Log, and Public Journal pages. Listing 4-5 shows the XAML code for the NavigationMenu control.

# LISTING 4-5: NavigationMenu.xaml (located in the FitnessTrackerPlus project)

```
<UserControl x:Class="FitnessTrackerPlus.Controls.NavigationMenu"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:toolkit="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Layout.Toolkit;"
    <toolkit:Accordion x:Name="NavigationMenu" TargetType="toolkit:AccordionItem">
        <Style x:Key="NavigationMenuStyle" TargetType="toolkit:Accordion">
            <Setter Property="ExpandDirection" Value="Down" />
            <Setter Property="Cursor" Value="Hand" />
        </Style>
        <Style x:Key="NavigationMenuItemStyle" TargetType="toolkit:AccordionItem">
        <Style x:Key="NavigationMenuItemHeaderPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
            <Setter Property="Margin" Value="0,0,0,10" />
        </Style>
        <Style x:Key="NavigationMenuItemContentPanelStyle" TargetType="StackPanel">
            <Setter Property="Margin" Value="0,10,0,0" />
        </Style>
        <Style x:Key="NavigationMenuItemTextStyle" TargetType="TextBlock">
            <Setter Property="Margin" Value="10,0,0,0" />
            <Setter Property="FontWeight" Value="Bold" />
        </Style>
        <Style x:Key="NavigationMenuFoodLogImageStyle" TargetType="Image">
            <Setter Property="Source" Value="Images/foods.png" />
            <Setter Property="Height" Value="20" />
            <Setter Property="Width" Value="30" />
        </Style>
        <Style x:Key="NavigationMenuExerciseLogImageStyle" TargetType="Image">
```