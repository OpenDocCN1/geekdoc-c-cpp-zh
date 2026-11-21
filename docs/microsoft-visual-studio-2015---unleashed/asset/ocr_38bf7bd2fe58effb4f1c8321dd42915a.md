# Creating a Solution

To create a solution, you first create a project. Because projects can’t be loaded independently of a solution within Visual Studio, creating a project causes a solution to be created at the same time.

# Note

There actually is a way to create a blank, or empty, solution without also creating a project. While creating a new project, if you expand the Other Project Types node that appears in the Installed Templates list, you will see a category for Visual Studio Solutions. This contains a Blank Solution template. Blank solutions are useful when you need to create a new solution to house a series of already existing projects; the blank solution obviates the need to worry about an extra, unneeded project being created on disk.

Launch the New Project dialog box by using the File menu and selecting the New, Project option (shown in Figure 4.1).

![](bbox=[0.12, 0.4, 0.875, 0.745])

FIGURE 4.1 The File, New, Project menu.

The New Project dialog box is displayed with defaults for the project name, location, and solution name (see Figure 4.2). We take a detailed look at the various project types offered there when we discuss projects later in this chapter. Notice that a Solution Name field is displayed at the bottom of the dialog box. In this field, you can customize the name of your solution before you create it. Clicking OK at this point does two things: a project of the indicated type and name is created on disk (at the location specified), and a solution, with links to the project, is created on disk using the provided name.