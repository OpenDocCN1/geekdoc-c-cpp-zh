# Note

Visual Studio has done away with the Refactoring menu that used to appear at the top of the tool in favor of the Quick Actions menu directly inside the code editor.

# Using the Quick Actions Menu

Figure 9.1 shows the Quick Actions menu being invoked via the keyboard shortcut (Ctrl+.) or a right-click on the method signature (and choosing Quick Actions from the context menu). Notice the light bulb on the left and the menu that unfolds. The options in the menu are context sensitive to actions you could take on the highlighted code. In this case, the only option is to change the method signature (reorder the parameters) within the selected constructor for the InvoiceLineItem class.

![](bbox=[0.117, 0.328, 0.883, 0.665])

FIGURE 9.1 Use Ctrl+. to access the Quick Actions menu to refactor your code.

Notice in Figure 9.1 that there is no preview of your possible changes. This is because the Change Signature refactor option has too many options, and it would be confusing to put all of them in the preview window. To finish invoking this refactor, click on the Change Signature menu item next to the light bulb. This brings up the Change Signature dialog as shown in Figure 9.2. From here you can chance the order of parameters (move up/down buttons with arrows) and remove parameters.