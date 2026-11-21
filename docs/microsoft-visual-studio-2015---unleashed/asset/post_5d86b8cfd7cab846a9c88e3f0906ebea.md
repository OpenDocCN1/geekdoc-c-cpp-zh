
![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1033_0.png)

FIGURE 21.3 Creating a new WPF application.

This template takes care of adding the necessary WPF namespaces for us; the project also includes a file that implements the default window for the application: MainWindow.xaml. Double-clicking the Window1.xaml file launches the designer, which is shown in Figure 21.4.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1033_1.png)

FIGURE 21.4 The WPF Designer.

## XAML and Design Panes

The WPF Designer offers two different views: the visual representation of the window and the XAML that implements the window. You can make changes to the window and its controls by either editing the XAML or changing elements on the design surface. Either way, the designer keeps both in sync.

You can configure the position and layout of the XAML and design panes in the following ways:

- The Swap button swaps the positions of the XAML and design panes with one another.
- Vertical Split button tiles the panes vertically.
- The Horizontal Split button tiles the panes horizontally.
- The Collapse/Expand Pane button minimizes or restores the bottom or leftmost pane (depending on the view mode you are in).

Figure 21.5 shows the location of these pane management buttons on the designer.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1034_0.png)

FIGURE 21.5 Controls for configuring the XAML and designer panes.

### Tip

If you are lucky enough to have a multimonitor setup, the vertical split view is particularly helpful because you can display your XAML code on one screen and your visual design surface on another.

We interact with the designer in the same way we interact with other design surfaces or code editors: Controls can be placed on the design pane from the Toolbox and then manipulated, and we can use the XAML pane to handcraft or alter XAML (with complete IntelliSense and formatting).

For the most part, control placement and positioning works the same as it does in the Windows Forms designer. There are a few minor exceptions: the WPF Designer has some unique visualizations for displaying snap lines and control sizing (see Figure 21.6).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1035_0.png)

FIGURE 21.6 Sizing and positioning indicators.

## The Property Window

As expected, when you have a control selected in the designer, you can manipulate its attributes using the Properties window. The WPF Properties window has some significant differences over its Windows Forms sibling. It supports two unique ways for locating control properties. Besides the categorized and alphabetic display modes, you can group and sort properties by source. This is great for quickly looking at those properties, for instance, that have their value set explicitly in XAML or that have values that are currently being inherited down from a style. The WPF Properties window also enables you to search for properties of the control by typing in a search box. As you type, the window automatically filters the property list to just those that match your search criteria. Figure 21.7 shows an image of the Properties window.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1036_0.png)

FIGURE 21.7 The WPF Designer Properties window.

## The Zoom Control

One additional item is present with the WPF designer: a zoom control. Perched in the small toolbar at the bottom of the design page, this drop-down can be used to zoom in or out on the current window from 3% to 6400% of the window's actual size. Figure 21.8 shows the magnification control, and Figure 21.9 shows our Push Me button (and container window) at 8 times magnification.

### Magnification

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1036_1.png)

FIGURE 21.8 The zoom control.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1037_0.png)

FIGURE 21.9 A button at 800% magnification.

### Tip

The zoom control is particularly useful when you have a complex form layout with a lot of snap lines and nested/layered controls amassed in a certain area. By zooming in on the area, you can get a crisp view of where things are positioned, and it becomes much easier to select or position the control you want instead of one of its neighbors. By zooming out, you can get a thumbnail look at your window to see how your overall look and feel are shaping up.

The XAML pane also has a zoom control; this can prove useful when you want to zoom out to quickly drill through lines or code or zoom in for readability or presentation purposes.

## Programming with WPF

With the basics out of the way, it's time for a more in-depth discussion of the various controls and technologies that you typically encounter when creating a WPF-powered application. After firmly grounding ourselves in these topics, we then move on to build a simple application, end to end, using the WPF Designer.

## Layout

Because software needs to present controls and data on a screen for visual consumption by users, the layout (or how things are arranged onscreen) becomes an important design feature. Good layout systems not only have to enable developers to structure controls in a coherent fashion, but also need to be robust in terms of how they handle things such as window resizing and flow.

In WPF, layout is exercised through a set of container controls called panels. Each panel is uniquely suited for a specific layout scenario, and the capability to combine them with one another means that the layout system in WPF can handle a large number of different control organization scenarios. The key point to understand with panels is that, as containers, they are responsible for the positioning (and in some cases, the sizing) of all the controls placed within. This means that the individual child controls themselves don't need to be aware of the specific layout system they are participating in, which greatly simplifies the code and architecture.

Table 21.1 lists the available layout panel controls.

| Class | Description |
|---|---|
| Canvas | A container control with no built-in layout logic |
| DockPanel | Panel that enables docking of its child elements |
| Grid | A container control that allows child objects to be positioned within columns and rows |
| StackPanel | A container control that implements horizontal and vertical stacking behavior for its child controls |
| WrapPanel | Panel that will automatically wrap elements to a new row as needed |

TABLE 21.1 The WPF Layout Panels

Let's examine these controls and their subtypes one by one.

## The Canvas Control

The Canvas control is unique among all the layout controls because it is the only one that actually performs no layout at all. It is functionally similar to the GroupBox control that you might have used with a Windows Forms project: child objects that are placed within a Canvas control are placed using coordinates relative to the canvas itself. No automatic resizing, flow layout, or positioning is done on behalf of the child controls by the canvas. If any such logic is needed, you need to implement it yourself. This highlights the purpose of the Canvas control: providing the developer with the absolute control to position things as desired.

In Figure 21.10, we have a Canvas control with four buttons in a unique arrangement. They are all positioned relative to the sides of the Canvas container.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1039_0.png)

FIGURE 21.10 Four buttons in a Canvas.

Here is the XAML.

Click here to view code image

```
<Window x:Class="ContosoAvalon.Canvas"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
Title="Canvas" Height="300" Width="300">
<Canvas>
<Button Canvas.Left="102" Canvas.Top="11"
Height="23" Name="button1"
Width="75">Button</Button>
<Button Canvas.Left="47" Canvas.Top="38"
Height="23" Name="button2"
Width="75">Button</Button>
<Button Canvas.Right="46" Canvas.Top="38"
Height="23" Name="button3"
Width="75">Button</Button>
<Button Canvas.Left="102" Canvas.Top="99"
Height="23" Name="button4"
Width="75">Button</Button>
</Canvas>
</Window>
```

Note that we have provided coordinates that are relative to a specified side of
the canvas. If we resize the window, the buttons move accordingly. Unless of
absolutely need to manually specify control positions (as may be the case, for
instance, if you are arranging controls in a nonstandard way or using controls
to "draw" something in a window), it is recommended that you use one of the
other panels that automatically perform the layout you need.
