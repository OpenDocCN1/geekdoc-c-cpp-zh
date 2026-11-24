topic, a character string of the form package:::topic to specify the package, or a list with named components package and topic. The dispose method of notebooks can be used to remove the current tab.

The ghelpbrowser constructor produces a stand-alone GUI for displaying help pages, running examples from the help pages or opening vignettes provided by the package. This GUI provides its own top-level window and does not return a value for which methods are defined.

# 5.5 Command line widget

A simple command line widget is created by the gcommandline constructor. This is not meant as a replacement for any of R's command lines, but is provided for light-weight usage. A text box allows users to enter R commands. The programmer may issue commands to be evaluated and displayed through the svalue<- method. The value assigned is a character string holding the commands. If there is a names attribute, the results will be assigned to a variable in the global workspace with that name. The svalue and [ methods return the command history.

# 5.6 Simplifying creation of dialogs

The gWidgets package has two means to simplify the creation of GUIs.2 The gformlayout constructor takes a list defining a layout and produces a GUI, the ggenericwidget constructor can take a function name and produce a GUI based on the formal arguments of the function. This too uses a list, which can be modified by the user before the GUI is constructed. We leave the details to their manual pages.

2The tcltk package provides another, but is not discussed here. There are similar facilities in Rgtk2Extras for Rgtk2 and the fgui package can do such a thing for tcltk.