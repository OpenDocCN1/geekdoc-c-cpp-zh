Update the items in Interface Builder as follows:

+   - The Back and Forward buttons can be connected to the existing outlets in the example code. These buttons use the `Bordered` style and have their Titles set as text.
+   - Create two additional outlets for the Reload and Stop buttons. They should be updated to use the `Plain` style and instead of display text choose one of the built-in Identifiers (`Refresh` and `Stop`, respectively). The other style options are listed in Table 4-3.
+   - Use the Fixed and Flexible spacing controls to arrange the icons in exactly the location you want.

# TABLE 4-3: UIBarButtonItemStyle Options

| VALUE | DESCRIPTION |
| :--- | :--- |
| Bordered | Button is displayed with a round-rectangle border. |
| Plain | Borderless button that glows when tapped. |
| Done | Similar to the `Bordered` style but with a blue background. Should be used only if the view will be dismissed when tapped. |

Table 4-4 shows the available system values for toolbar buttons — if your application performs a similar function to what these options describe, you should use the system icon to adhere to Apple’s consistent user interface. Conversely, you should _not_ use a system icon for a feature that is not equivalent to the built-in functionality — this confuses the user and should instead be represented by a custom icon or text.

# TABLE 4-4: UIBarButtonSystemItem Options

| VALUE | IMAGE | DESCRIPTION |
| :--- | :--- | :--- |
| Add | | Icon containing a plus sign (+) |
| Edit | | Localized text |
| Done | | Localized text |
| Cancel | | Localized text |
| Save | | Localized text |
| Undo | | Text "Undo" |
| Redo | | Text "Redo" |
| Compose | | Icon of a notepad with a pencil (used in Mail app) |