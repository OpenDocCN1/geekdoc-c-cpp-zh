```
</Grid>
```

With a light theme, the Grid has an off-white background. When the Background property is removed, the background of the page changes to black. But you'll also experience a change in the behavior of the program: the TextBlock still changes color when you tap it, but when you tap outside the TextBlock, the Grid doesn't change color at all.

The default value of the Background property defined by Panel (and inherited by Grid) is null, and with a null background, the Grid doesn't trap touch events. They just fall right through.

One way to fix this without altering the visual appearance is to give the Grid a Background property of Transparent:

```
<Grid Background="Transparent">
    <TextBlock Text="Hello, Windows 8!"
               HorizontalAlignment="Left"
               VerticalAlignment="Top"
               Foreground="Red" />
</Grid>
```

It looks the same as null, but now you'll get Tapped events with an OriginalSource of Grid.

The lessons here are important. Looks can be deceiving. An element with default settings of HorizontalAlignment and VerticalAlignment might look the same as one with settings of Left and Top, but it is actually occupying the entire area of its container and might block events from reaching underlying elements. A Panel derivative with a default Background property of null might look the same as one with a setting of Transparent, but it does not respond to touch events.

I can almost guarantee that sometime in the future, one of these two issues will cause a bug in one of your programs that will drive you crazy for the good part of a day, and that this will happen even after many years of working with the XAML layout system.

I speak from experience.

# Size and Orientation Changes

The very first Windows program to be described in a magazine article was called WHATSIZE (all capital letters, of course), and it appeared in the December 1986 issue of Microsoft Systems Journal, the predecessor to MSDN Magazine. The program did little more than display the current size of the program's window, but as the size of the window changed, the displayed size also changed.

Obviously the original WHATSIZE program was written for the Windows APIs of that era, so it rewrote the display in response to a WM_PAINT message. In the original Windows API, this message occurred whenever the contents of part of a program's window became “invalid” and needed redrawing. A program could define its window so that the entire window was invalidated whenever its size changed.