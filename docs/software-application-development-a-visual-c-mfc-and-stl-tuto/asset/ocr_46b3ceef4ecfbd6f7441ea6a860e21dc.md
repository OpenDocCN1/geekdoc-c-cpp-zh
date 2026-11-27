# # 2 Initial Graphical User Interface

# ## 2.1 INTRODUCTION

The previous chapter discussed the design of the software application and presented typical use case scenarios detailing user interaction and system responsibilities. The next step involves the implementation of an initial graphical user interface to display typical Window-based application features, such as child windows, menus with entries, and toolbars with buttons. The Microsoft Visual C++ 6.0, Microsoft® Visual Studio™ 6.0 Development System [1] (integrated development environment [IDE]), allows the developer to easily set up the interactive features of the application and the key topics covered here are the Application Wizard, menus, icons, toolbars, dialog windows, and attaching functionality to the menu entries and toolbar buttons.

# ## 2.2 APPLICATION WIZARD

The Application Wizard (AppWizard) of the IDE [1] allows the developer to easily set up a new Microsoft Visual C++ 6.0 [1] application depending on the type of functional support that is required. The following steps indicate how the current multiple document interface (MDI), Microsoft Foundation Class (MFC)-based application, titled, DiagramEng, is set up:

+   1. Create a new "MFC AppWizard (exe)" project with the name, DiagramEng.
+   2. On step 1 of the AppWizard select "Multiple documents".
+   3. Use the default settings for steps 2 and 3, retaining support for ActiveX Controls.
+   4. On step 4 of the AppWizard, click the Advanced button: use ".txt" as the three-letter file extension to denote a project text file, named, e.g., "project.txt".
+   5. Choose the default settings on step 5.
+   6. Finally, on step 6 of the AppWizard, leave the base class as CView* and select Finish.

The AppWizard will then present a summary of the setup steps in a dialog window titled, "New Project Information" including a summary of the classes to be created: upon clicking OK, the developer is then taken to the newly constructed project ready to start adding features to the application.

# ## 2.3 MENUS

The application, once set up, has two key menus: (1) the Main frame-based menu, with ID, IDR_MAINFRAME, available when no child window is open and (2) the Child frame-based menu, with sample ID, IDR_CHILDMENU, intended for the child window and only relates to documents that the user works on. Tables 2.1 and 2.2 show the Main frame and Child frame menus and their menu entries. Table 2.3 shows the Child frame-based menu augmented with the intended entries to be added shown in italics, for the DiagramEng application being built. The new menus for the Child window frame to be inserted to the right of the View menu are as follows: Model, Simulation, Format, and Tools. Table 2.4 shows the specific menu entry objects, properties, and settings. The developer will notice that the ID, ID_EDIT_SELECTALL, is used, rather than, e.g. ID_EDIT_SELECT_ALL: this is the case since the latter is a system default ID, and using it in conjunction

* Later in the project a Scrolling View will be implemented using the CScrollView base class: but leave CView as the base class for now, as specific conversion instructions will be provided later.