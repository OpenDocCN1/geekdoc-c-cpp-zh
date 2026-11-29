
Alternatively, you can first create an identifier in the String Table. We saw how to do this in Lesson 3. You can also create an identifier using the Resource Symbols dialog box. Then use that identifier for your control. Here is an example:

![](img/8d750926e7c1e0d6ded8725292a4384d_341_0.png)

```
BOOL CBordersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CWnd *pBtnDismiss = new CWnd;
    pBtnDismiss->Create("BUTTON", "&Dismiss", WS_CHILD | WS_VISIBLE,
        CRect(12, 68, 128, 120), this, IDC_DISMISS);

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

## Practical Learning: Completing the Control

- 1. To create an identifier, in the Resource View, right-click the name of the application, (MSVC 6) Controls resources or (MSVC 7) Controls, and click Resource Symbols...
- 2. In the Resource Symbols dialog box, click the New... button
- 3. Set the Name to IDC_PANEL.

![](img/8d750926e7c1e0d6ded8725292a4384d_341_1.png)

- 4. Click OK and click Close
- 5. On the dialog box, click the Custom control to select it. On the Properties window, click the arrow of the ID combo box and select IDC_PANEL
- 6. Test the application and return to MSVC

## Chapter 12: Dialog-Based Windows

- Introduction to Dialog Boxes
- Modal Dialog Boxes
- Property Sheets and Wizards

### 12.1 Dialog Boxes

### 12.1.1 Overview

A dialog box is a rectangular window whose main role is to host or hold other Windows controls. For this reason, a dialog box is referred to as a container. It is the primary interface of user interaction with the computer. By itself, a dialog box means nothing. The controls it hosts accomplish the role of dialog between the user and the machine. Here is an example of a dialog box:

![](img/8d750926e7c1e0d6ded8725292a4384d_343_0.png)

A dialog box has the following characteristics:

- It is equipped with the system Close button [X]. As the only system button, this button allows the user to dismiss the dialog and ignore whatever the user would have done on the dialog box.
- It cannot be minimized, maximized, or restored. A dialog box does not have any other system button but Close.
- It is usually modal, in which case the user is not allowed to continue any other operation until the dialog box is dismissed.
- It provides a way for the user to close or dismiss the dialog. Most dialog boxes have the OK and the Cancel buttons, although this depends on the application developer. When the dialog has the OK and the Cancel buttons, the OK button is configured to behave as if the user had pressed Enter. In that case, whatever the user had done would be acknowledged and transferred to the hosting dialog box, window, or application. Pressing Esc applies the same behavior as if the user had clicked Cancel.

## Practical Learning: Creating an Application

- 1. Start Microsoft Visual C++ or Microsoft Visual Studio
- 2. Create a new Win32 Application or Win32 Project named ExoDialog1

![](img/8d750926e7c1e0d6ded8725292a4384d_344_0.png)

- 3. Make sure you create the Windows Application in An Empty Project and click OK or Finish.
- 4. If you are using MSVC 6, on the main menu, click Project -> Settings... If you are using MSVC 7, in the Solution Explorer, right-click ExoDialog1 and click Properties...
- 5. In the Property Pages, specify that you want to Use MFC in a Shared DLL

![](img/8d750926e7c1e0d6ded8725292a4384d_344_1.png)

- 6. Click OK
- 7. To create the application class of the project, on the main menu, click File -> New or Project -> Add New Item...
- 8. In the Files property page or in the Templates section, click C++ (Source) File. Set the File Name to Exercise and click OK or Open.
- 9. To create the application, change the file as follows:

```
#include <afxwin.h>
class CExerciseApp : public CWinApp
{
public:
    BOOL InitInstance();
};
BOOL CExerciseApp::InitInstance()
{
 return TRUE;
}
CExerciseApp theApp;
```

- 10. Save All

### 12.1.2 Dialog Box Creation

To create a dialog box in MSVC, from the Add Resources dialog box, simply select the Dialog node and click New. Then you can manipulate its characteristics using the Properties window.

In reality, unlike most or all other controls, a dialog box requires some preparation before actually programmatically creating it. While most other controls can be easily added to a host, a dialog box must already “exist” before it is asked to display. Based on this, a dialog box can first be manually created as a text file. This is called a resource file. In this file, you create a section for the dialog box. This section itself is divided in lines each serving a specific purpose.

Like most other controls, a dialog box must be identified. The identifier of a dialog box usually starts with IDD_ where the second D stands for dialog. An example of a dialog identifier would be IDD_SCHOOL_SURVEY. Therefore, the section of the dialog box in the file can start with:

```
IDD_SCHOOL_SURVEY
```

At design time, the identifier of the dialog box is specified using the ID combo box.

When having our introduction to controls, we saw that the Win32 library provides a series of ready-made names of classes to create controls. In the same way, a dialog box has two types of classes used to create a dialog box. The DIALOG statement was primarily used to create a dialog box. It has been updated and replaced by the DIALOGEX name. Therefore, to indicate in the file that the section you are creating is for a dialog box, type DIALOGEX. Here is an example:

```
IDD_SCHOOL_SURVEY DIALOGEX
```

## Practical Learning: Creating a Dialog Box

- 1. To create a dialog box, on the main menu, click Insert -> Resource... or Project -> Add Resource...

![](img/8d750926e7c1e0d6ded8725292a4384d_346_0.png)

- 2. In the Add Resource dialog box, click Dialog and click New
- 3. Click OK on the dialog box and press Delete twice to dismiss the OK and the Cancel buttons
- If you are using MSVC 6 and the Properties window is not displaying, right-click the dialog box and click Properties
- 4. In the Properties window, select IDD_DIALOG1. Type IDD_EXERCISE_DLG and press Enter

### 12.1.3 Dialog Box Location

Like the other controls and as we have reviewed their primary characteristics so far, a dialog box must be “physically” located on an application. Because a dialog box is usually created as a parent to other controls, its location depends on its relationship to its parent window or to the desktop. The location of a dialog box is defined by x for the distance from the left border of the monitor to the left border of the dialog box and by y for the distance from the top border of the monitor to the top border of the dialog box:

```
IDD_SCHOOL_SURVEY DIALOGEX x, y,
```

At design time, the x value is set using the X Pos field of the Properties window. The y value is set using the Y Pos value in the Properties window.

If you specify these two dimensions as 0, the left and top borders of the dialog box would be set so the object appears in the center-middle of the screen:

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0,
```

If you set the value of x or X Pos property to a number less than or equal to 0, the left border of the dialog box would be aligned with the left border of the monitor. If you set the value of x or of the X Pos property higher than 0, the value would be used as the distance, in Dialog Box Unit (DLU), from the left border of the screen to the left border of the dialog box. This scenario also applies for the y value or the Y Pos property.

### 12.1.4 Dialog Box Dimensions

The dimensions of a dialog box are its width and its height. At design time, to set the desired width, position the mouse to its right border until the mouse pointer appears as a horizontal double arrow ![](img/8d750926e7c1e0d6ded8725292a4384d_347_0.png) Then click and drag left or right.

To set the desired height, position the mouse to the bottom border until the mouse cursor appears as a vertical double arrow ![](img/8d750926e7c1e0d6ded8725292a4384d_347_0.png) Then click and drag up or down.

To set both the width and the height in one operation, position the mouse in the bottom-right corner until the mouse pointer becomes a North-West – South-East diagonal double arrow ![](img/8d750926e7c1e0d6ded8725292a4384d_347_0.png) Then click and drag up, down, left, or right as necessary.

While dragging in any of these operations, you can refer to the right section of the status bar to get the current width and height. In the resource file, the width and the height of the dialog box follow the location values. Here is an example:

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
```

There are other items that can be entered on this first line but the identifier, the DIALOGEX statement, the location, and the dimensions are required.

![](img/8d750926e7c1e0d6ded8725292a4384d_347_0.png)
## Practical Learning: Setting Dialog Box Dimensions

- 1. If you are using MSVC 6, close the Properties window
- Position the mouse to the right border of the dialog box with a horizontal mouse cursor ![](img/8d750926e7c1e0d6ded8725292a4384d_347_0.png)
- 2. Click and hold the mouse. Then drag in the right direction. Meanwhile, observe the change of the width on the Status Bar
