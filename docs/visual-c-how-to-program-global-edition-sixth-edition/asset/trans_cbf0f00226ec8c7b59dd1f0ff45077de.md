

## 术语

- active tab
- Alphabetical icon
- auto-hide
- AutoSize property of Label1
- BackColor property of Form
- Categorized icon
- component selection drop-down list
- context-sensitive help
- control
- Custom tab
- Design view
- dialog
- dragging
- ellipsis button
- Font dialog
- Font property of Label1
- Form
- graphical user interface (GUI)
- Help menu
- icon
- Image property of PictureBox
- Label1
- New Project dialog
- palette
- PictureBox project
- Properties window
- property of a Form or control
- run mode
- scrollbar
- scrollbox
- Select Resource dialog
- Show All Files icon
- SizeMode property of PictureBox
- sizing handle
- solution
- Solution Explorer in Visual Studio
- Start Page
- startup project
- StretchImage value
- templates for projects
- Text property
- TextAlign property of Label1
- ToolStrip
- tool tip
- visual app development
- Visual Studio
- Windows Forms app

## 自我复习练习

### 2.1
在下列每个语句中填空：

- a) The technique of ______ allows you to create GUIs without writing any code.
- b) A(n) ______ is a group of one or more projects that collectively form a Visual C# app.
- c) The ______ feature hides a window in the IDE.
- d) A(n) ______ appears when the mouse pointer hovers over an icon.
- e) The ______ window allows you to browse solution files.
- f) The properties in the Properties window can be sorted ______ or ______.
- g) A Form’s ______ property specifies the text displayed in the Form’s title bar.
- h) The ______ contains the controls that you can add to a Form.
- i) ______ displays relevant help articles, based on the current context.
- j) The ______ property specifies how text is aligned within a Label’s boundaries.

### 2.2
判断下列每项是否正确。如果错误，请说明原因。

- a) X toggles auto-hide for a window.
- b) The toolbar icons represent various menu commands.
- c) The toolbar contains icons that represent controls you can drag onto a Form.
- d) Both Forms and Label’s have a title bar.
- e) Control properties can be modified only by writing code.
- f) PictureBoxes typically display images.
- g) Visual C# files use the file extension .csharp.
- h) A Form’s background color is set using the BackColor property.

## 自我复习练习答案

2.1 a) visual app development; b) solution; c) auto-hide. d) tool tip. e) Solution Explorer. f) alphabetically, categorically; g) Text; h) Toolbox. i) context-sensitive help. j) TextAlign.

2.2 a) False. The pin icon (📌) toggles auto-hide. ✗ closes a window. b) True. c) False. The Toolbox contains icons that represent such controls. d) False. Forms have a title bar but Label's do not (although they do have Label text). e) False. Control properties can be modified using the Properties window. f) True. g) False. Visual C# files use the file extension .cs. h) True.

## 练习

### 2.3
在下列每个语句中填空：

- a) When an ellipsis button is clicked, a(n) ______ is displayed.
- b) Using the ______ help displays a relevant help article.
- c) When you select a property, its description is displayed at the bottom of the ______ window.
- d) The ______ property specifies which image a PictureBox displays.
- e) The ______ menu contains commands for arranging and displaying windows.

### 2.4
判断下列每项是否正确。如果错误，请说明原因。

- a) You can add a control to a Form by double clicking its control icon in the Toolbox.
- b) The Form, Label and PictureBox have identical properties.
- c) If your machine is connected to the Internet, you can browse websites from the Visual Studio IDE.
- d) Visual C# app developers usually create complex apps without writing any code.
- e) Clicking the arrow to the left of a node expands or collapses that node.

### 2.5
Visual Studio 中出现的某些功能在不同上下文中执行类似操作。请解释并举例说明省略号按钮、下拉箭头按钮和工具提示是如何以这种方式工作的。你认为 Visual Studio IDE 为什么要这样设计？

### 2.6
简要描述下列每个术语：

- a) Project
- b) IDE
- c) Debug
- d) Properties window
- e) Dialogs
- f) Visual Studio

## 关于练习 2.7–2.11 的说明

在以下练习中，你将使用本书尚未讨论过的控件来创建 GUI。这些练习仅让你练习可视化应用开发——这些应用不会执行任何操作。你将工具箱中的控件放置到窗体上，以熟悉每个控件的外观。如果你按照逐步说明操作，应该能够重新创建我们展示的示例 GUI。

### 2.7 (Stop Watch GUI) 创建图 2.36 所示的秒表 GUI。

- a) Manipulating the Form’s properties. Change the Text property of the Form to Stop_Watch_Form.
- b) Adding a MenuStrip control to the Form. Add a MenuStrip to the Form. After inserting the MenuStrip, add items by clicking the Type Here section, typing a menu name (for example, Start, Stop, Lap, Reset and Exit) and then pressing Enter.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_101_0.png)

### Fig. 2.36 | Notepad GUI.

- c) **Adding Labels to the Form.** Add 7 Labels each for the display of main stop watch timer and for the Lap timer. Set the Font property as **Segoe UI, 18pt, style=Regular** for main timer and **Segoe UI, 11pt, style=Regular** for lap timer. Set the Text properties accordingly.
- d) **Adding Buttons to the Form.** Add Three Buttons with Text property **Start**, **Stop** and **Lap**. Change their BackColor and ForeColor properties as shown.
- e) **Adding a RichTextBox to the Form.** Drag this control onto the Form. Use the sizing handles to resize and position the RichTextBox as shown in Fig. 2.36. Change the Text property to Lap Details.

### 2.8 (Login Form GUI) 创建图 2.37 所示的登录屏幕 GUI。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_101_1.png)

### Fig. 2.37 | Calendar and appointments GUI.

- a) **Manipulating the Form's properties.** Change the Text property of the Form to **User Login Form**. Set the BackColor property as shown in figure 2.37.
- b) **Adding Labels to the Form.** Add three Labels to the Form. Set the Label's Text, Font and BackColor properties to match Fig. 2.37. Use Bookman Old Style, 14.25pt font size for User ID and Password.
- c) **Adding TextBoxes to the Form.** Add two TextBox controls to the Form, for entering userID and password. Set the suitable BackColor and "***" as the PasswordChar property.
- d) Adding Buttons to the Form. Add Three Buttons with Text property New User, Login and Forgot password. Change their BackColor and ForeColor properties as shown.

### 2.9 (Calculator GUI) 创建图 2.38 所示的计算器 GUI。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_102_0.png)

Fig. 2.38 | Calculator GUI.

- a) Manipulating the Form's properties. Change the Text property of the Form to Calculator. Change the Font property to 9pt Segoe UI. Change the Size property of the Form to 258, 210.
- b) Adding a TextBox to the Form. Set the TextBox's Text property in the Properties window to 0. Stretch the TextBox and position it as shown in Fig. 2.38. Set the TextAlign property to Right—this right aligns text displayed in the TextBox.
- c) Adding the first Panel to the Form. Panel controls are used to group other controls. Add a Panel to the Form. Change the Panel's BorderStyle property to Fixed3D to make the inside of the Panel appear recessed. Change the Size property to 90, 120. This Panel will contain the calculator's numeric keys.
- d) Adding the second Panel to the Form. Change the Panel's BorderStyle property to Fixed3D. Change the Size property to 62, 120. This Panel will contain the calculator's operator keys.
- e) Adding the third (and last) Panel to the Form. Change the Panel's BorderStyle property to Fixed3D. Change the Size property to 54, 62. This Panel contains the calculator's C (clear) and CA (clear all) keys.
- f) Adding Buttons to the Form. There are 20 Buttons on the calculator. Add a Button to the Panel by dragging and dropping it on the Panel. Change the Text property of each Button to the face of the calculator key it represents. Finally, resize the Buttons, using their Size properties. Each Button labeled 0–9, *, /, +, –, and = should have a size of 23, 23. The 00 Button has size 52, 23. The OFF Button has size 54, 23. The + Button is sized 23, 81. The C (clear) and CA (clear all) buttons are sized 44, 23.

### 2.10 (Alarm Clock GUI) 创建图 2.39 所示的闹钟 GUI。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_102_1.png)

Fig. 2.39 | Alarm clock GUI.

