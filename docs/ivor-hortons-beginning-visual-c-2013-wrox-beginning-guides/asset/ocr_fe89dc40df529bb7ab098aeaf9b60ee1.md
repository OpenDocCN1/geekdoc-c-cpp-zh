# Running the Extended Example

Assuming that there are no typos, the compiled and linked program should run without error. When you run the program, you should see the window shown in Figure 13-8.

The new menus are in place on the menu bar, and you can see that the items you have added to the menu are all there and you should see the prompt message in the status bar that you provided in the properties box when the mouse cursor is over a menu item. You can also verify that Alt+C and Alt+L work. Ideally, the currently selected items in the Color and Element menus should be checked as a cue to the current state. Let's look at how you can arrange for that to happen.

![](bbox=[0.48, 0.1, 0.88, 0.32])

FIGURE 13-8

# Adding Menu Update Message Handlers

To set the checkmark correctly for the new menus, you need to add the second kind of message handler, UPDATE_COMMAND_UI (signifying “update command user interface”) for each of the menu items. These handlers are intended for updating the properties of the menu items before the menu is displayed.

Go back to viewing the IDR_SKETCHTYPE menu in the editor window. Right-click the Black item in the Color menu and select Add Event Handler. You can then select CSketchDoc as the class and UPDATE_COMMAND_UI as the message type, as shown in Figure 13-9.

![](bbox=[0.09, 0.6, 0.69, 0.93])

FIGURE 13-9