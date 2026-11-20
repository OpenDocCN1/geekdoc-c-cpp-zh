
## FileListBox Control

### In Toolbox:

![](img/da3db8c23c9184c7b36b2733f0aad18a_490_0.png)

### On Form (Default Properties):

![](img/da3db8c23c9184c7b36b2733f0aad18a_490_1.png)

The FileListBox control locates and lists files in the directory specified by its **Path** property at run-time. You may select the types of files you want to display in the file list box. You will notice most of its properties are very similar to those of the list box control studied in Class 3.

### FileListBox Properties:

| Name | Description |
| --- | --- |
| Name | Gets or sets the name of the file list box (three letter prefix for file list box name is **fil**). |
| BackColor | Gets or sets the file list box background color. |
| FileName | Contains the currently selected file name. |
| Font | Gets or sets font name, style, size. |
| ForeColor | Gets or sets color of text. |
| Items | Gets the Items object of the file list box. |
| Path | Contains the current path directory. |
| Pattern | Contains a string that determines which files will be displayed. It supports the use of * and ? wildcard characters. For example, using *.dat only displays files with the .dat extension. |
| SelectedIndex | Gets or sets the zero-based index of the currently selected item in a list box. |
| SelectionMode | Gets or sets the method in which items are selected in file list box (allows single or multiple selections). |

### FileListBox Events:

- **SelectedIndexChanged**: Occurs when the SelectedIndex property has changed (default event for this control).

If needed, the number of items in the list is provided by the **Items.Count** property. The individual items in the list are found by examining elements of the **Items.Item** zero-based array.

Typical use of FileListBox control:

- Set Name and Pattern properties.
- Monitor SelectedIndexChanged event for individual selections.
- Use Path and FileName properties to form complete path to selected file.

## Synchronizing the Drive, Directory, and File List Box Controls

The drive, directory and file list boxes are controls that can be used independently of each other. As such, there are no common properties or linking mechanisms. When used with each other to obtain a file name, their operation must be synchronized to insure the displayed information is always consistent.

When the drive selection is changed (drive list box SelectedValueChanged event), you need to update the directory list box path. For example, if the drive list box is named drvExample and the directory list box is dirExample, use the code: dirExample.Path = drvExample.Drive;

When the directory selection is changed (directory list box Change event), you must update the names displayed in the file list box. With a file list box named filExample, this code is: filExample.Path = dirExample.Path;

Once all of the selections have been made and you want the file name, you need to form a text string that specifies the complete path to the file. This string concatenates the Path and FileName information from the file list box. This should be an easy task, except for one problem. The problem involves the backslash (\\) character. If you are at the root directory of your drive, the path name ends with a backslash. If you are not at the root directory, there is no backslash at the end of the path name and you have to add one before tacking on the file name.

Example code for concatenating the available information into a proper file name (yourFile): string yourName;

```
string yourPath = filExample.Path;
if (yourPath[yourPath.Length - 1] == '\\') {
    yourFile = yourPath + filExample.FileName; }
else
{
    yourFile = yourPath + "\\\\" + filExample.FileName; }
```

This code checks the last character in the Path property to see if it is a backslash [we need to use two characters (\\) to represent a backslash to distinguish it from C# escape characters]. Note we only have to use properties of the file list box. The drive and directory box properties are only used to create changes in the file list box via code.

## Example 5-4

### Image Viewer

- 1. Start a new project. In this application, we search our computer's file structure for graphics files and display the results of our search in an picture box control.

- 2. First, place a group box control on the form. In this group box, place a drive list box, directory list box, file list box, a text box and three labels. Make sure you have added the three legacy list box controls to your toolbox using instructions provided earlier. Add a second group box. In that group box, place a picture box control and four radio buttons. The form should look like this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_497_0.png)

- 3. Set properties of the form and each control.

**Form1:**
- Name: frmImage
- FormBorderStyle: FixedSingle
- StartPosition: CenterScreen
- Text: Image Viewer

**groupBox1:**
- Name: grpFile
- BackColor: Red
- Text: [Blank]

**txtBox1:**
- Name: txtImage
- BackColor: Yellow
- MultiLine: True

**label1:**
- ForeColor: Yellow
- Text: Files:

**driveListBox1:**
- Name: drvImage

**label2:**
- ForeColor: Yellow
- Text: Directories:

**dirListBox1:**
- Name: dirImage

**label3:**
- ForeColor: Yellow
- Text: Drives:

**fileListBox1:**
- Name: filImage
- Pattern: *.bmp;*.ico;*.wmf;*.gif;*.jpg [type this line with no spaces]

**groupBox2:**
- Name: grpImage
- BackColor: Blue
- Text: [Blank]

**pictureBox1:**
- Name: picImage
- BackColor: White
- BorderStyle: FixedSingle

**radioButton1:**
- Name: rdoNormal
- ForeColor: Yellow
- Text: Normal

**radioButton2:**
- Name: rdoCenter
- ForeColor: Yellow
- Text: Center

**radioButton3:**
- Name: rdoStretch
- ForeColor: Yellow
- Text: Stretch

**radioButton4:**
- Name: rdoZoom
- ForeColor: Yellow
- Text: Zoom

My finished form is this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_499_0.png)

- 4. Use this code in the frmImage Load method (initializes Stretch size mode): private void frmImage_Load(object sender, EventArgs e) {

```
// initialize stretch mode
rdoStretch.PerformClick();
}
```

- 5. Use this code in the drvImage SelectedValueChanged method.

```
private void drvImage_SelectedValueChanged(object sender, EventArgs e) {
// If drive changes, update directory
dirImage.Path = drvImage.Drive;
}
```

When a new drive is selected, this code forces the directory list box to display directories on that drive.

- 6. Use this code in the dirImage Change method.

```
private void dirImage_Change(object sender, EventArgs e) {
 // If directory changes, update file path filImage.Path = dirImage.Path;
}
```

Likewise, when a new directory is chosen, we want to see the files on that directory.

- 7. Use this code for the filImage SelectedIndexChanged event.

```
private void filImage_SelectedIndexChanged(object sender, EventArgs e) {
 // Get complete path to file name and open graphics string imageName;
 string imagePath = filImage.Path;
 if (imagePath[imagePath.Length - 1] == '\\') {
 imageName = imagePath + filImage.FileName; }
 else {
 imageName = imagePath + "\\" + filImage.FileName; }
 txtImage.Text = imageName;
 picImage.Image = Image.FromFile(imageName); }
```

This code forms the file name (ImageName) by concatenating the directory path with the file name. It then displays the complete name and loads the image into the picture box.

- 8. Lastly, code the four radio button CheckedChanged events to change the display size mode: private void rdoNormal_CheckedChanged(object sender, EventArgs e) {

```
picImage.SizeMode = PictureBoxSizeMode.Normal; }
private void rdoCenter_CheckedChanged(object sender, EventArgs e) {
 picImage.SizeMode = PictureBoxSizeMode.CenterImage; }
private void rdoStretch_CheckedChanged(object sender, EventArgs e) {
 picImage.SizeMode = PictureBoxSizeMode.StretchImage; }
private void rdoZoom_CheckedChanged(object sender, EventArgs e) {
 picImage.SizeMode = PictureBoxSizeMode.Zoom; }
```

- 9. Save your project (saved in Example 5-4 folder in LearnVCS\VCS Code\Class 5 folder). Run and try the application. Find bitmaps, icons, metafiles, gif files, and JPEGs (an example of each is included in the project folder). Here’s how the form should look when displaying the example JPEG file (a photo
