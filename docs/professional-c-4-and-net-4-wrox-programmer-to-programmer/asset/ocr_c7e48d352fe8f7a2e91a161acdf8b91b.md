```
<Grid.RowDefinitions>
    <RowDefinition Height="Auto" />
    <RowDefinition Height="*" />
</Grid.RowDefinitions>
<StackPanel Grid.Row="0" Orientation="Horizontal"
            HorizontalAlignment="Left">
    <ComboBox x:Name="comboVideos" ItemsSource="{Binding}" Width="220"
              DisplayMemberPath="Title" />
    <Button x:Name="buttonPlay" Content="Play" Margin="5" Padding="4"
            Command="MediaCommands.Play" />
    <Button x:Name="buttonStop" Content="Stop" Margin="5" Padding="4"
            Command="MediaCommands.Stop" />
</StackPanel>
<MediaElement x:Name="player" Grid.Row="1" LoadedBehavior="Manual"
              Margin="5"
              Source="{Binding ElementName=comboVideos, Path=SelectedValue}" />
</Grid>
```

# code snippet TaskbarDemo/MainWindow.xaml

To configure the taskbar item, the namespace System.Windows.Shell contains a dependency property for the Window class to add taskbar information. The TaskbarItemInfo property can contain a TaskbarItemInfo element. With TaskbarItemInfo, you can set the Description property, which is shown as tooltip information. With the properties ProgressState and ProgressValue, feedback can be given on a current state of the application. ProgressState is of type TaskbarItemProgressState, which defines the enumeration values None, Intermediate, Normal, Error, and Paused. Depending on the value of this setting, progress indicators are shown on the taskbar item. The Overlay property allows you to define an image that is displayed over the icon in the taskbar. This property will be set from code-behind.

The taskbar item can contain a ThumbButtonInfoCollection, which is assigned to the ThumbButtonInfo property of the TaskbarItemInfo. Here, you can add buttons of type ThumbButtonInfo, which are displayed in the preview of the application. The sample contains two ThumbButtonInfo elements, which have Command set to the same commands as the play and stop Button elements created previously. With these buttons, you can control the application in the same way as with the other Button elements in the application. The image for the buttons in the taskbar is taken from resources with the keys StartImage and StopImage.

```
<Window.TaskbarItemInfo>
    <TaskbarItemInfo x:Name="taskBarInfo" Description="Sample Application">
        <ThumbButtonInfo ThumbButtonInfo.IsEnabled="True" Command="MediaCommands.Play"
                         CommandTarget="{Binding ElementName=buttonPlay}"
                         Description="Play"
                         ImageSource="{StaticResource StartImage}" />
        <ThumbButtonInfo ThumbButtonInfo.IsEnabled="True" Command="MediaCommands.Stop"
                         CommandTarget="{Binding ElementName=buttonStop}"
                         Description="Stop"
                         ImageSource="{StaticResource StopImage}" />
    </TaskbarItemInfo>
</Window.TaskbarItemInfo>
```

![](bbox=[0.1, 0.8, 0.82, 0.86])

The images referenced from the ThumbButtonInfo elements are defined within the Resources section of the Window. One image is made up from a light green ellipse, the other image from two orange-red lines.