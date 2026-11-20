
also change the Text property (in the Appearance category) to CLRSketcher. This changes the text in the title bar for the application window. If you go back to the Form1.h tab in the editor window, you’ll see that the code in the InitializeComponent() function has been altered to reflect the property changes you have made. As you’ll see, the Properties window is a fundamental tool for implementing support for GUI components in a Forms-based application.

Note that you can also arrange for the application window to be maximized when the program starts by setting the value for the WindowState property. With the default Normal setting, the window is the size you have specified, but you can set the property to Maximized or Minimized by selecting from the list of values for this property.

## How the Application Starts

Execution of the application begins, as always, in the main() function, and this is defined in the CLRSketcher.cpp file as follows:

```
int main(array<System::String ^> ^args)
{
    // Enabling Windows XP visual effects before any controls are created
    Application::EnableVisualStyles();
    Application::SetCompatibleTextRenderingDefault(false);

    // Create the main window and run it
    Application::Run(gcnew Form1());
    return 0;
}
```

The main() function calls three static functions that are defined in the Application class that is defined in the System::Windows::Forms namespace. The static functions in the Application class are at the heart of every Windows Forms application. The EnableVisualStyles() function that is called first in main() enables visual styles for the application. The SetCompatibleTextRenderingDefault() function determines how text is to be rendered in new controls based on the argument value. A value of true for the argument specifies that the Graphics class is to be used, and a false value specifies that the TextRenderer class is to be used. The Run() function starts a Windows message loop for the application and makes the Form object that is passed as the argument visible. An application running with the CLR is still ultimately a Windows application, so it works with a message loop in the same way as all other Windows applications.

## Adding a Menu to CLR Sketcher

The IDE provides you with a standard set of controls that you can add to your application interactively through the Design window. Press Ctrl+Alt+X or select from the View menu to display the Toolbox window. The window containing the list of available groups of controls is displayed, as shown in Figure 15-17.

![](img/285328c3dc38864544b261ce1963585c_973_0.png)

### FIGURE 15-17

The block in the Toolbox window, labeled All Windows Forms, lists all the controls available for use with a form. You can click the [unfilled] symbol for the All Windows Forms tab (if it is not already expanded) to see what is in it. This shows all the controls that you can use with Windows Forms. You can collapse any expanded group by clicking the [filled] symbol to the left of the block heading. The controls are also grouped by type in the list, starting with the Common Controls block. You may find it most convenient, initially, to use the group containing all the controls at the beginning of the list, but after you are familiar with what controls are available, it will be easier to collapse the groups and just have one group expanded at one time.

![](img/285328c3dc38864544b261ce1963585c_974_0.png)

### FIGURE 15-18

A menu strip is a container for menu items, so add one to the form by dragging a MenuStrip from the Menu & Toolbars group in the Toolbox window to the form; the menu strip attaches itself to the top of the form, below the title bar. You'll see a small arrow at the top right of the control. If you click this, a pop-up window appears, as shown in Figure 15-18.

The first item in the MenuStrip Tasks pop-up embeds the menu strip in a ToolStripContainer control that provides panels on all four sides of the form plus a central area in which you can place another control. The second item generates four standard menu items: File, Edit, Tools, and Help, complete with menu item lists. As you'll see in a moment, you can also do this without displaying this pop-up. The RenderMode menu enables you to choose the painting style for the menu strip, and you can leave this at the default selection. The Dock option enables you to choose on which side of the form the menu strip is to be docked, or you can elect to have it undocked. The GripStyle option determines whether the grip for dragging the menu around is visible or not. The Visual C++ 2010 menu strips have visible grips that enable you to move them around. Selecting the final Edit Items ... option displays a dialog box in which you can edit the properties for the menu strip or for any of its menu items.

If you right-click the menu strip and select Insert Standard Items from the pop-up, the standard menu items will be added; you'll be implementing only the File menu item, but you can leave the others there if you want. Alternatively, you can delete any of them by right-clicking the item and selecting Delete from the pop-up. I'll leave them in so they will appear in the subsequent figures.

To add the Element menu, click the box displaying “Type Here” and type E&lement. You can then click the box that displays below Element and type Line for the first submenu item. Continue to add the remaining submenu items by entering Rectangle, Circle, and Curve in successive boxes in the drop-down menu. To shift the Element menu to the left of the Help menu, select Element on the menu strip and drag it to the left of Help. Next, you can add the Color menu by typing &Color in the “Type Here” field on the menu strip. You can then enter Black, Red, Green, and Blue, successively, in the menu slots below Color to create the drop-down menu. After dragging Color to the left of Help, your application window should look like Figure 15-19.

![](img/285328c3dc38864544b261ce1963585c_975_0.png)

### FIGURE 15-19

To check the default Color >> Black menu item, right-click the menu item and select Checked from the pop-up. Do the same for the Element >> Line menu item. All the code to create the menu is already in the application. You can see this if you select the Class View tab, select the [unfilled] symbol next to CLRSketcher to extend the tree, then click CLRSketcher in the tree, and finally double-click the Form1 class name. The code for the Form1 class displays in a new tabbed window. Around line 39, you'll see the class members that reference the menu items, and you'll see the code creating the objects that encapsulate the menu items in the body of the InitializeComponent() member of the Form1 class. It's worth browsing the code in this function from time to time as you develop CLR Sketcher, because it will show you the code for creating GUI components as well as how delegates for events are created and registered. The code in the Form1 class definition will grow considerably and look pretty daunting as you increase the capabilities of the application, but you always can navigate through it relatively easily using Class View.

You can add shortcut key combinations for menu items by setting the value of the ShortcutKeys property. Figure 15-20 shows this property for the Line menu item.

![](img/285328c3dc38864544b261ce1963585c_975_1.png)

### FIGURE 15-20

Select the modifier or modifiers by clicking the checkboxes, and select the key from the drop-down list. Figure 15-20 shows Ctrl+Shift+L specified as the shortcut key combination. You can control whether or not the shortcut key combination is displayed in the menu by setting the value of the ShowShortcutKeys property appropriately. Take care not to specify duplicate key combinations for shortcuts.

The next step is to add event handlers for the menu items.

## Adding Event Handlers for Menu Items

Event handlers are delegates in a C++/CLI program, but you hardly need to be aware of this in practice because all the functions that are delegates will be created automatically. Return to the Design tab by clicking on it. You can start by adding handlers for the items in the Element menu.

If it is not already visible, extend the Element drop-down menu on the form by clicking it, then right-click the Line menu item and select Properties from the pop-up. Click the Events button in the Properties window (the one that looks like a lightning flash) and double-click the Click event at the top of the list. The IDE will switch to the code tab showing the delegate function for the menu item, which looks like this:

```
private: System::Void lineToolStripMenuItem_Click(System::Object^  sender, System::EventArgs^  e)
{
}
```

I have rearranged the code slightly to make it easier to read. This function will be called automatically when you click the Line menu item in the application. The first parameter identifies the source of the event, the menu item object in this case, and the second parameter provides information relating to the event. You'll learn more about EventArgs objects a little later in this chapter. This function has already been identified as the event handler for the menu item with the following code:

```
this->lineToolStripMenuItem->Click += gcnew System::EventHandler(
this, &Form1::lineToolStripMenuItem_Click);
```

This is in the InitializeComponent() function, located at about line 364 in the Form1.h listing on my system, but if you deleted the surplus standard menu items, it will be a different line; you'll find it in the section labeled in comments as // lineToolStripMenuItem.

You can add event handlers for all the menu items in the Element and Color menus in the same way. If you switch back to the Design tab and you have not closed the Properties window, clicking a new menu item will display the properties for that item in the window. You can then double-click the Click property to generate the handler function. Note that the names of the handler functions are created by default, but if you want to change the name, you can edit it in the value field to the right of the event name in the Properties window. The default names are quite satisfactory in this instance, though.
