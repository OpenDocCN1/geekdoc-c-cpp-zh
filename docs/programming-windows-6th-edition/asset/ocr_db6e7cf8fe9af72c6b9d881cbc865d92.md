ConverterParameter=F0}" />

The Binding markup is spread out over four lines for purposes of clarity (and to stay within the margins of the book page), but notice that the Binding markup extension contains an attached markup extension of StaticResource for referencing the binding converter resource. No quotation marks appear within either markup extension.

The Common folder in the standard Visual Studio project contains two binding converters. BooleanToVisibilityConverter is useful for controlling the Visibility property, which takes on values of Visibility.Visible and Visibility.Collapsed. The BooleanNegationConverter changes true to false and false to true.

# The ScrollViewer Solution

What happens if there are too many elements for StackPanel to display on the screen? In real life, that situation occurs quite often and it's why a StackPanel with more than just a few elements is almost always put inside a ScrollViewer.

The ScrollViewer has a property named Content that you can set to anything that might be too large to display in the space allowed for it—a single large Image, for example. ScrollViewer provides scrollbars for the mouse-users among us. Otherwise, you can just scroll it with your fingers. By default, ScrollViewer also adds a pinch interface so that you can use two fingers to make the content larger or smaller. This can be disabled if you want by setting the ZoomMode property to Disabled.

ScrollViewer defines a couple other crucial properties. Most often you'll be using ScrollViewer for vertical scrolling, such as with a vertical StackPanel. Consequently, the default value of the VerticalScrollBarVisibility property is the enumeration member ScrollBarVisibility.Visible. This setting doesn't mean that the scrollbar is actually visible all the time. For mouse users, the scrollbar appears only when the mouse is moved to the right side of the ScrollViewer, and then it fades from view if the mouse is moved away. A much thinner slider appears when you scroll using your finger.

Horizontal scrolling is different: the default value of HorizontalScrollBarVisibility property is Disabled, so you'll want to change that to enable horizontal scrolling. The other two options are Hidden, which allows scrolling with your fingers but not the mouse, and Auto, which is the same as Visible if the content requires scrolling and Disabled otherwise.

The XAML file for the StackPanelWithScrolling program contains a StackPanel in a ScrollViewer. Notice that the FontSize property is set in the root tag based on a predefined identifier:

```
Project: StackPanelWithScrolling | File: BlankPage.xaml (except)
<Page
x:Class="StackPanelWithScrolling.BlankPage"
...
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
FontSize="{StaticResource HeaderMediumFontSize}">
```