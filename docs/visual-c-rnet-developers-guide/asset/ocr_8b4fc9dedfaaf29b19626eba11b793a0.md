There are situations where you may not want to add all of the default buttons normally provided by Windows Help to your help file. For example, the Browser buttons aren't important if you don't define a browse (+ footnote) in one of your RTF files. The Buttons tab, shown here, allows you to define the buttons used with your help window.

![](bbox=[0.22, 0.16, 0.57, 0.38])

All ancillary procedure and reference windows lack both the Contents and Index buttons. Main windows contain both of these buttons by default as well as the Print and Back buttons. On the other hand, a Main window won't allow you to select the Help Topics button. Unlike other window types, an error message window has no restrictions. You can include any of the default buttons that you like on it.

The Color tab contains two fields: Nonscrolling Area Color and Topic Area Color. Each has a Change button. Click Change to display a color palette. Selecting a different color from the palette changes the appearance of the help window.

The Macros tab displays the macros defined for your help file. The Main window always uses the macros in the CONFIG section of the project file. The macros you see in this section are self-executing—that's why Help Workshop adds the macros in the CONFIG section to the Main window. Adding a new macro to the Main window always adds it to the CONFIG section of the help project file. Adding macros to other windows changes the way those windows appear in comparison to the Main window. For example, if you add a browse to one of the ancillary windows, you might need to add macros to handle new conditions. Each ancillary window has a special CONFIG-<window name> section in the help project.

> **Tip**
> 
> Another way to access the Macros dialog for the Main window is to click on the Config button on the Main window.

# # Mapping Help Topics

If you don't map the topic identifiers in your help file to a help context number, you can't attach context-sensitive help to the controls in your application. You'll see how this works in the section that follows on adding context-sensitive help to your application.

Adding a map is easy. Click Map to display the Map dialog. This is where you define the relationship between a topic identifier and a context number. The topic identifier is set equal to a help context number. It's followed by a comment that describes the entry.

There are many ways to keep the context numbers straight. I usually start at 1 and count up until I reach the last topic identifier for small help files. Large help files require something a