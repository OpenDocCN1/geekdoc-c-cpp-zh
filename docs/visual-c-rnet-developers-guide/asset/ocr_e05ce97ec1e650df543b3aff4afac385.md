contains a string that tells Help Workshop how to display the macro on the Index page. Use this entry when you have more than one help file and want to display a particular keyword file-wide. For example, I often place the glossary and list of acronyms in a separate file and then use the UI macro to create a file-wide jump to them. The keyword macro is the method I use to do this. The user never even realizes that he or she has loaded another file—it's that transparent.

I previously discussed the * footnote. The Build Tags tab of the Options dialog is where you use this feature. The main idea is to provide Help Workshop with a list of build tags that you want to include in a help file. Even if an RTF file contains other topics, it won't include them in the help file if you don't include the build tag. If you leave this page blank, Help Workshop assumes you want to include all RTF file topics as part of the final help file.

The Fonts tab of the Options dialog is your first chance to customize the look and feel of your help file. If you're creating an RTF file using a text editor, this feature can save you some time. The Character Set field selects a character set for your help file; the default is ANSI. You can also choose from language types such as Arabic. The Font in WinHelp Dialog Boxes field defines a default font type. Click Change and you'll see a Font dialog containing three fields. The first defines the font name, the second the font point size, and the third defines the character set. The list box below the Font in WinHelp Dialog Boxes field changes the general fonts used within the Windows Help file. It lets you substitute one font for another. The Add button displays an Add/Edit Font Mapping dialog that contains two groups of three fields. The three fields are the same as ones used in the Font dialog I just described. The only problem is the settings on this tab won't work if your word processor overrides the settings—something that generally happens if you use a product like Word for Windows.

# Defining Windows

Defining options is only the first phase of creating a project file—you need to define some windows to display your data. I always create one window called Main. Ancillary windows may include a Glossary window to display terms.

Creating a window is simple. Click Windows in the Main window to display the Window Properties dialog shown here.

![](bbox=[0.22, 0.62, 0.56, 0.84])

The General tab is where you'll start. Click Add and you'll see an Add a New Window dialog with two fields. One field contains the name of the window. The other field contains the window type. Help Workshop creates three window types: procedural, reference, and error