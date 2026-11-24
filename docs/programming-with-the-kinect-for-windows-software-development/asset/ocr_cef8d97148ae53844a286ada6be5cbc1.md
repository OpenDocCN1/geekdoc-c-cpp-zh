```
```xml
<Rectangle.Fill>
<LinearGradientBrush StartPoint="0,0" EndPoint="1, 0">
<LinearGradientBrush.GradientStops>
<GradientStopCollection>
<GradientStop Offset="0" Color="Black"/>
<GradientStop Offset="Binding ElevationAngle" Color="Orange"/>
<GradientStop Offset="1" Color="Black"/>
</GradientStopCollection>
</LinearGradientBrush.GradientStops>
</LinearGradientBrush>
</Rectangle.Fill>
</Rectangle>
<StackPanel Orientation="Horizontal" />
</StackPanel>
<TextBlock Text="STABILITIES" Grid.Column="1" Grid.Row="4" />
<ListBox x:Name="StabilitiesList" FontSize="20" Grid.Column="1" Grid.Row="5" Margin="10"
Grid.RowSpan="2" ItemTemplate>
<DataTemplate>
<StackPanel Orientation="horizontal">
<TextBlock Text="{Binding Key}"/>
<TextBlock Text=": "/>
<TextBlock Text="{Binding Value}"/>
</StackPanel>
</DataTemplate>
</ListBox.ItemTemplate>
<ListBox>
<Slider Minimum="{Binding ElevationMinimum}" Maximum="{Binding ElevationMaximum}"
Value="{Binding ElevationAngle, Mode=TwoWay}" x:Name="elevationSlider" Orientation="Vertical"
Grid.RowSpan="7"/>
<Button Grid.RowSpan="2" Content="View Depth" Margin="267,10,267,0"
HorizontalAlignment="Center" VerticalAlignment="Top" Click="Button_Click" x:Name="viewButton"/>
</Grid>
</Window>
```
```

The two canvases are contained inside a Viewbox to respect the 640 x 480 aspect ratio of Kinect data. Indeed, the Viewbox will stretch and scale its content in order to always keep the original resolution. It allows you to draw the skeletons on top of the Kinect streams (which are in a 640 x 480 format) because you always work in a virtual 640 x 480 panel (so you are in a 1 x 1 ratio between the canvas and your drawings). Except for the Viewbox, the code is standard XAML code, so you are now ready to move on to the next step in creating the Gestures Viewer application. Please note that for now, the code will not compile because you have to add some events in the code behind file.

# Initializing the application

The initialization of your application must make a connection to a Kinect sensor and create all of the following required objects:

+   - A SwipeGestureDetector and a TemplatedGestureDetector for gestures (described in Chapter 6, "Algorithmic gestures and postures" and Chapter 7, "Templated gestures and postures")
+   - A ColorStreamManager and a DepthStreamManager for the display (described in Chapter 3, "Displaying Kinect data")