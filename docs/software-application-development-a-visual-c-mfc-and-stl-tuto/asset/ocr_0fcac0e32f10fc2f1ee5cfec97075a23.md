# # 26 Review of Menu and Toolbar-Based Functionality Part II

# ## 26.1 INTRODUCTION

The previous chapters provided instructions to add functionality to the DiagramEng project for the Main frame and Child frame window-based menu items, the Context menu, and the Main frame, Common Operations, and Common Blocks toolbars. A consolidation was made in Chapter 13 to assess the most important features to be developed at that stage. The current chapter reviews the remaining menu and toolbar-based functionality to be added, specifically for the Child frame-based menus, since the Main frame-based operations work as desired.

# ## 26.2 FUNCTIONALITY TO BE ADDED

Figure 26.1 shows an instance of the application with a diagram model on a child window and the Child frame menus: File, Edit, View, Model, Simulation, Format, Tools, Window, and Help. Table 26.1 shows each of the menus with their corresponding entries for which functionality is to be added: the Simulation and Window menus do not require any additional functionality and are left blank.

The File menu presents the Print and Print Preview entries that already have MFC-provided functional support in the form of the OnPreparePrinting(), OnBeginPrinting(), and OnEndPrinting() functions added to the CDiagramEngView class by the MFC AppWizard on the creation of the DiagramEng application. Extensions to these functions and additional overriding methods need to be added to complete the printing and print previewing processes.

The Edit menu has entries, Undo, Cut, Copy, Paste, and Select All: the first four of which are associated with the identifiers, ID_EDIT_UNDO, ID_EDIT_CUT, ID_EDIT_COPY, and ID_EDIT_PASTE, respectively. However, no event-handler functionality has been associated with these IDs. In addition, a Redo entry with ID, ID_EDIT_REDO, will also be added. The Select All entry has an event-handler function, OnEditSelectAll(), of the CDiagramEngDoc class, but currently takes no action.

The View menu currently has three items to be developed: Auto Fit Diagram, Zoom In, and Zoom Out, with event-handler functions, OnViewAutoFitDiagram(), OnViewZoomIn(), and OnViewZoomOut(), respectively, belonging to the CDiagramEngView class. However, no working functionality is currently present. In addition, a Reset Diagram entry will be added later to reset a model diagram to its original size and location.

The Model menu requires functionality to be added to the CDiagramEngDoc event-handler function, OnModelBuildSubsystem(), associated with the Build Subsystem entry. At present, the user cannot create a working subsystem in a model diagram and hence the addition of working details will be postponed till later.

The Format menu has a Show Annotations entry associated with its event-handler function, OnFormatShowAnnotations(), of the CDiagramEngDoc class. The intent is to provide a mechanism by which the software user can annotate a diagram with user-specified names to appear next to diagram entities and to toggle their display.