
![](img/f685298421d5753c51fd9d68f58028f7_101_0.png)

## 1.6.2. ContextMenu Control

ContextMenu control represents a pop-up menu that enables a control to expose functionality that is specific to the context of the control.

> Note: ContextMenu is also an ItemsControl, which means it can contain a collection of objects of any type (such as string, image, or panel).

The ContextMenu control presents a list of items that specify commands or options for a window or specific control. The properties of the ContextMenu class are used to define the position and behavior of the ContextMenu.

The example you saw below introduced some sub menu in popup window that you have usually encountered in Windows Explorer.

### ContextMenu control - XAML Code

```xml
<ListBox
    x:Name="listBoxDirectory" HorizontalAlignment="Left"
    Height="249" Margin="10,10,0,0"
    VerticalAlignment="Top" Width="272">
    <ListBox.ContextMenu>
        <ContextMenu>
            <MenuItem Header="Copy" Name="menuCopy">
                <MenuItem.Icon>
                    <Image Source="/Images/hot.gif" />
                </MenuItem.Icon>
            </MenuItem>
            <MenuItem Header="Cut" Name="menuCut"/>
            <MenuItem Header="Send to">
                <MenuItem Header="Bluetooth device"/>
                <MenuItem Header="Documents" />
            </MenuItem>
        </ContextMenu>
    </ListBox.ContextMenu>
</ListBox>
```

The following picture illustrate a ContextMenu that manipulates the actions of files or folders for a ListBox control.

![](img/f685298421d5753c51fd9d68f58028f7_102_0.png)

To display the list of directories as above screen, you need to define C# code in Loaded event of window.

### Loaded event – C# Code

```csharp
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    // Call GetDirectories method with specific path to get sub folders
    foreach (string folder in
    System.IO.Directory.GetDirectories(@"D:\\"))
    {
        // Add folder name into listbox item
        listBoxDirectory.Items.Add (folder);
    }
}
```

Of course, the example demonstrates how to subscribe to and handle the events of MenuItem objects in a ContextMenu control.

### ContextMenu control with Events - XAML Code

```xml
<ListBox
    x:Name="listBoxDirectory" HorizontalAlignment="Left"
    Height="249" Margin="10,10,0,0"
    VerticalAlignment="Top" Width="272">
    <ListBox.ContextMenu>
    <ContextMenu>
        <MenuItem Header="Copy" Name="menuCopy"
            Click="menuCopy_Click">
            <MenuItem.Icon>
            <Image Source="/Images/hot.gif" />
            </MenuItem.Icon>
        </MenuItem>
        <MenuItem Header="Cut" Name="menuCut"
            Click="menuCut_Click"/>
        <MenuItem Header="Send to">
            <MenuItem Header="Bluetooth device"
                Click="MenuItem_Bluetooth_Click"/>
            <MenuItem Header="Documents"
                Click="MenuItem_Documents_Click"/>
        </MenuItem>
    </ContextMenu>
    </ListBox.ContextMenu>
</ListBox>
```

## 1.7. ToolBar Controls

The Toolbar is located on the top side of the desktop app; it consists of a number of menu icons with its handler. The different nodes are grouped under these icons based on their functions.

You use the ToolBarTray control to represent the container that handles the layout of a ToolBar and Toolbar control to provide a container for a group of commands or controls.

ToolBarTray control - XAML Code

```xml
<ToolBarTray
Background="White" Height="30"
VerticalAlignment="Top" DockPanel.Dock="Top">
<ToolBar Band="1" BandIndex="1">
<Button>
<Image Source="Images\cut.png" Width="20" />
</Button>
<Button>
<Image Source="Images\copy.png" Width="20" />
</Button>
<Button>
<Image Source="Images\paste.png" Width="20" />
</Button>
</ToolBar>
</ToolBarTray>
```

By instantiating program and calling the ToolBar button, the next window is shown with three icons (cut, copy and paste) as below picture.

![](img/f685298421d5753c51fd9d68f58028f7_105_0.png)

The following example shows how to create two ToolBar controls inside a ToolBarTray control. The example uses the BandIndex property to place tool bars inside tool bar trays.

### Two ToolBar controls - XAML Code

```xml
<ToolBarTray
    Background="White" Height="30"
    VerticalAlignment="Top" DockPanel.Dock="Top">
    <ToolBar Band="1" BandIndex="1">
        <Button>
            <Image Source="Images\cut.png" Width="20" />
        </Button>
        <Button>
            <Image Source="Images\copy.png" Width="20" />
        </Button>
        <Button>
            <Image Source="Images\paste.png" Width="20" />
        </Button>
    </ToolBar>
    <ToolBar Band="1" BandIndex="2">
        <Button>
            <Image Source="Images\word.png" Width="20" />
        </Button>
        <Button>
            <Image Source="Images\excel.png" Width="20" />
        </Button>
        <Button>
            <Image Source="Images\powerpoint.png" Width="20" />
        </Button>
    </ToolBar>
</ToolBarTray>
```

Again instantiating program and calling the ToolBar button, the next window is shown with the first ToolBar control containing three icons and the second ToolBar control containing three icons as below picture.

![](img/f685298421d5753c51fd9d68f58028f7_106_0.png)

By selecting the second ToolBar control and dragging then dropping right before the first ToolBar control, and the ordinal of both ToolBar controls as follows.

![](img/f685298421d5753c51fd9d68f58028f7_107_0.png)

The example uses the ToolTip property to add text to each icon.

### ToolTip property - XAML Code

```xml
<ToolBarTray
    Background="White" Height="30"
    VerticalAlignment="Top" DockPanel.Dock="Top">
    <ToolBar Band="1" BandIndex="1">
        <Button>
            <Image Source="Images\cut.png"
                Width="20" ToolTip="Cut" />
        </Button>
        <Button>
            <Image Source="Images\copy.png"
                Width="20" ToolTip="Copy" />
        </Button>
        <Button>
            <Image Source="Images\paste.png"
                Width="20" ToolTip="Paste" />
        </Button>
    </ToolBar>
    <ToolBar Band="1" BandIndex="2">
        <Button>
            <Image Source="Images\word.png"
                Width="20" ToolTip="Word" />
        </Button>
        <Button>
            <Image Source="Images\excel.png"
                Width="20" ToolTip="Excel" />
        </Button>
        <Button>
            <Image Source="Images\powerpoint.png"
                ToolTip="PowerPoint" Width="20" />
        </Button>
    </ToolBar>
</ToolBarTray>
```

Run app again, ToolTip text is shown on icon once you move cursor to tool bar button as follows.

![](img/f685298421d5753c51fd9d68f58028f7_108_0.png)

## 1.8. Layout Controls

### 1.8.1. StackPanel Control

The StackPanel control is used to stack child elements horizontally or vertically by using properties of HorizontalAlignment, VerticalAlignment, Width, Height, Orientation.

StackPanel control - XAML Code

```xml
<StackPanel
    HorizontalAlignment="Left" Height="100"
    VerticalAlignment="Top" Width="600"
    Orientation="Horizontal">
    <Button x:Name="buttonGridControl"
        Content="GridControl Control" Height="26" />
    <Button x:Name="buttonScrollViewer"
        Content="ScrollViewer Control" Height="26" />
    <Button x:Name="buttonListView"
        Content="ListView Control" Height="26" />
    <Button x:Name="buttonTreeView"
        Content="TreeView Control" Height="26" />
</StackPanel>
```

Demo shows horizontal orientation of button controls on window which displayed the name of controls as follows.

![](img/f685298421d5753c51fd9d68f58028f7_109_0.png)

If you want to insert the space between two buttons, you can use TextBlock control as XAML code.

### StackPanel control - XAML Code

```xml
<StackPanel
    HorizontalAlignment="Left" Height="100"
    VerticalAlignment="Top" Width="600"
    Orientation="Horizontal">
    <Button x:Name="buttonGridControl"
        Content="GridControl Control" Height="26" />
    <TextBlock Text="" />
    <Button x:Name="buttonScrollViewer"
        Content="ScrollViewer Control" Height="26" />
    <TextBlock Text="" />
    <Button x:Name="buttonListView"
        Content="ListView Control" Height="26" />
    <TextBlock Text="" />
    <Button x:Name="buttonTreeView"
        Content="TreeView Control" Height="26" />
</StackPanel>
```

Run app again, the following demo shows horizontal orientation of button controls on window which displayed the name of controls as follows.

![](img/f685298421d5753c51fd9d68f58028f7_110_0.png)

In case of replace value of orientation to Vertical, button controls on window would be displayed as below picture.
