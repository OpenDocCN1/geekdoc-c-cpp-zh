```
</CommandTable>
```

The Symbols and the Commands nodes are the two important parts of the file to pay attention to. Within the Symbols node, we set up the unique globally unique identifiers (GUIDs) and IDs that are used to refer to various elements of our commands. Each of these is represented using an IDSymbol element within the VSCT. In Listing 15.2, you can clearly see multiple IDSymbol entries created for a variety of things including icons, menu groups, and actual commands.

The Commands node defines the commands themselves, including how they are displayed within the Visual Studio UI.

Because the Symbols node ends up defining the keys to our commands (and to other items referenced within the file), we have to start the processing of adding a command by first adding its compound key to the Symbols node.

Then we add corresponding entries into the Commands node to configure menus, buttons (which are best thought of as menu items), combos (combo boxes), bitmaps (icons to be associated with the command), and groups (logical groupings of different commands).

We'll tie all this together in the sample extension project later in the chapter. For now, understand that adding a command to your extension will always involve the following steps:

+   1. Define the GUID/ID composite key for your command by adding an IDSymbol element into the VSCT file. You will need a separate IDSymbol entry for every command, menu, group, and so on.
+   
+   2. Define the UI for the command by adding an appropriate entry in the Commands node within the VSCT file. For example, to expose your command via a button (for example, a menu item or button on a toolbar), create a Button element. If you also want to attach an icon to your command UI, you would define a Bitmap element within the Bitmaps node.
+   
+   3. Implement the code to execute the command. Add code to the MenuItemCallback routine.

# A Sample Extension: Color Selector

To cap this discussion of add-ins, let's look at the process of developing a functioning package from start to finish. This extension is a color picker. It enables users to click an area of a color palette, and the package emits code to create an instance of a color structure that matches the selected color from the palette. Here is a summary list of requirements for the add-in:

+   - In a tool window, it displays a visual color palette representing all the possible colors.
+   - As the mouse pointer is moved over the palette, the control displays the Red, Green, and Blue values for the point directly under the mouse pointer.
+   - If a user clicks the palette, it takes the current RGB values and copies the correct C# code to implement a matching Color struct onto the clipboard