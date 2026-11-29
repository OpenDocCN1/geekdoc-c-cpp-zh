
## Terminology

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

## Self-Review Exercises

### 2.1
Fill in the blanks in each of the following statements:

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
State whether each of the following is true or false. If false, explain why.

- a) X toggles auto-hide for a window.
- b) The toolbar icons represent various menu commands.
- c) The toolbar contains icons that represent controls you can drag onto a Form.
- d) Both Forms and Label’s have a title bar.
- e) Control properties can be modified only by writing code.
- f) PictureBoxes typically display images.
- g) Visual C# files use the file extension .csharp.
- h) A Form’s background color is set using the BackColor property.

## Answers to Self-Review Exercises

2.1 a) visual app development; b) solution; c) auto-hide. d) tool tip. e) Solution Explorer. f) alphabetically, categorically; g) Text; h) Toolbox. i) context-sensitive help. j) TextAlign.

2.2 a) False. The pin icon (📌) toggles auto-hide. ✗ closes a window. b) True. c) False. The Toolbox contains icons that represent such controls. d) False. Forms have a title bar but Label's do not (although they do have Label text). e) False. Control properties can be modified using the Properties window. f) True. g) False. Visual C# files use the file extension .cs. h) True.

## Exercises

### 2.3
Fill in the blanks in each of the following statements:

- a) When an ellipsis button is clicked, a(n) ______ is displayed.
- b) Using the ______ help displays a relevant help article.
- c) When you select a property, its description is displayed at the bottom of the ______ window.
- d) The ______ property specifies which image a PictureBox displays.
- e) The ______ menu contains commands for arranging and displaying windows.

### 2.4
State whether each of the following is true or false. If false, explain why.

- a) You can add a control to a Form by double clicking its control icon in the Toolbox.
- b) The Form, Label and PictureBox have identical properties.
- c) If your machine is connected to the Internet, you can browse websites from the Visual Studio IDE.
- d) Visual C# app developers usually create complex apps without writing any code.
- e) Clicking the arrow to the left of a node expands or collapses that node.

### 2.5
Some features that appear throughout Visual Studio perform similar actions in different contexts. Explain and give examples of how the ellipsis buttons, down-arrow buttons and tool tips act in this manner. Why do you think the Visual Studio IDE was designed this way?

### 2.6
Briefly describe each of the following terms:

- a) Project
- b) IDE
- c) Debug
- d) Properties window
- e) Dialogs
- f) Visual Studio

## Note Regarding Exercises 2.7–2.11

In the following exercises, you’re asked to create GUIs using controls that we have not yet discussed in this book. These exercises give you practice with visual app development only—the apps do not perform any actions. You place controls from the Toolbox on a Form to familiarize yourself with what each control looks like. If you follow the step-by-step instructions, you should be able to re-create the sample GUIs we show.

### 2.7 (Stop Watch GUI) Create the GUI for the Stop Watch as shown in Fig. 2.36.

- a) Manipulating the Form’s properties. Change the Text property of the Form to Stop_Watch_Form.
- b) Adding a MenuStrip control to the Form. Add a MenuStrip to the Form. After inserting the MenuStrip, add items by clicking the Type Here section, typing a menu name (for example, Start, Stop, Lap, Reset and Exit) and then pressing Enter.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_101_0.png)

### Fig. 2.36 | Notepad GUI.

- c) **Adding Labels to the Form.** Add 7 Labels each for the display of main stop watch timer and for the Lap timer. Set the Font property as **Segoe UI, 18pt, style=Regular** for main timer and **Segoe UI, 11pt, style=Regular** for lap timer. Set the Text properties accordingly.
- d) **Adding Buttons to the Form.** Add Three Buttons with Text property **Start**, **Stop** and **Lap**. Change their BackColor and ForeColor properties as shown.
- e) **Adding a RichTextBox to the Form.** Drag this control onto the Form. Use the sizing handles to resize and position the RichTextBox as shown in Fig. 2.36. Change the Text property to Lap Details.

### 2.8 (Login Form GUI) Create the GUI for the login screen as shown in Fig. 2.37.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_101_1.png)

### Fig. 2.37 | Calendar and appointments GUI.

- a) **Manipulating the Form's properties.** Change the Text property of the Form to **User Login Form**. Set the BackColor property as shown in figure 2.37.
- b) **Adding Labels to the Form.** Add three Labels to the Form. Set the Label's Text, Font and BackColor properties to match Fig. 2.37. Use Bookman Old Style, 14.25pt font size for User ID and Password.
- c) **Adding TextBoxes to the Form.** Add two TextBox controls to the Form, for entering userID and password. Set the suitable BackColor and "***" as the PasswordChar property.
- d) Adding Buttons to the Form. Add Three Buttons with Text property New User, Login and Forgot password. Change their BackColor and ForeColor properties as shown.

### 2.9 (Calculator GUI) Create the GUI for the calculator as shown in Fig. 2.38.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_102_0.png)

Fig. 2.38 | Calculator GUI.

- a) Manipulating the Form's properties. Change the Text property of the Form to Calculator. Change the Font property to 9pt Segoe UI. Change the Size property of the Form to 258, 210.
- b) Adding a TextBox to the Form. Set the TextBox's Text property in the Properties window to 0. Stretch the TextBox and position it as shown in Fig. 2.38. Set the TextAlign property to Right—this right aligns text displayed in the TextBox.
- c) Adding the first Panel to the Form. Panel controls are used to group other controls. Add a Panel to the Form. Change the Panel's BorderStyle property to Fixed3D to make the inside of the Panel appear recessed. Change the Size property to 90, 120. This Panel will contain the calculator's numeric keys.
- d) Adding the second Panel to the Form. Change the Panel's BorderStyle property to Fixed3D. Change the Size property to 62, 120. This Panel will contain the calculator's operator keys.
- e) Adding the third (and last) Panel to the Form. Change the Panel's BorderStyle property to Fixed3D. Change the Size property to 54, 62. This Panel contains the calculator's C (clear) and CA (clear all) keys.
- f) Adding Buttons to the Form. There are 20 Buttons on the calculator. Add a Button to the Panel by dragging and dropping it on the Panel. Change the Text property of each Button to the face of the calculator key it represents. Finally, resize the Buttons, using their Size properties. Each Button labeled 0–9, *, /, +, –, and = should have a size of 23, 23. The 00 Button has size 52, 23. The OFF Button has size 54, 23. The + Button is sized 23, 81. The C (clear) and CA (clear all) buttons are sized 44, 23.

### 2.10 (Alarm Clock GUI) Create the GUI for the alarm clock as shown in Fig. 2.39.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_102_1.png)

Fig. 2.39 | Alarm clock GUI.
