The architects of Visual Studio implemented the *package load* mechanism so that packages are loaded into memory the first time an event requiring the presence of the package is raised. These events can be one of the following:

+   Command activation — The user (or some running code) activates a menu or toolbar command served by a package that has not yet been loaded. It doesn’t matter if the user has clicked on a menu item or the running code has activated it with a “virtual click”; the result is the same.

+   Object or service request — The Shell is about to use an object or a service in a package not yet loaded—for example, a tool window that should be displayed, or a service function that should be executed.

+   Context change — The Shell can enter certain UI contexts. For example, when you start debugging a project, the Shell enters into the *Debugging* context. When a solution with a single project is loaded, the Shell enters into the *SolutionHasSingleProject* context. You can declare that a package should be loaded as the Shell enters a certain context. Visual Studio has a few predefined contexts, but you can also define your own.

So, if you do not need a package during the entire IDE session, it does not consume any memory. Should you click on a menu item activating a command sitting in a package that has not yet been loaded, the IDE will immediately load and initialize it. Should you ask for a tool window in a package not yet in memory, the IDE will start loading it.

This architecture is powerful. With packages, you can write new functionality for Visual Studio with almost the entire set of APIs and components used by the development team at Microsoft. The resulting binary is integrated into the Shell in the same way as any other packages created by Microsoft or other third parties.

> To create packages, install the Visual Studio Software Development Kit (VS SDK) available for free at the Microsoft Visual Studio Extensibility Development Center (http://msdn.com/vss).

# EXTENSIBILITY OUT OF THE BOX

While the Visual Studio architecture is powerful (because it is designed with extensibility in mind), it would be complicated to extend Visual Studio if your only choice for creating extensions were developing packages. Of course, Visual Studio provides other mechanisms that support extension in much easier ways, enabling you to save time and the amount of work invested.

# Extending Visual Studio by Customization

Developers generally do not take into account customization and configuration as methods of extending applications — probably because none of them requires coding and building an artifact