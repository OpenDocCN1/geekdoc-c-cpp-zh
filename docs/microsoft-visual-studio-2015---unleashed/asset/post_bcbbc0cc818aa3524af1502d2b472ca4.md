
## The DockPanel Control

Modern lines of business applications typically use some kind of docking arrangement for their controls. Toolbars may be docked at the top or sides of the window, a status bar may be docked at the bottom, and so forth. The DockPanel in WPF provides the capability to dock controls to one of the four sides of a window.

If we need to create a window with a toolbar docked to the top and the left side of the window, with the remainder of the screen occupied by a canvas, we do the following:

Click here to view code image

```
<Window x:Class="ContosoAvalon.DockPanel"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="DockPanel" Height="300" Width="300">
    <DockPanel Name="dockpanel1">
        <ToolBar DockPanel.Dock="Top">
            <Button
            BorderBrush="Black">Button1</Button>
        </ToolBar>
        <ToolBar DockPanel.Dock="Left" MaxWidth="75">
            <Button
            BorderBrush="Black">Button2</Button>
        </ToolBar>
        <Canvas>
            <TextBlock>Canvas</TextBlock>
        </Canvas>
    </DockPanel>
</Window>
```

With the DockPanel, you can place more than one element in a certain dock position. Figure 21.11 shows six regions docked in a window: three of them are docked to the left, and three of them are docked to the top.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1041_0.png)

FIGURE 21.11 Docking controls within a DockPanel.

And here is the matching XAML.

Click here to view code image

```
<Window x:Class="ContosoAvalon.DockPanel"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="DockPanel" Height="300" Width="300">
    <DockPanel Name="dockPanel1">
        <Button DockPanel.Dock="Left">Left 1</Button>
        <Button DockPanel.Dock="Left">Left 2</Button>
        <Button DockPanel.Dock="Left">Left 3</Button>
        <Button DockPanel.Dock="Top">Top 1</Button>
        <Button DockPanel.Dock="Top">Top 2</Button>
        <Button DockPanel.Dock="Top">Top 3</Button>
    </DockPanel>
</Window>
```

All the elements within a DockPanel are resized such that they stay docked in their designated position, and they entirely “fill” the window edge that they are docked to.

## The Grid Control

The Grid panel is used for row and column arrangements, similar to an HTML table or the TableLayoutPanel control in WinForms.

One common use for the Grid control is with dialog boxes or data-entry forms where labels and values exist side by side and row by row; we can use the columns in the grid to align items horizontally and the rows to align items vertically.

Columns are created in a grid through the use of the Grid.ColumnDefinitions element. For example, this XAML snippet would create a grid with three columns.

Click here to view code image

```
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition></ColumnDefinition>
        <ColumnDefinition></ColumnDefinition>
        <ColumnDefinition></ColumnDefinition>
    </Grid.ColumnDefinitions>
</Grid>
```

In a similar fashion, the Grid.RowDefinitions element defines the rows within a grid.

Click here to view code image

```
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition></RowDefinition>
        <RowDefinition></RowDefinition>
        <RowDefinition></RowDefinition>
    </Grid.RowDefinitions>
</Grid>
```

The WPF Designer also has interactive features that allow for row and column addition, deletion, and sizing. Figure 21.12 shows a three-column, eight-row grid placed in a window. Note that the designer shows the grid lines demarcating the rows and columns, and there is a shaded border area to the top and to the left of the Grid control. This border area shows us the current size (width or height) of a column or row and is used to create new rows or columns in the grid. Moving the mouse cursor into the top border area of the grid or to the left border area of the grid results in a visual “caret” and a line; this provides the visual clue for inserting new rows or columns into the grid. Just click, and Visual Studio will create the new row or column for you.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1043_0.png)

Figure 21.12 Working with a Grid control in the designer.

We can also drag the row or column lines to increase or decrease the size of the row or column, and we can use the sizing drop-down box (again, refer to Figure 21.12) to change between star, pixel, and auto-sizing modes. (We cover these in more detail when we do a sample application walk-through later in this chapter.)

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1044_0.png)

FIGURE 21.13 Implementing a dialog box using the rows and columns of a Grid control.

The dialog box shown in Figure 21.13 is easily achieved using a Grid panel; the XAML is shown in Listing 21.1. Arguably, the Grid control is the most flexible and relevant of the panel controls for almost all layout scenarios. For this reason, when you add a new window project item to a WPF project, the window by default already contains a Grid control.

LISTING 21.1 Implementing a Dialog Box with a Grid Panel

Click here to view code image

```
<Window x:Class="ContosoAvalon.Grid"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
Title="Grid" Height="300" Width="300">
<Grid>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="80">
</ColumnDefinition>
<ColumnDefinition Width="*">
</ColumnDefinition>
<ColumnDefinition Width="*">
</ColumnDefinition>
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
</Grid.RowDefinitions>
<Label Grid.Column="0" Grid.Row="0">Name:
</Label>
<Label Grid.Column="0" Grid.Row="1">Street:
</Label>
<Label Grid.Column="0" Grid.Row="2">City:
</Label>
<Label Grid.Column="0" Grid.Row="3">State:
</Label>
<Label Grid.Column="0" Grid.Row="4">Postal code:
</Label>
<Label Grid.Column="0" Grid.Row="5">Date Hired:
</Label>
<TextBox Margin="5,5" BorderBrush="Gray"
Grid.Column="1" Grid.Row="0"
Grid.ColumnSpan="2"></TextBox>
<TextBox Margin="5,5" BorderBrush="Gray"
Grid.Column="1" Grid.Row="1"
Grid.ColumnSpan="2"></TextBox>
<TextBox Margin="5,5" BorderBrush="Gray"
Grid.Column="1" Grid.Row="2"
Grid.ColumnSpan="2"></TextBox>
<ComboBox Margin="5,5" Grid.Column="1"
Grid.Row="3"></ComboBox>
<TextBox Margin="5,5" BorderBrush="Gray"
Grid.Column="1" Grid.Row="4">
</TextBox>
<Label Grid.Column="1" Grid.Row="5">{Date}</Label>
<Button Margin="5,5" Grid.Column="1"
Grid.Row="6">OK</Button>
<Button Margin="5,5" Grid.Column="2"
Grid.Row="6">Cancel</Button>
</Grid>
</Window>
```

There are three things to note in this XAML:

- We have used the concept of column spanning to get our controls to line up the way we want.
- We are using the Margin property on the child elements to give each label, text box, and so on some room. Without a margin specified, each control automatically fills the bounds of the cell it resides in, meaning that we have absolutely no border or gap between the controls (either horizontally or vertically).
- In the grid’s column definitions, we use an asterisk to denote a proportional size. In other words, the second and third columns equally share whatever space is left over after the first column has been rendered. We can adjust the proportion “ratio” by including a number as well (for example, `ColumnDefinition.Width="2*"`). We cover the details on grid sizing later in this chapter when we build a sample application.

## The StackPanel Control

StackPanel controls implement a vertical or horizontal stack layout for their child elements. Compared with the Grid control, this is a simple panel that supports little tweaking. You can select to stack children horizontally or vertically using the Orientation property, and then the panel takes care of everything else. Each element within the StackPanel is resized/scaled to fit within the height (if stacked vertically) or width (if stacked horizontally) of the panel. Owing to the control's simplicity, the XAML is straightforward as well. Here, we are vertically stacking several check boxes, labels, a button, and a text box (see Figure 21.14).

Click here to view code image

```
<StackPanel>
<Label>Format Options:</Label>
<CheckBox Margin="4" Height="16"
Name="checkBox1">Perform Fast Format</CheckBox>
<CheckBox Margin="4" Height="16"
Name="checkBox2">Verify After Format</CheckBox>
<CheckBox Margin="4" Height="16"
Name="checkBox3">Enable Large Partition
Support</CheckBox>
<Label>Drive Label:</Label>
<TextBox Margin="10,0" BorderBrush="Gray"
Height="23" Name="comboBox2" />
<Button Margin="80, 20" Height="23" Name="button1"
>Format</Button>
</StackPanel>
```

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1046_0.png)

FIGURE 21.14 The StackPanel in action.

Another similar panel is the WrapPanel. This is essentially a StackPanel with additional behavior to wrap its children into additional rows or columns if there isn't enough room to display them within the bounds of the panel. See
