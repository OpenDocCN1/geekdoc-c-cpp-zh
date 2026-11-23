```
<Label Margin="0,11,0,0" Name="Label1" HorizontalAlignment="Left" Width="80"
Height="23" VerticalAlignment="Top">Path /<Label>
<TextBox Margin="81,13,92,0" Name="TextBox1" Height="21"
VerticalAlignment="Top" />
<Button HorizontalAlignment="Right" Margin="0,11,9,11" Name="ButtonBrowse"
Width="75">Images ... </Button>
</Window>
```

Code snippet from MainWindow.xaml

As shown in the newly added lines (in bold), each control is assigned a name and defines a set of editable properties. Note that these names can be addressed from within the code and that you can handle events from each control based on that control's named instance. For now, however, just adjust the text within the label to indicate that the text box to its immediate right will contain a folder path for images, and adjust the button control. Rename the Button control to `ButtonBrowse` and use the text `Image ...` to label the button. There is obviously more to do with this button, but for now you can finish creating the inital user interface.

Next, add the following controls in the following order. First, add an Image control. To achieve a design surface similar to the one shown in Figure 17-2, drop the Image control so that it overlaps both the middle and bottom sections of the grid display. Now add three buttons to the bottom portion of the display. At this point the controls can be aligned. You can do this through a combination of editing the XAML directly and positioning things on the screen. For example, expand the Image control to the limits of the two bottom grid rows using the design surface; similarly, align the buttons visually on the design surface.

![](bbox=[0.15, 0.48, 0.81, 0.88])