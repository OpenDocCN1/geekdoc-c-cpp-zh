resize the strip or its parent form, and fully supporting different operating system (OS) themes and rendering schemes.

All the different flavors of the ToolStrip control have some common traits:

+   - A design-time smart tag provides quick and easy access to common commands.

+   - In-place editing of child controls is supported. (For example, a point-and-click interface is offered for adding, removing, and altering items within the ToolStrip, StatusStrip, or MenuStrip.)

+   - An Items Collection Editor dialog box enables you to gain more fine control over child control properties and enables add/reorder/remove actions against the child controls.

+   - Tool strips support a pluggable rendering model; you can change the visual renderer of a tool strip to a canned rendering object or to a custom object to obtain absolute control over the appearance of the tool strip.

From the initial form design, you know that you need menus, toolbars, and status bars, so the ToolStrip control and its descendants play a crucial role.

# Creating a Menu

MenuStrip controls enable you to visually construct a form's main menu system. Dragging and dropping this control from the Toolbox onto the blank form automatically docks the menu strip to the top of the form (see Figure 20.18).

![](bbox=[0.14, 0.48, 0.86, 0.81])

FIGURE 20.18 A menu positioned on the form.

After you place this control on the form, selecting the MenuStrip control activates the smart tag glyph. (Smart tags are covered in Chapter 7, “Working with Visual Studio’s Productivity Aids.”) Clicking the smart tag enables you to quickly do three things:

+   - Automatically insert standard items onto the menu