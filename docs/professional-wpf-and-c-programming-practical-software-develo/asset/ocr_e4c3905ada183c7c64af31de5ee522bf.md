```
listBoxDirectory.Items.Add (folder);
}
}
```

# 1.6. Menu Controls

Menu controls are used to group related actions or to provide contextual assistance. A menu bar is a graphical control element which contains drop-down menus.

# 1.6.1. Menu Control

Menu control represents a Windows menu control that enables you to hierarchically organize elements associated with commands and event handlers.

> Note: Menu is an ItemsControl, which means it can contain a collection of objects of any type (such as string, image, or panel).

The Menu control presents a list of items that specify commands or options for an application. Typically, clicking an item on a menu opens a submenu or causes an application to carry out a command.

```
Menu control - XAML Code
<Menu
Name="menu1" DockPanel.Dock="Top" HorizontalContentAlignment="Stretch"
VerticalContentAlignment="Top" Height="23" VerticalAlignment="Top">
<MenuItem Header="File" />
<MenuItem Header="Management">
<MenuItem Header="Search"
Click="MenuItem_Click" />
<MenuItem Header="Photo"
Click="MenuItem_Click_1" />
<MenuItem Header="Student"
Click="MenuItem_Click_2" />
<MenuItem Header="Employee"
```