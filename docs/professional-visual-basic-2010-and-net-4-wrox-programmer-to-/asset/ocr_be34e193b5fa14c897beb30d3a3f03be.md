If the referenced assembly does not contain a strong name, then it is assumed that the referenced assembly is application-private and is located in the application’s directory. The CLR takes the name of the referenced assembly and appends .dll to create the filename that contains the referenced assembly’s manifest. The CLR then searches in the application’s directory for the filename. If it’s found, then it uses the version indicated, even if the version number is different from the one specified in the manifest. Therefore, the version numbers of application-private assemblies are not checked, because the application developer, in theory, has control over which assemblies are deployed to the application’s directory. If the file cannot be found, the CLR raises a System.IO.FileNotFoundException.

# ## Automatic Quick Fix Engineering Policy

If the referenced assembly contains a strong name, then the process by which an assembly is loaded is different:

+   1. The three different types of assembly configuration files (discussed later) are consulted, if they exist, to see whether they contain any settings that will modify which version of the assembly the CLR should load.
+   2. The CLR then checks whether the assembly has been requested and loaded in a previous call. If it has, it uses the loaded assembly.
+   3. If the assembly is not already loaded, then the GAC is queried for a match. If a match is found, it is used by the application.
+   4. If any of the configuration files contains a codebase (discussed later) entry for the assembly, then the assembly is looked for in the location specified. If the assembly cannot be found in the location specified in the codebase, then a TypeLoadException is raised to the application.
+   5. If there are no configuration files or no codebase entries for the assembly, then the CLR probes for the assembly starting in the application’s base directory.
+   6. If the assembly still isn’t found, then the CLR asks the Windows Installer service if it has the assembly in question. If it does, then the assembly is installed and the application uses it. This is a feature called on-demand installation.

If the assembly hasn’t been found by the end of this entire process, then a TypeLoadException is raised.

Although a referenced assembly contains a strong name, this does not mean that it has to be deployed into the GAC. This enables application developers to install a version with the application that is known to work. The GAC is consulted to see whether it contains a version of an assembly with a higher build revision number to enable administrators to deploy an updated assembly without having to reinstall or rebuild the application. This is known as the Automatic Quick Fix Engineering Policy.

# ## Configuration Files

The default versioning policy described earlier may not be the most appropriate policy for your requirements. Fortunately, you can modify this policy through the use of XML configuration files to meet your specific needs. Two types of configuration files can hold versioning information:

+   - The first is an application configuration file, and it is created in the hosting directory. As the name implies, this configuration file applies to a single application only. You need to create the application configuration file in the application directory with the same name as the application filename and append .config. For example, if you have a Windows Forms application called HelloWorld.exe installed in the C:\HelloWorld directory, then the application configuration file would be C:\HelloWorld\HelloWorld.exe.config. Note that if your project contains an app.config file, that file is copied to the application configuration file during a build of your project.
+   - The second type of configuration file is called the machine configuration file. It is named machine.config and can be found in the C:\Windows\Microsoft.NET\Framework\v4.0.xxxx\CONFIG directory. The machine.config file overrides any other configuration files on a machine and can be thought of as containing global settings.