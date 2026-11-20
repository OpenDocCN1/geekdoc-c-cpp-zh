
rtbExample.LoadFile(FileName);

## Typical use of RichTextBox control as display control:

- Set the **Name** property. Initialize **Text** property to desired string.
- If displaying more than one line, set **MultiLine** property to **True**.
- Assign **Text** property in code where needed.
- If desired, write code to selectively format displayed text.

## Typical use of RichTextBox control as input device:

- Set the **Name** property. Initialize **Text** property to desired string.
- If it is possible to input multiple lines, set **MultiLine** property to **True**.
- In code, give **Focus** to control when needed. Provide key trapping code in **KeyPress** event. Read **Text** property when **LostFocus** event occurs.
- If desired, write code to selectively format displayed text.

## Example 10-3

### Rich Text Box Example

- 1. Start a new project. In this project, we'll change the font of selected text using the rich text box control. Add a rich text box control, a button control and a font dialog control to the project.

- 2. Set the properties of the form and each object.

### Form1:

- Name frmRichTextBox
- FormBorderStyle FixedSingle
- StartPosition CenterScreen
- Text Rich Text Box Example

### richTextBox1:

- Name rtbExample
- MultiLine True
- ScrollBars Vertical
- Text [Blank]

### button1:

- Name btnFont
- Text &Change Font

### fontDialog1:

- Name dlgFont

Your form should look like this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1081_0.png)

Other controls in tray:

- 3. Use this code in the btnFont Click event: private void btnFont_Click(object sender, EventArgs e) {

if (dlgFont.ShowDialog() == DialogResult.OK)
{
    rtbExample.SelectionFont = dlgFont.Font;
}
}

- 4. Save your project (saved in Example 10-3 folder in the LearnVCS\VCS Code\Class 10 folder). Run the application. Type some text in the text box. Select a section of text and click Change Font to change the font. Notice you can format as many text selections as your desire. Here's some text with

![](img/da3db8c23c9184c7b36b2733f0aad18a_1082_0.png)

various formats:

## ToolStrip (Toolbar) Control

### In Toolbox:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1085_0.png)

### On Form (Default Properties):

![](img/da3db8c23c9184c7b36b2733f0aad18a_1085_1.png)

### Below Form (Default Properties):

![](img/da3db8c23c9184c7b36b2733f0aad18a_1085_2.png)

Almost all Windows applications these days use toolbars. A toolbar provides quick access to the most frequently used menu commands in an application. The **ToolStrip** control (also referred to as the **Toolbar** control) is a mini-application in itself. It provides everything you need to design and implement a toolbar into your application. Possible uses for this control include: provide a consistent interface between applications with matching toolbars, place commonly used functions in an easily-accessed space and provide an intuitive, graphical interface for your application.

### ToolStrip Properties:

- **Name**: Gets or sets the name of the toolstrip (toolbar) control (three letter prefix for label name is tlb).
- **BackColor**: Background color of toolstrip.
- **Items**: Gets the collection of controls assigned to the toolstrip control.
- **LayoutStyle**: Establishes whether toolbar is vertical or horizontal.
- **Dock**: Establishes location of toolbar on form.

The primary property of concern is the **Items** collection. This establishes each item in the toolbar. Choosing the **Items** property in the Properties window and clicking the ellipsis that appears will display the **Items Collection Editor**. With this editor, you can add, delete, insert and move items. We will look at adding just two types of items: **ToolStripButton** and **ToolStripSeparator** (used to separate tool bar buttons). To add a button, make sure **ToolStripButton** appears in the drop-down box and click the **Add** button. A name will be assigned to a button. After adding one button, the editor will look like this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1086_0.png)

Add as many buttons as you like. You can change any property you desire in the **Properties** area.

### ToolStripButton Properties:

- **Name**
  Gets or sets the name of the button (three letter prefix for control name is tlb).

- **DisplayStyle**
  Sets whether image, text or both are displayed on button.

- **Image**
  Image to display on button.

- **Text**
  Caption information on the button, often blank.

- **TextImageRelation**
  Where text appears relative to image.

- **ToolTipText**
  Text to display in button tool tip.

To add a separator, make sure **ToolStripSeparator** appears in drop-down box and click **Add**. When done editing buttons, click **OK** to leave the Items Collection Editor.

Setting the **Image** property requires a few steps (a process similar to that used for the picture box control). First, click the ellipsis next to the **Image** property in the property window. This **Select**

![](img/da3db8c23c9184c7b36b2733f0aad18a_1087_0.png)

Resource window will appear:

The images will be a local resource, so select the Local resource radio button and click the Import button.

An Open window will display graphics files (if you want to see an ico file, you must change Files of type to All Files). In the LearnVCS\VCS Code\Class 10 folder is a folder named Toolbar Graphics. In this folder, there are many bitmap files for toolbar use:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1087_1.png)

Select the desired file and click Open. Once an image is selected, click OK in the Select Resource window. It will be assigned to the Image property. After setting up the toolbar, you need to write code for the Click event for each toolbar button. This event is the same Click event we encounter for button controls.

### Typical use of ToolStrip control:

- Set the Name property and desired location.
- Decide on image, text, and tooltip text for each button.
- Establish each button/separator using the **Items Collection Editor**.
- Write code for the each toolbar button's **Click** event.

## Example 10-4

### Note Editor Toolbar

- 1. Back in Chapters 6 and 7, we built and modified a Note Editor application. In the application, we could type and format text in a text box control. In this example, we'll add a toolbar to that application. Load Example 7-8 (the last incarnation of the Note Editor). You will probably have to resize the form and move the text box to make room for the toolbar. Name the toolbar tlbNoteEditor. The form should

![](img/da3db8c23c9184c7b36b2733f0aad18a_1091_0.png)

look like this:

Added control in tray:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1091_1.png)

- 2. The toolbar will have six buttons: one to create a new file, one to open a file, one to save a file, one to bold text, one to italicize text and one to underline text. Click on the Items property of the toolbar control. The Items Collection Editor will appear. We use this editor to sequentially add seven buttons to the toolbar: the six mentioned above plus one button as a space holder between file functions (New, Open, Save) and edit functions (Bold, Italicize, Underline). So, Add seven buttons with these properties:

- toolBarButton1:
  - Name       tlbNew
  - Image      new.bmp
  - Text       [Blank]
  - ToolTipText New File

- toolBarButton2:
  - Name       tlbOpen
  - Image      open.bmp
  - Text       [Blank]
  - ToolTipText Open File

- toolBarButton3:
  - Name       tlbSave
  - Image      save.bmp
  - Text       [Blank]
  - ToolTipText Save File

- toolBarButton4:
  - Name       tlbSpace
  - Style      Separator

- toolBarButton5:
  - Name       tlbBold
  - Image      bld.bmp
  - Text       [Blank]
  - ToolTipText Bold Text

- toolBarButton6:
  - Name       tlbItalic
  - Image      itl.bmp
  - Text       [Blank]
  - ToolTipText Italicize Text

- toolBarButton7:
  - Name       tlbUnderline
  - Image      undrln.bmp
  - Text       [Blank]
  - ToolTipText Underline Text

Note six images are needed with the buttons. Recall these are added using the **Select Resource** window (click the **Image** property for one of the buttons). All the graphics files are included in the **LearnVCS\VCS Code\Class 10\Toolbar Graphics** folder.

Also, note (as desired) **tlbSpace** is a placeholder button (choose **Separator** as the type before adding) that puts some space between the file and formatting buttons.

The finished **Items Collection Editor** window appears as:
