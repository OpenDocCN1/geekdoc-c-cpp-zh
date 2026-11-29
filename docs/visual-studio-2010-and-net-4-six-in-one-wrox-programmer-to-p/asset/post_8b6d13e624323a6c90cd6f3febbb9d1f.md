
| CATEGORY | DESCRIPTION |
|---|---|
| Projects and Solutions | This category allows you to set up project and user template folders, as well as providing options for the Build and Run commands. You can also specify Visual Basic defaults and general Visual C++ project settings. |
| Source Control | Visual Studio can integrate with source control providers. In this category, you can select the provider you want to work with, and you can set up the selected provider's options. Also, you can influence how the environment interacts with the provider. For example, you can define whether a file should be automatically checked out when you start modifying it. |
| Text Editor | This category provides general and language-specific pages to define the behavior of the text editor in a specific context. The All Languages page defines options (such as handling tabs and indentations) that should be used globally for all languages. Language-specific pages allow you to override the global options and define language-specific options. For example, the Basic page lets you define whether End constructs should be automatically inserted into your code. |
| Debugging | This category provides six pages with almost a hundred options for configuring the debugging experience. |
| Test Tools | This category allows you configuring tools related to testing. Among the other options, you can set up the language of the default test project, define the test execution environment, and set the default actions for the dialog boxes displayed while tests are running. |

You can navigate to any page and change any settings there. When you are ready with the changes, click OK, and the Options dialog saves all settings on all pages. Clicking Cancel on any page cancels all change requests, including changes made on other pages. Some changes to option settings (such as Language settings) will only take effect after you close and restart Visual Studio. In this case, closing the Options dialog will display a message to let you know that you need to restart the IDE.

## Changes in Option Pages

Visual Studio 2010 added lots of functions to the IDE compared to the Visual Studio 2008 version. In addition to these functional enhancements, Visual Studio 2010 was built with new technologies. For example, the IDE now uses Windows Presentation Foundation (WPF) as the UI technology for most of the visual elements in the shell.

This section lists a number of the most important changes in the Options dialog as a result of either the functional enhancements or the technology improvements in Visual Studio 2010.

### Visual Experience Options

As you have learned, Visual Studio 2010 changed how document windows are handled in the IDE. While Visual Studio 2008 allowed you to select between tabbed documents and multiple documents mode (have a look at Figure 5-2), Visual Studio 2010 handles tabbed documents, and allows floating document windows with multiple monitors. These options have been removed from the General page of the Environment category.

Because of the WPF shift, the General page contains new visual experience options, as shown in Figure 5-16. These options include the following:

- Automatically adjust visual experience based on client performance — WPF is a technology that allows a rich user experience that includes such visual effects as gradients, animations, and media. This option specifies whether Visual Studio sets the adjustment to the visual experience automatically, or you set the adjustment explicitly. This adjustment may change the display of colors from gradients to flat colors, or it may restrict the use of animations in menus or pop-up windows.

- Enable rich client experience — This enables the full visual experience of Visual Studio, including gradients and animations. Clear this option when using Remote Desktop connections or older graphics adapters, because these features may result in poor performance in those cases.

- Use hardware graphics acceleration if available — WPF can leverage the hardware acceleration built into graphics adapter cards. With this option, you can declare that you want to use hardware graphics acceleration if it is available, rather than software acceleration. As shown in Figure 5-16, the page always displays a message below this option that tells you whether Visual Studio is using software or hardware acceleration.

### Extension Manager Page

As discussed in Chapter 2, the extension installation experience in Visual Studio 2010 has been radically changed. The new Extension Manager dialog now shows available online extensions that are regularly updated, and these can be installed with a single click of a button.

The Environment category contains a new page, Extension Manager, where you can set up the behavior of this dialog.

As shown in Figure 5-17, you can use the following options:

- Enable access to extensions on the Visual Studio Gallery — This option is checked by default. It allows you to browse, download, and install extensions within the Extension Manager dialog. If the checkbox is unchecked, you cannot browse the Gallery. Instead, a message warns you that you must first enable this option.

- Automatically check for updates to installed extensions — The VSIX deployment mechanism used in Visual Studio 2010 recognizes that a new extension is an update of an old one. If you check this option, the Extension Manager will automatically search the Visual Studio Gallery to discover available updates for your installed extensions.

- Load per-user extensions when running as administrator — Extensions are installed on a per-user basis. This option controls whether the per-user extensions should be loaded when you start Visual Studio in elevated mode (with the “Run as Administrator” command). If this option is unchecked, all extensions are disabled in elevated mode. The Extension Manager will list those extensions, but does not integrate them with the IDE. This option can be changed only in elevated mode.

![](img/82380937858cf194794c233587bd3c1e_190_0.png)

FIGURE 5-17: The Extension Manager options page

### Projects and Solutions

In Visual Studio 2010, the Visual C++ project system (that is, the behavior of Visual C++ projects in the Solution Explorer, the related functionality, such as build, configuration, and deployment) has been fundamentally changed. The VC++ Directories page under the “Projects and Solutions” category has been deprecated. Of course, developers can still set the C++ directories, but now these options can be accessed on a user property sheet that is added by default to all C++ projects. To access this page, you must click on the Properties item in the context menu of a C++ project.

### Text Editor

Because of the new Visual Studio editor, and changes in languages, there have been slight changes in the Text Editor category. These include the following:

- Two options (“Go to selection anchor after escape” and “Include insertion point movements in Undo list”) have been dropped from the General page. They are no longer supported in Visual Studio 2010.

- Because F# has become a standard part of Visual Studio 2010 (assuming, of course, that you did not uncheck the F# language option when installing Visual Studio), the Text Editor category now contains a page for F#.

- The Basic category contains a new option in the VB Specific page — the “Enable highlighting of references and keywords” checkbox. When you check it, the text editor can highlight all instances of a symbol, or all of the keywords in a clause, such as if . . Then . . While . . End While, or Try . . Catch . . Finally. You can navigate between highlighted references or keywords by pressing Ctrl+Shift+down arrow or Ctrl+Shift+up arrow.

- Visual Studio 2008 included several pages related to Transact-SQL scripts (SQL Script, T-SQL, TSQL7, T-SQL80, and T-SQL90). In Visual Studio 2010, the language services behind Transact-SQL changed, and you can configure them on the SQLCDE, Transact-SQL, and T-SQL 90 pages.

## Visual Studio Settings

When you tailor the IDE to fit your needs, the current set of configuration values is persisted. So, the next time you launch Visual Studio, your settings are retrieved. There are many things you can configure in Visual Studio, including tool windows, menus and toolbars, IDE options, keyboard shortcuts, the Toolbox, and many more.

Visual Studio provides several persistence mechanisms. For example, it stores the window layout in XML files, as well as the toolbar and menu settings in a binary file. The term “Visual Studio Settings” is cumbersome and has the following two interpretations:

- All settings in Visual Studio that you can configure anywhere in the IDE.

- The set of configuration values that can be saved to Visual Studio Settings files and load from them — that is, the configuration you can change in the Options dialog, as shown in Figure 5-18.

![](img/82380937858cf194794c233587bd3c1e_191_0.png)

FIGURE 5-18: Options dialog

In articles, whitepapers, and Visual Studio documentation, these interpretations are not explained very well, and sometimes it is not clear what is meant by “settings.” This section uses the second interpretation — and this is the one mostly used in MSDN documentation.
