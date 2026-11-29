![](bbox=[0.09, 0.1, 0.72, 0.41])

FIGURE 6-14: Debugging a macro

# Macro Deployment

Visual Studio provides a few templates for creating setup projects and installation kits for your applications. These kits can be used to copy the binaries and other content files, prepare shortcuts, register components, and so on. However, you cannot directly use them to create an install kit for a macro project.

Fortunately, macro projects are stored in binary .vsmacros files that represent the unit of deployment for macros. You can deploy a macro developed and tested on your machine by following these steps:

+   1. Discover where your macro project is stored on your source machine and copy it.
+   2. Check where Visual Studio stores macro projects on the destination machines, and paste them to the appropriate location.
+   3. Start Visual Studio 2010 and open the Macro Explorer.
+   4. Use the Load Macro Project function in the context menu of the Macros root node to add the freshly copied project file to the macro system.

After you follow these steps, the macros are ready to use on the destination machines. Generally, macros are stored in your user profile in the Documents\Visual Studio 2010\Projects folder, but this can be changed. To check where your macros are stored, open the Options dialog. Go to the Projects and Solutions category, and select the General tab. At the top of the dialog page, the “Visual Studio project location” contains the path you are looking for.

# Responding IDE Events

A great benefit of macro development is that macros can run to respond to Visual Studio IDE events. When you create a macro project, a module named EnvironmentEvents is also created that contains auto-generated code to access system events.