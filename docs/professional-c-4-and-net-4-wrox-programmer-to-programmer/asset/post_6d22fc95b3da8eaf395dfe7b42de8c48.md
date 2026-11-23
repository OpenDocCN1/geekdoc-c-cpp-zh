
The public class from the Windows API Code Pack used to show task dialogs is TaskDialog. To display a simple dialog, only the static method Show() must be invoked. The simple dialog is shown in Figure A-9.

![](img/70ec1e507fa16a933b9a183760a019c9_1471_0.png)

## FIGURE A-9

### code snippet TaskDialogDemo/MainWindow.xaml.cs

For more features of the TaskDialog class, you can set the Caption, Text, StandardButtons, and MainIcon properties. You can see the result in Figure A-10.

```
var dlg1 = new TaskDialog();
dlg1.Caption = "Title";
dlg1.Title = "Some Information";
dlg1.StandardButtons =
TaskDialogStandardButtons.OK |
TaskDialogStandardButtons.Cancel;
dlg1.Icon = TaskDialogStandardIcon.Information;
dlg1.Show();
```

![](img/70ec1e507fa16a933b9a183760a019c9_1471_1.png)

## FIGURE A-10

With the task dialog, you can set the shield icon that was first shown with command links. Also, you can expand it by setting the ExpansionMode property. With the enumeration TaskDialogInformationExpansionLocation, you can specify that either the content or the footer should be expanded. Figure A-11 shows the task dialog in collapsed mode.

```
var dlg2 = new TaskDialog();
dlg2.Caption = "Title";
dlg2.Text = "Some Information";
dlg2.StandardButtons = TaskDialogStandardButtons.Yes |
TaskDialogStandardButtons.No;
dlg2.Icon = TaskDialogStandardIcon.Shield;
dlg2.DetailsExpandedText = "Additional Text";
dlg2.DetailsExpandedLabel = "Less Information";
dlg2.DetailsCollapsedLabel = "More Information";
dlg2.ExpansionMode = TaskDialogExpansionLocation.ExpandContent;
dlg2.FooterText = "Footer Information";
dlg2.FooterIcon = TaskDialogStandardIcon.Information;
dlg2.Show();
```

![](img/70ec1e507fa16a933b9a183760a019c9_1471_2.png)

## FIGURE A-11

A task dialog can also contain other controls. In the following code snippet, a task dialog is created that contains two radio buttons, a command link, and a progress control. You have already seen command links in the previous section, and indeed, command links are used very frequently within task dialogs. Figure A-12 shows the task dialog with the controls in the content area. Of course, you can also combine the expansion mode.

```
var radio1 = new TaskDialogRadioButton();
radio1.Name = "radio1";
radio1.Text = "One";
var radio2 = new TaskDialogRadioButton();
radio2.Name = "radio2";
radio2.Text = "Two";
var commandLink = new TaskDialogCommandLink();
commandLink.Name = "link1";
commandLink.CommandLinkButtonText = "Link";
commandLink.Text = "Information";
commandLink.Instruction = "Sample Command Link";
var progress = new TaskDialogProgressBar();
progress.Name = "progress";
progress.State = TaskDialogProgressBarState.Marquee;
var dlg3 = new TaskDialog();
dlg3.Caption = "Title";
dlg3.InstructionText = "Sample Task Dialog";
dlg3.Controls.Add(radio1);
dlg3.Controls.Add(radio2);
dlg3.Controls.Add(commandLink);
dlg3.Controls.Add(progress);
dlg3.StandardButtons = TaskDialogStandardButtons.OK;
dlg3.Show();
```

![](img/70ec1e507fa16a933b9a183760a019c9_1471_3.png)

## FIGURE A-12

## Taskbar and Jump List

Windows 7 has a new taskbar. In the taskbar, you see not only the running applications, but also fast access icons. The user can pin most-often-used applications for fast access. When you hover over an item of the taskbar, you can see a preview of the currently running application. The item can also have visual state so the user can receive feedback from the items on the taskbar. Did you copy some large files using Explorer? You can see progress information on the Explorer item. Progress information is shown with the visual state. Another feature of the taskbar is the Jump List. Clicking the right mouse key on a taskbar button opens the Jump List. This list can be customized per application. With Microsoft Outlook, you can go directly to the Inbox, Calendar, Contacts, and Tasks or create a new e-mail. With Microsoft Word, you can open the recent documents.

The capability to add all these features to WPF applications is included with the .NET Framework 4 in the namespace System.Windows.Shell.

The sample application shown in this section lets you play videos, gives you visual feedback on the taskbar button as to whether the video is running or stopped, and allows you to start and stop a video directly from the taskbar. The main window of the application consists of a grid with two rows, as shown in Figure A-13. The first row contains a ComboBox to display available videos. The second row contains a MediaElement for playing videos.

![](img/70ec1e507fa16a933b9a183760a019c9_1472_0.png)

## FIGURE A-13

The XAML code of the user interface is shown below. The buttons are associated with the commands MediaCommands.Play and MediaCommands.Stop, which map to the handler methods OnPlay() and OnStop(). With the MediaElement the property LoadedBehavior is set to Manual so that the player doesn't start immediately on loading the video.

```
<Window.CommandBindings>
    <CommandBinding Command="MediaCommands.Play" Executed="OnPlay" />
    <CommandBinding Command="MediaCommands.Stop" Executed="OnStop" />
</Window.CommandBindings>
<Grid>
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

### code snippet TaskbarDemo/MainWindow.xaml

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

![](img/70ec1e507fa16a933b9a183760a019c9_1473_0.png)

The images referenced from the ThumbButtonInfo elements are defined within the Resources section of the Window. One image is made up from a light green ellipse, the other image from two orange-red lines.
