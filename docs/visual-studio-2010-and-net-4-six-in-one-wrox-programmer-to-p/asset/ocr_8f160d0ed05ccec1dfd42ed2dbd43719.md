The UserVisible attribute of this format definition is used with the true parameter. Since this attribute of the non-text format definition was marked with false, that cannot be customized through this dialog.

# SUMMARY

Visual Studio is not only a tool but a real development platform you can customize and extend to turn it into your ultimate tool. From its first version, Visual Studio was designed with extensibility in mind, and you now have many options to change or enhance built-in functions, as well as creating new ones.

Although developers generally do not take into account customization and configuration as methods of extending applications, this is a real alternative. Many third-party tools (such refactoring tools, document generators, and so on) provide GUIs, configuration files to customize them in order to create new functionality. Code snippet management is a good example showing that Visual Studio itself also supports this option.

Macros provide the easiest way to extend Visual Studio. You can automate repetitive tasks in a few minutes by using the macro recording capabilities of Visual Studio. Macros access the Visual Studio automation object model, and easily combine the IDE commands and objects to establish the desired behavior. Although macros are great for task automation, they are not the right tools to create totally new functionality. When using macros, you should be aware of the fact that anyone can see the source code of your macro. Macros do not let you extend the UI or the services of Visual Studio.

Add-ins are much more powerful for developing Visual Studio extensions, because, in addition to accessing the Visual Studio automation objects, you can add new user interface elements to the IDE (such as tool windows, menu and toolbar commands, and so on). An add-in is actually a COM object implementing two COM interfaces. They can integrate into the IDE so that you actually do not know they are implemented as add-ins when you use them. The functions you add with an add-in look as if they were part of the IDE. An add-in is a compiled (managed or native) binary, so you can use the same intellectual property guarding techniques as for any other managed or native binaries.

While extensibility through macros and add-ins are built into Visual Studio out-of-the-box, by installing the VS SDK, you can use other options.

The most powerful way of developing Visual Studio extensions is to integrate Visual Studio packages into the IDE. These packages are not limited to using the automation model, or only to a few core services, but can access the whole infrastructure of Visual Studio just like the packages created by the development team at Microsoft. The VS SDK provides the Managed Package Framework to let you create VSPackages with managed code using either C# or VB. The VSPackage wizard helps you to create skeleton code for your packages in a few minutes.

Visual Studio 2010 has a brand-new code editor entirely written in managed code. This editor uses WPF as its presentation technology, and the development team designed it with extensibility in mind.