# Shortcut Menus

Many Windows-based applications make use of pop-up menus that appear when you right-click form or control. These menus are usually context-sensitive and display commands that are applicable only to the control or form that currently has the focus. They are usually referred to as context or shortcut menus. You can easily add shortcut menus to a WPF application by using the ContextMenu class.

# Creating Shortcut Menus

In the following exercises, you will create two shortcut menus. The first shortcut menu is attached to the firstName and lastName text box controls and allows the user to clear these controls. The second shortcut menu is attached to the form and contains commands for saving the currently displayed member's information and for clearing the form.

> Note TextBox controls are associated with a default shortcut menu that provides Cut, Copy, and Paste commands for performing text editing. The shortcut menu that you will define in the following exercise will override this default menu.

# Create the firstName and lastName shortcut menu

+   1. In the Design View window displaying MainWindow.xaml, add the following ContextMenu element shown in bold type to the end of the window resources in the XAML pane after the style definitions:

```
<Window.Resources>
    ...
    <ContextMenu x:Key="textBoxMenu" Style="{StaticResource bellRingersFontStyle}" >
    <ContextMenu>
</Window.Resources>
```

This shortcut menu will be shared by the firstName and lastName text boxes. Adding the shortcut menu to the window resources makes it available to any controls in the window.

+   2. Add the following MenuItem element shown in bold type to the textBoxMenu shortcut menu:

```
<Window.Resources>
    ...
    <ContextMenu x:Key="textBoxMenu" Style="{StaticResource bellRingersFontStyle}" >
        <MenuItem Headers="Clear Name" Name="clearName" />
    </ContextMenu>
</Window.Resources>
```

This code adds a menu item called clearName with the legend “Clear Name” to the shortcut menu.