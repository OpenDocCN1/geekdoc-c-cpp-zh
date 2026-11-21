
## How to set the properties that work with menu items

Each menu and menu item you create is a separate object that has its own properties. When you use the techniques described in the last figure to create a menu or menu item, you use the Menu Designer and its shortcut menus to set the properties for each menu item. Typically, that’s the easiest way to set properties for the selected menu item. However, you can also use the Properties window to change the properties for the selected menu item.

Figure 25-5 summarizes some of the properties for menu items that you’re most likely to set. To start, you can use the Form Designer to set these properties at design-time. For example, you can use the ShortcutKeys and ShowShortcutKeys properties to define and display a shortcut key (such as Ctrl+C) for a menu item. Then, if necessary, you can use code to change these properties at runtime. For example, you can use the Checked property to display or hide a check mark next to a menu item. Or, you can use the Enabled and Visible properties to disable or hide a menu item.

## How to write code that works with menu items

The first example in figure 25-5 shows the event handler for the Click event of the Clear item of the Action menu. Since the Click event is the default event for a menu item, you can generate the declaration for the event handler by double-clicking the menu item in the Menu Designer. Then, you can use the Code Editor to enter the code that’s executed by the event handler.

The second example shows the handler for the Click event of the Calculate item of the Action menu. Since this menu item provides the same functionality as the Calculate button, the lone statement in this event handler calls the event handler for the Click event of the Calculate button. To get this to work correctly, both of the parameters for the mnuCalculate_Click method are supplied as arguments for the btnCalculate_Click method.

The third example shows another way to handle the Click event for the Calculate item of the Action menu. Here, this event handler calls the PerformClick method of the Calculate button. This causes the event handler for the Click event of the Calculate button to be executed.

Of course, you can handle this situation more elegantly by wiring both events to the same event handler. For example, you could wire the Click event for the Calculate menu item and the Calculate button to an event handler named Calculate_Click. For a refresher course on wiring event handlers, see chapter 6.

## Common menu item properties

| Property | Description |
| :--- | :--- |
| Text | The text that will appear in the menu for the item. To provide an access key for a menu item, include an ampersand (&) in this property. |
| Name | The name that's used to refer to the menu item in code. |
| Checked | Determines if a check mark appears to the left of the menu item when it's selected. |
| Enabled | Determines if the menu item is available or grayed out. If a menu item is disabled or enabled, all items subordinate to it are disabled or enabled. |
| Visible | Determines if the menu item is displayed or hidden. If a menu item is hidden or displayed, all items subordinate to it are hidden or displayed. |
| ShortcutKeys | Specifies the shortcut key associated with the menu item. |
| ShowShortcutKeys | Determines if the shortcut key is displayed to the right of the menu item. |

## Code for a menu item that clears four controls

```csharp
private void mnuClear_Click(object sender, EventArgs e)
{
    txtMonthlyInvestment.Text = "";
    txtInterestRate.Text = "";
    txtYears.Text = "";
    txtFutureValue.Text = "";
}
```

## Code for a menu item that calls another event handler

```csharp
private void mnuCalculate_Click(object sender, EventArgs e)
{
    btnCalculate_Click(sender, e);
}
```

## Another way to call another event handler

```csharp
private void mnuCalculate_Click(object sender, EventArgs e)
{
    btnCalculate.PerformClick();
}
```

## Notes

- The Click event is the default event for a menu item. You can code an event handler for this event just as you would for any other Click event.
- If a menu item executes the same code as another event handler, you can call that event handler instead of duplicating its code. You can use the PerformClick method of another button or menu item to cause its event handler to be executed. Or, you can use the Events list in the Properties window to wire the Click event to an existing event handler.

## How to develop MDI applications

If the application you're developing requires multiple instances of one or more forms, you may want to use a multiple-document interface. That way, you can create a parent form that acts as a container for all of the child forms. Then, you can provide a Window menu to make it easier to display and manage the child forms.

## How to create parent and child forms

Figure 25-6 shows the design of a parent form for the Financial Calculations application that provides File and Window menus to access its child forms. To create parent and child forms, you begin by adding standard Windows forms to your project. Then, you set the IsMdiContainer property of the parent form to true to identify it as the parent form, and you set the MdiParent property of the child forms to the name of the parent form.

To do that, you can use the Form Designer to set the IsMdiContainer property at design-time, and you can use the Code Editor to write code that sets the MdiParent property at runtime. In the next figure, you’ll learn how to write this code, and you’ll learn how to write code that uses the ActiveMdiChild property and the LayoutMdi method.

## An application with one parent form and two child forms

![](img/71238040e6ebdb807ff663de9d2d2b61_836_0.png)

## Properties and methods for a parent form

| Property/Method | Description |
|---|---|
| `IsMdiContainer` | At design-time, you set this property to true to indicate that the form is a parent form. |
| `ActiveMdiChild` | At runtime, you can use this property to retrieve a reference to the active child form. |
| `LayoutMdi (mdiLayout)` | At runtime, you can use this method to arrange all child forms. To do that, you can specify one of the members of the MdiLayout enumeration: Cascade, TileVertical, TileHorizontal, and so on. |

## Typical property setting for a child form

| Property | Description |
|---|---|
| `MdiParent` | At runtime, you can set this property to specify the parent form for a child form. |

## Note

- An MDI application can also include forms that aren’t parent or child forms. These forms are typically modal forms like the ones that you learned about in chapter 10.

## How to write code that works with parent and child forms

Figure 25-7 shows some coding techniques that you can use to work with parent and child forms. To start, the first example shows you how to create and display a new instance of a child form. You create a new instance using the new keyword just as you do for any class. Then, you set the MdiParent property of the form to the parent form. To do that, you can use the this keyword to identify the parent form. Finally, you use the Show method to display the form.

Because there may be more than one instance of a child form displayed at the same time, you can’t refer to an individual form by name. Instead, you need to use the ActiveMdiChild property of the parent form to refer to the child form that currently has the focus. You can see how this works in the second example in this figure. Here, the first statement uses the ActiveMdiChild property to return a reference to the active child form. Then, it uses the Close method to close that form.

The next code example shows how you can use the LayoutMdi method of the parent form to arrange the child forms. To do that, you use the members of the MdiLayout enumeration. These members let you tile the windows vertically or horizontally or arrange them in a cascaded layout.

All of the code in this figure is executed in response to the Click event of a menu item, which occurs when the user selects the item. For example, the code that creates and displays a new instance of a child form is executed in response to the user selecting the New Future Value item from the File menu. The code that closes the active child form is executed in response to the user selecting the Close item from the File menu. And the code that arranges the child forms is executed in response to the user selecting the Tile Vertical item from the Window menu.

Whenever you need to display and organize the child forms of an MDI application, you can use menus in the parent form to do that. For example, it’s common for a parent form to contain a File menu that allows you to display child forms, close the active child form, and exit the application, which closes all open child forms. Similarly, it’s common for a parent form to contain a Window menu that allows the user to cascade or tile all child forms. If you set the MdiWindowListItem property of the MenuStrip control to the name of the Window menu, this menu will also display a list of all the open child forms as shown in this figure.

However, when you want to use menus that work directly with a child form, you can add the menus to that child form. If, for example, you want to add a Clear menu item that clears all the text boxes on a child form, you can add that item to a menu on the child form. Then, the menus for the active child form will be displayed to the right of the menus for the parent form. In this figure, for example, the Action menu that’s displayed to the right of the Window menu is actually coded in the active child form, the Future Value form. As a result, when you run the Financial Calculations application and select the Future Value child form, this Action menu is automatically appended to the parent form’s menus.
