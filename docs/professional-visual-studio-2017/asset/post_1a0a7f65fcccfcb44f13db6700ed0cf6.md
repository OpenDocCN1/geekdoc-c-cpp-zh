
cases, particularly when building ASP.NET projects, you need to increase verbosity to diagnose a build error. Visual Studio 2017 has the capability to control the log file verbosity independently of the output.

## VB Options

VB programmers have four compiler options that can be configured at a project or a file level. You can also set the defaults on the Projects and Solutions > VB Defaults node of the Options dialog.
Option Strict enforces good programming practices by making developers explicitly convert variables to their correct types, rather than letting the compiler try to guess the proper conversion method.
This results in fewer runtime issues and better performance.

> NOTE
> We advise strongly that you use Option Strict to ensure that your code is not implicitly converting variables inadvertently. If you are not using Option Strict, with all the language features included in .NET Framework, you may not be making the most effective use of the language.

## IMPORTING AND EXPORTING SETTINGS

When you have the IDE in exactly the configuration you want, you may want to back up the settings for future use. You can do this by exporting the IDE settings to a file that can then be used to restore the settings or even transfer them to a series of Visual Studio 2017 installations so that they all share the same IDE setup.

> NOTE
> The Environment > Import and Export Settings node in the Options dialog enables you to specify a team settings file. This can be located on a network share, and Visual Studio 2017 can automatically apply new settings if the file changes.

To export the current configuration, select Tools > Import and Export Settings to start the Import and Export Settings wizard. The first step in the wizard is to select the Export option and which settings are to be backed up during the export procedure. As shown in Figure 3-23, a variety of grouped options can be exported. The screenshot shows the Options section expanded, revealing that the Debugging and Projects settings will be backed up along with the Test Execution and Performance Tools configurations. As the small exclamation icon indicates, some settings are not included in the export by default because they contain information that may infringe on your privacy. You need to select such sections manually if you want them to be included in the backup. After you select the settings you want to export, you can progress through the rest of the wizard, which might take a few minutes depending on the number of settings being exported.

![](img/4b094f2fedf2a850ca45ab75a3c83389_142_0.png)

**FIGURE 3-23**

Importing a settings file is just as easy. The same wizard is used, but you select the Import option on the first screen. Rather than simply overwriting the current configuration, the wizard enables you to back up the current setup first. You can then select from a list of preset configuration files — the same set of files from which you can choose when you first start Visual Studio 2017 — or browse to a settings file that you created previously. When the settings file has been chosen, you can then choose to import only certain sections of the configuration or import the whole lot. The wizard excludes some sections by default, such as External Tools or Command Aliases, so that you don’t inadvertently overwrite customized settings. Make sure you select these sections if you want to do a full restore.

> NOTE
> If you just want to restore the configuration of Visual Studio 2017 to one of the default presets, you can choose the Reset All Settings option in the opening screen of the wizard, rather than go through the import process.

Visual Studio provides the ability for team members to share settings. One of the reasons this facility can be so useful is the result of seemingly innocuous settings, such as the tab stops and whether tabs are converted to spaces. When different team members have different settings, merely editing a file can cause nonfunctional code changes (for example, the addition or removal of a space at the beginning of a line has no effect on the functioning of the code). However, when these code files get checked in to a source code repository, those changes have the potential to appear as conflicts.

If you are working with a team of developers on the same code base, it’s a good idea to work from a common settings file. In the Environment > Import and Export Settings option of the Tools > Options menu, there is a Use Team Settings File check box, as shown in Figure 3-24.

![](img/4b094f2fedf2a850ca45ab75a3c83389_144_0.png)

**FIGURE 3-24**

When this check box is selected, a path to a shared Visual Studio settings file must be specified. In case you are concerned about losing any individuality with respect to customizing Visual Studio, only those settings that are found in the shared settings file are applied. You can create your own customizations so long as they don’t conflict with the shared settings.

## Synchronized Settings

Like many Microsoft products, Visual Studio 2017 is increasing its awareness of all things cloud. You can sign in to Visual Studio with a Microsoft account and your Visual Studio settings will be synchronized across all of your machines. This synchronization process, although turned on by default (presuming that you have signed in), does not apply to every single setting in Visual Studio. The following settings are synchronized:

- Your development settings (that is, the set of options and keyboard bindings you selected when you launched Visual Studio for the first time)
- The Theme settings on the Environment > General options page
- All of the settings on the Environment > Fonts and Colors options page
- All keyboard shortcuts on the Environment > Keyboard options page
- All settings on the Environment > Startup options page
- All settings on the Text Editor options pages
- All user-defined command aliases

It is possible to turn synchronization off altogether, through the Environment > Synchronized Settings option page (see Figure 3-25). To turn off synchronization completely, make sure that the Synchronize Settings Across Devices When Signed into Visual Studio the check box is not selected. It’s also possible to segregate the synchronization of the settings so that they are only shared when you are logged in to Azure Active Directory and not when you’re logged in to an on-premise Active Directory domain.

![](img/4b094f2fedf2a850ca45ab75a3c83389_146_0.png)

**FIGURE 3-25**

> NOTE
> If you are upgrading to Visual Studio 2017, it’s possible that you will receive a slightly different message when configuring your synchronized settings. Specifically, a warning message might appear in the Options dialog box saying “Synchronized settings on this machine have been disabled because the online collection of settings is different.” There is also a link to resolve the conflict. If you choose to resolve the conflict, a dialog appears giving you three options: copying the settings from the cloud to your environment (overwriting your local settings), copying the settings from your environment to the cloud (overwriting your cloud settings), and not enabling synchronization. With the first two selections, synchronization is enabled.

## SUMMARY

This chapter covered only a core selection of the useful options available to you as you start to shape the Visual Studio interface to suit your own programming style; many other options are available. These numerous options enable you to adjust the way you edit your code, add controls to your forms, and even select the methods to use when debugging code.

The settings within the Visual Studio 2017 Options page also enable you to control how and where applications are created, and even to customize the keyboard shortcuts you use. What's more, the options that you modify on one instance of Visual Studio can be automatically and seamlessly synchronized across all of the different instances of Visual Studio that you use.

Throughout the remainder of this book, you can see the Options dialog revisited according to specific functionality such as compiling, debugging, and writing macros.
