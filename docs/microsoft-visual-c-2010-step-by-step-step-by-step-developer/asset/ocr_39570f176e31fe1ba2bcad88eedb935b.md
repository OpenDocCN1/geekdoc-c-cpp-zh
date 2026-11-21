This code creates a new instance of the SaveFileDialog class and sets its properties. The following table describes the purpose of these properties.

| Property | Description |
| :--- | :--- |
| DefaultExt | The default file name extension to use if the user does not specify the extension when providing the file name. |
| AddExtension | Enables the dialog box to add the file name extension indicated by the DefaultExt property to the name of the file specified by the user if the user omits the extension. |
| FileName | The name of the currently selected file. You can populate this property to specify a default file name or clear it if you don't want a default file name. |
| InitialDirectory | The default directory to be used by the dialog box. |
| OverwritePrompt | Causes the dialog box to warn the user when an attempt is made to overwrite an existing file with the same name. For this to work, the ValidateNames property must also be set to true. |
| Title | A string that is displayed on the title bar of the dialog box. |
| ValidateNames | Indicates whether file names are validated. It is used by some other properties, such as OverwritePrompt. If the ValidateNames property is set to true, the dialog box also checks to verify that any file name typed by the user contains only valid characters. |

+   3. Add the following if statement (and closing brace) shown in bold type to the saveMember_Click method. This statement encloses the previous code that creates the StreamWriter object and writes the member details to a file:

```
if (saveDialog.ShowDialog().Value)
{
    using (StreamWriter writer = new StreamWriter("Members.txt"))
    {
        // existing code
        ...
    }
}
```

The ShowDialog method displays the Save File dialog box. The Save File dialog box is modal, which means that the user cannot continue using any other forms in the application until the user has closed this dialog box by clicking one of its buttons. The Save File dialog box has a Save button and a Cancel button. If the user clicks Save, the value returned by the ShowDialog method is true; otherwise, it is false.

The ShowDialog method prompts the user for the name of a file to save to but does not actually do any saving—you still have to supply that code yourself. All it does is provide the name of the file that the user has selected in the FileName property.