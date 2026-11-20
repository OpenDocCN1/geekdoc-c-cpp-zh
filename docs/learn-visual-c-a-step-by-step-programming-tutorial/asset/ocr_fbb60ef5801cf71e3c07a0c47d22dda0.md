# # FontDialog Control

# ## In Toolbox:

![](bbox=[0.4, 0.08, 0.6, 0.12])

# ## Below Form (Default Properties):

![](bbox=[0.4, 0.17, 0.6, 0.21])

Remember the Font dialog box that appears when you set a control Font property at design-time? That same dialog box is available for use in your Visual C# applications whenever you want to allow the user to change fonts. The FontDialog control provides display of the Font dialog box, allowing the user to choose font and font color.

# ### FontDialog Properties:

| Property | Description |
|---|---|
| Name | Gets or sets the name of the font dialog (I usually name this control dlgFont). |
| Color | Indicates selected font color. |
| Font | Indicates selected font. |
| MaxSize | Maximum font size (in points) user can select. |
| MinSize | Maximum font size (in points) user can select. |
| ShowColor | Indicates whether dialog box displays Color choice (default value is False). |
| ShowEffects | Indicates where the dialog box allows the user to specify strikethrough and underline. |

# ### FontDialog Methods:

+   - **ShowDialog**: Displays the dialog box. Returned value indicates which button was clicked by user (OK or Cancel).

To use the FontDialog control, we add it to our application the same as any control. It will appear in the tray below the form. Once added, we set a few properties. Then, we write code to make the dialog box appear when desired. The user then makes selections and closes the dialog box. At this point, we use the provided information for our tasks.

The ShowDialog method is used to display the FontDialog control. For a control named dlgFont, the appropriate code is: dlgFont.ShowDialog();

And the displayed dialog box is: