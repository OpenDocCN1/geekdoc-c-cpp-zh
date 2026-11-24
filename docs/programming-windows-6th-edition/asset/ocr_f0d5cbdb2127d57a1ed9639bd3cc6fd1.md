that information, it's generally assumed that video displays have a resolution of 96 DPI, so a 96-pixel font is thus a 72-point font (one-inch high) and the default 11-pixel font is an 84-point font.

The user of Windows has the option of setting a desired screen resolution. A Metro style application can obtain the user setting from the DisplayProperties class, which pretty much dominates the Windows.Graphics.Display namespace. For most purposes, however, assuming a resolution of 96 DPI is fine, and you'll use this same assumption for the printer. In accordance with this assumption, I tend to use pixel dimensions that represent simple fractions of inches: 48 (1/2"), 24 (1/4"), 12 (1/8"), and 6 (1/16").

You've seen that if you remove the Foreground attribute, you get white text on a dark background. The background is not exactly black, but the predefined ApplicationPageBackgroundBrush identifier that the Grid references is close to it.

The Hello project also includes two other files that come in a pair: App.xaml and App.xaml.cs together define a class named App that derives from Application. Although an application can have multiple Page derivatives, it has only one Application derivative. This App class is responsible for settings or activities that affect the application as a whole.

Try this: In the root element of the App.xaml file, set the attribute RequestedTheme to Light.

```
<Application
    x:Class="Hello.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:Hello"
    RequestedTheme="Light">
    ...
</Application>
```

The only options are Light and Dark. Now you get a light background, which means the color referenced by the ApplicationPageBackgroundBrush identifier is different. If the Foreground property on the Page or TextBlock is not explicitly set, you'll also get black text, which means that the Foreground property has a different default value with this theme.

In many of the sample programs in the remainder of this book, I'll be using the light theme without mentioning it. I think the screen shots look better on the page, and they won't consume as much ink if you decide to print pages from the book. However, keep in mind that many small devices and an increasing number of larger devices have displays built around organic light-emitting diode (OLED) technology and these displays consume less power if the screen isn't lit up like a billboard. Reduced power consumption is one reason why dark color schemes are becoming more popular.

Of course, you can completely specify your own colors by explicitly setting both the Background of the Grid and the Foreground of the TextBlock:

```
<Grid Background="Blue">
    <TextBlock Text="Hello, Windows 8!"
        Foreground="Yellow"
        />
</Grid>
```