Add-ins can be developed both in managed and unmanaged code. While macros are deployed with source code, add-ins are deployed in binaries. This book only addresses how to use managed code.

The essential architecture is the same for native and managed implementations. The big difference is the way COM-specific code (that is, the COM interface implementation and automation model calls) is handled.

Add-ins can be loaded by Visual Studio at startup time or on-demand when the user explicitly asks it (using the Add-In Manager), or implicitly asks it (for example, activating a command owned by the add-in). Add-ins also can subscribe to IDE events (that is, to all events supported by the automation model), so that they can respond to system events of Visual Studio.

Add-ins can be written in command-line-safe mode so that they can be utilized when devenv.exe is started through the command line. Of course, command-line add-ins cannot pop up modal dialogs because they would block Visual Studio from running in command-line mode.

The integration architecture allows you to utilize the benefits of add-ins by not only using the automation model, but also by enabling the add-ins to work together with other add-ins. Proper design and documentation of your add-ins will let others use your add-in. When creating a new add-in, always separate its presentation layer from its service layer and allow the latter one to be used through commands.

# Creating a Simple Add-In

The easiest way to learn about the concepts described previously is to create an add-in and look into the source code details. The Visual Studio IDE provides a wizard to help you with the generation of a basic add-in that will come in handy for this endeavor.

# Using the Visual Studio Add-In Wizard

Use the File > New > Project menu item to select the Visual Studio Add-In project type. As shown in Figure 6-16, you will find it under the Other Project Types category in the Extensibility section.

![](bbox=[0.1, 0.65, 0.7, 0.91])

FIGURE 6-16: Selecting the Visual Studio Add-in project type