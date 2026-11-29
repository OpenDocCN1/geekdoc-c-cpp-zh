
plication under test, and hence a more efficient test suite, a test suite which is less affected by the changes in the application, automatic test generation, and coverage analysis.

## Step 5: Creating Script Drivers

Write higher level scripts for all the top level windows or any other complex objects, each of the testing levels and for the entire test suite. These scripts will replay all the scripts related to the object and its descendents. A highest-level script driver should replay each and every script in the suite. These scripts can also be created automatically.

## Step 6: Coverage Analysis

Once a test suite has been created, it should be replayed in its entirety to determine the coverage provided by the test suite. This coverage should be performed at each level, that is, the coverage criteria for level-1 should be the verification of all the objects in the application that have been created, mapped, unmapped and destroyed, at least once and every event expected by an object, has been exercised on it at least once. The criteria for higher levels is to make sure that all the interactions and side effects among objects which make a composite object at the corresponding level, has been verified.

## AN INTRODUCTION TO XMAN

In this section, we introduce the application Xman, which is used to demonstrate the effectiveness of the methodology, discussed in the previous section. Xman is a small application which is distributed with the standard X release. It provides a graphical user interface to the UNIX man utility. It has been developed using the Athena widget set and some of its windows are shown in Figure 1. The following paragraphs briefly describe the functionality of Xman.

When Xman is started, it displays its main window, called Xman, by default. This main window contains three buttons: Help, Manual Page and Quit. Clicking on the manual page button, it displays a window, called manual page. A Help window is displayed when the help button is clicked. The quit button is used to exit from Xman.

The manual page window is organized into various sections. A bar at the top of the window contains two menu buttons, options and sections, in the left half and a message area in the right. The rest of the area below the bar, called text area, is used to display the names of the available manual pages in the currently selected section, and the contents of the currently selected manual page. Both the names and contents portions of the text area are resizable and have vertical scrollbars on the left.

The Options menu contains the following entries:

- **Display Directory:** It displays names of manual pages in the entire text area.
- **Display Manual Page:** It displays contents of the currently selected manual page in the entire text area.
- **Help:** It displays a help window.
- **Search:** It displays a dialog box to enter the name of a manual page to search for.
- To show both screens, the area is vertically divided into two halves, with the upper half showing the directory contents of currently selected man page section and the lower half showing the contents of the currently selected manual page. This option toggles to Show One Screen and also disables menu entries Display Directory and Display Manual Page.
- **Remove This Manpage:** It removes the Manual Page window from the screen.
- Open New Manpage: It creates another Manual Page window.
- Show Version: It displays the current version of Xman in the Message area
- Quit: exits from the Xman application.

testing activity is organized in three (3) levels. The first level tests the individual objects in Xman. The second and third levels verify the interactions and side effects of the objects which belong to the same top level window and different top level windows, respectively.

The Sections menu contains one option for each manual page section available on the system. The standard options are User Commands, System Calls, Subroutines, Devices, File Format, Games, Miscellaneous, and System Administration.

- Location of the test suite: Suppose that the root directory for the test suite being captured, is Xman Test. This directory contains resource file(s) used during testing, and the result files are created in the directory, by default. It also has three subdirectories, that is, Level-1, Level-2 and Level-3, one for each testing level.
- Object list: A list of objects, called Obj List, is initialized. This list contains information about the objects and is initialized to be empty.
- Application resources: ~/XmanTest/Xman. Defaults is the file which contains the default application resources of Xman for this testing activity and these resources always remains the same.

The Help window displays a limited version of the Manual Page window. The window has exactly the same structure as the Manual Page window but the Sections menu button and the first five options in the Options menu are disabled. It displays man page for Xman itself. No more than one Help window can exist at a time while an arbitrary number of Manual Page windows can be created.

The testing of Xman has been organized in three layers. The first layer verifies the behavior of individual GUI objects. The second layer verifies the inter-object effects among objects belonging to the same top level window. The third layer verifies the inter-object effects among objects belonging to different top level windows. The following sections provide details of this testing activity.

## Building the Initial Object List

## TESTING WITHOUT FORMAL SPECIFICATIONS

By default, Xman starts with a top box, called Main Window in Figure 2. However, a command line option, -notopbox, is available which can be used to bypass the Main Window and display the Manual Page window directly. As Main Window and Manual Page window are the only windows, which can appear when Xman is started, so the initial object list contains only these two objects.

This section provides a demonstration for the testing of Xman, when no formal model is available for it. The following subsections demonstrate each step of the methodology, described in Section 2.

## Building the Test Suite

This section provides the details on building all the three testing levels for Xman. To make things simple, we only discuss the creation of test suites related to the Main Window of Xman. We ignore any keyboard accelerators to which Xman responds. The test suites for other windows can be created in a similar way. Figure 3 provides the hierarchy of scripts related to the Main Window for all the three testing levels.

### Figure 3. Test Suite Hierarchy of Xman

![](img/cb34da926220bc9a2225f5ac7bf373c8_204_0.png)

src and ManPageButton.scr scripts verify the same thing for Quit and Manual Page buttons in Xman Main Window.

### First Level

### Second Level

Suppose that the initial object list is built in such a way so that Xman Main Window is on the top of the list. We select it as the object under test and create a new directory, called ~/Xman Test/Level1-1/Xman to build test scripts related to the first level testing. The scripts related to Xman Main window object display itself the window on the screen, exercise all the window manager operations on it, and then finally pop-down the window. DspXmanWin.scr script pop-up the Xman window and verifies that looks right. RemoveXmanWin.scr pops down the Xman window. The script XmanMain.scr uses DspXmanWin.scr in its entering section to display the Xman window. It verifies the window manager operations in its core section and then uses RemoveHelpWin.scr script in its leaving section to pop-down the Xman Window. As soon as the Xman window pops up on the screen, we see that it contains four objects, i.e., Manual

### Browser Label, Help

There are buttons which are Quit and Manual Page. Manual Browser label is a static piece of text and does not respond to any user actions, so we do not need a script for it. The other three (3) objects are active objects and respond to user events so we create one script for each of them. The entering section of each one of these scripts calls DspXmanWin.scr to display the Xman Main Window on the screen. The ending section of each of these scripts call RemoveXmanwin.scr to remove the Xman Main Window from the screen. The core section of Help Button.scr script verifies the behavior of Help button in Xman Main Window when it is clicked on by a mouse button. The core sections of QuitButton.scr.

### Third Level

The object list of the third level includes the root object only, and tests any interactions among the top level windows of Xman can be done. Such interactions which involve the Main Window of Xman include display of the Help window and the Manual Page window in response to mouse clicks on the Help and the Manual page buttons, respectively. Similarly, it also includes disappearance of all the windows related to Xman in response to a click on the Quit button. The three scripts provided at this level, that is, Help.scr, ManualPage.scr and Quit.scr, verify the behavior,
