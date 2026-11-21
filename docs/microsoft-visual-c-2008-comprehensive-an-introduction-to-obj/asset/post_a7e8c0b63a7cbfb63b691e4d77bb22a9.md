
### TWO TRUTHS AND A LIE: USING WPF IN VISUAL STUDIO
- 1. When you open a new project in Visual Studio 2008, one of the options is to create a WPF project.
- 2. Although WPF projects were not designed to contain XAML, you can select a menu option to allow XAML code.
- 3. When you use the Visual Studio designer, you can drag controls onto a window or type code for them.

## USING WPF CONTROLS AND LAYOUTS

WPF has approximately 60 built-in controls. You can think of them as belonging to 11 groups as follows:

- Buttons: Button and RepeatButton
- Dialog boxes: OpenFileDialog, PrintDialog, and SaveFileDialog
- Digital ink: InkCanvas and InkPresenter
- Documents: DocumentViewer, FlowDocumentPageViewer, FlowDocumentReader, FlowDocumentScrollViewer, and StickyNoteControl
- Input: TextBox, RichTextBox, and PasswordBox
- Layout: Border, BulletDecorator, Canvas, DockPanel, Expander, Grid, GridView, GridSplitter, GroupBox, Panel, ResizeGrip, Separator, ScrollBar, ScrollViewer, StackPanel, Thumb, Viewbox, VirtualizingStackPanel, Window, and WrapPanel
- Media: Image, MediaElement, and SoundPlayerAction
- Menus: ContextMenu, Menu, and ToolBar
- Navigation: Frame, Hyperlink, Page, NavigationWindow, and TabControl
- Selection: CheckBox, ComboBox, ListBox, TreeView, RadioButton, and Slider
- User Information: AccessText, Label, Popup, ProgressBar, StatusBar, TextBlock, and ToolTip

You are familiar with the basic functionality of many of these controls because you have used their Form counterparts earlier in this book.

WPF includes several layout controls. When you create a user interface, you arrange your controls by location and size to form a layout. When designing an application that will be distributed over the Web or used by clients on a variety of hardware devices, you must create a layout that can adapt to changes in window size and display settings. Rather than forcing you to write the code to adapt a layout in these circumstances, WPF provides an extensible layout system for you.

WPF applications support relative positioning, which increases the ability of an application to adapt correctly to changing window and display conditions. Relative positioning involves placing components in positions that depend on the borders of their containers and the placement of other components. The concept is the opposite of **absolute positioning**, in which you place components at specific points; for example, 50, 100. In addition, the layout system manages the **negotiation** between controls to determine the most appropriate layout. Just as with people, negotiation implies give-and-take in access to space and resources. A container's controls are called its **child controls**, and the container is called a parent. The negotiation between controls is a two-step process. First, a control tells its parent what location and size it requires; second, the parent tells the child control what space it can have.

NOTE This chapter tells you about Grid and DockPanel layouts to give you an idea of the range of WPF layouts available. In Chapter 18, you will learn more about the Grid layout and other layouts.

The layouts used in WPF are:

- Canvas: Child controls provide their own layout.
- DockPanel: Child controls are aligned to the edges of the panel.
- Grid: Child controls are positioned by rows and columns.
- StackPanel: Child controls are stacked either vertically or horizontally.
- VirtualizingStackPanel: Child controls are virtualized and arranged on a single line that is either horizontally or vertically oriented. Virtualizing is the process of generating only currently visible elements, thus saving processor time and memory.
- WrapPanel: Child controls are positioned in left-to-right order and wrapped to the next line when there are more controls on the current line than space allows.

NOTE A property such as DockPanel.Dock, which is implemented by a parent control, informs child controls by an attached property.

For example, Figure 17-21 shows code placed between the <Grid> tags in a WPF application that demonstrates a DockPanel. In the XAML code, three TextBox objects with various background colors are docked to the top, bottom, and left of a DockPanel. A fourth shaded TextBox (the LightCoral one) is allowed to flexibly fill the remaining space. The DockPanel allows the child TextBox controls to tell it how to arrange them. To do this, the DockPanel Dock property is set by each child (each TextBox) so the child can specify a Dock location.

```
<Grid>
<DockPanel>
<TextBox Background="Yellow" DockPanel.Dock="Top">
This is the top</TextBox>
<TextBox Background="Yellow" DockPanel.Dock="Bottom">
This is the bottom</TextBox>
<TextBox Background="Honeydew" DockPanel.Dock="Left">
This is left</TextBox>
<TextBox Background="LightCoral">
This always fills the space left over.</TextBox>
</DockPanel>
</Grid>
```

Figure 17-21 XAML code that creates docked TextBoxes

Figure 17-22 shows the resulting window when the program first executes, and Figure 17-23 shows the window after the user has adjusted the window size using a mouse. The docked areas remain attached to correct sides of the window, and the undocked panel adjusts as needed.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_808_0.png)

Figure 17-22 The window displayed by the code in Figure 17-21

![](img/eb7f478c8faf5839c481ed4df6f56c8b_808_1.png)

Figure 17-23 The window displayed by the code in Figure 17-21 after the user alters the size

> NOTE If you drag TextBox objects onto the Window in the IDE instead of creating them using the code in Figure 17-21, your output might not resemble Figure 17-22 unless you delete the automatically generated Height, Width, and Margin settings.

> NOTE The project that contains the windows displayed in Figures 17-22 and 17-23 is in the WpfDemo2 folder on your Student Data Disk.

Figure 17-24 shows the code between the <Grid> tags with a newly added TextBox in the shaded statement. This TextBox is docked to the right side of the containing Grid, so now TextBoxes are anchored to all four sides, and the area left over for the last TextBox is in the center of the Grid. Figure 17-25 shows the application when it first executes, and Figure 17-26 shows the application after the user has significantly reduced the Window's size.

```
<Grid>
    <DockPanel>
        <TextBox Background="Yellow" DockPanel.Dock="Top">
        This is the top</TextBox>
        <TextBox Background="Yellow" DockPanel.Dock="Bottom">
        This is the bottom</TextBox>
        <TextBox Background="Honeydew" DockPanel.Dock="Left">
        This is left</TextBox>
        <TextBox Background="Honeydew" DockPanel.Dock="Right">
        This is right</TextBox>
        <TextBox Background="LightCoral">
        This always fills the space left over.</TextBox>
    </DockPanel>
</Grid>
```

Figure 17-24 XAML code that docks five TextBox objects

![](img/eb7f478c8faf5839c481ed4df6f56c8b_809_0.png)

![](img/eb7f478c8faf5839c481ed4df6f56c8b_809_1.png)

> NOTE
> The project that creates the windows shown in Figures 17-25 and 17-26 is in the WpfDemo3 folder on your Student Disk.

## TWO TRUTHS AND A LIE: USING WPF CONTROLS AND LAYOUTS

- 1. WPF has more than 50 built-in controls, including buttons, dialog boxes, layouts, and menus.
- 2. WPF applications support relative positioning, which involves placing components in positions that depend on the border of their containers and the placement of other components.
- 3. With absolute positioning, a system negotiates appropriate positions of parent controls in a child container.

## AN INTRODUCTION TO DATA BINDING

The most important business applications are likely to use data. Many user interface applications provide users with the means to view data, and possibly to edit it. For example, Internet stores need to display their inventory and allow users to make selections from it. For WPF applications, the work of storing and accessing data can be provided through data entry, accessing files, and accessing databases. The role of WPF is to display data in controls and, if an application is allowed to edit data, to store changes back into the object from which the data came.

> NOTE
> You have probably heard the term engine used in the more specific term search engine, which is software used to find information on the Internet.

To simplify application development, WPF provides a data binding engine to perform these steps automatically. (An engine is software that is the “working part” of a program, as opposed to the parts that affect appearance.) The core unit of the data binding engine is the Binding class, whose job is to bind a control (also called the binding target) to a data object (also called the binding source). This relationship is illustrated in Figure 17-27.
