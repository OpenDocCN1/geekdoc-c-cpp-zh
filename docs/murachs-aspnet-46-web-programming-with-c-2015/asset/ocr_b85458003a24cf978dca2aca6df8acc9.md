# A property of the file upload control

| Property | Description |
| :--- | :--- |
| AllowMultiple | If True, the user can upload more than one file. |

# Properties and methods of the FileUpload class

| Property | Description |
| :--- | :--- |
| HasFile | If True, the user has selected a file to upload. |
| FileName | The name of the file to be uploaded. |
| PostedFile | The HttpPostedFile object that represents the file that was posted. You can use this object's ContentLength property to determine the size of the posted file. |
| Method | Description |
| SaveAs(string) | Saves the posted file to the specified path. Throws an error if the path doesn't exist. |

# A label, file upload control, and button control in a browser

![](bbox=[0.15, 0.41, 0.5, 0.48])

# The aspx code for the controls

```
```asp
<asp:FileUpload ID="FileUpload1" runat="server" />
<asp:Button ID="btnUpload" runat="server" Text="Upload"
    OnClick="btnUpload_Click" />
```
```

# The Click event handler for the button control

```
```csharp
protected void btnUpload_Click(object sender, EventArgs e)
{
    if (FileUpload1.HasFile) {
        string path = "C:\\Uploads\\" + FileUpload1.FileName;
        try {
            FileUpload1.SaveAs(path);
            lblMessage.Text = $"File uploaded to {path}.<br>" +
                $"File size is {FileUpload1.PostedFile.ContentLength}.";
        }
        catch(System.IO.DirectoryNotFoundException ex) {
            lblMessage.Text = ex.Message;
        }
    }
}
```
```

# Description

+   - The file upload control displays a text box and a Browse button that lets the user browse the file system to locate a file to be uploaded. You must provide a control to post the page.
+   - In the code-behind file, you must call the SaveAs method of the upload control to save the file.