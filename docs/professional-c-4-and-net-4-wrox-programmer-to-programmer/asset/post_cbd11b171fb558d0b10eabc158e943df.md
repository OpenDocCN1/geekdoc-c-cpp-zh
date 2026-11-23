
![](img/70ec1e507fa16a933b9a183760a019c9_1467_0.png)

FIGURE A-5

![](img/70ec1e507fa16a933b9a183760a019c9_1467_1.png)

FIGURE A-6

You can create shield icons in your application by using the new command link control that is shown later in this appendix.

When the user clicks a control with a shield icon, an elevation prompt is shown. Elevation prompts are different, depending on the type of application that is elevated. The system differentiates between applications that are delivered with Windows (with the default setting of Windows 7, this prompt is not shown at all), applications that contain a certificate, and applications without a certificate. Of course, for applications without a certificate the prompt is shown with a special emphasis by highlighting it in color and marking the unknown publisher in bold.

## DIRECTORY STRUCTURE

The directory structure of Windows changed with Windows Vista and that new structure continues with Windows 7. There's no longer a directory c:\Documents and Settings\username. It has been replaced by the new folder c:\Users\username\Windows XP defines the subdirectory My Documents for storing user-specific data. Windows 7 defines c:\Users\username\Documents.

If you just follow the simple rule not to use hard-coded path values with the program, it doesn't matter where the real folders are located. The folders differ with different Windows languages anyway. For special folders, use the Environment class and the SpecialFolder enumeration:
string folder = Environment.GetFolderPath(Environment.SpecialFolder.Personal);

Some of the folders defined by the SpecialFolder enumeration are described in the following table.

| CONTENT | SPECIALFOLDER ENUMERATION | WINDOWS 7 DEFAULT DIRECTORY |
|---|---|---|
| User-specific documents | Personal | C:\Users\<User>\Documents |
| User-specific data for roaming users | ApplicationData | C:\Users\<User>\AppData\Roaming |
| User-specific data that is local to a system | LocalApplicationData | C:\Users\<User>\AppData\Local |
| Program files | ProgramFiles | C:\Program Files |
| Program files that are shared among different programs | CommonProgramFiles | C:\Program Files\Common Files |
| Application data common to all users | CommonApplicationData | C:\ProgramData |

> At logoff, the content of roaming directories is copied to the server, so if the user logs on to a different system, the same content is copied and is, thus, available on all systems accessed by the user.

With the special folders, you must be careful that a normal user doesn't have write access to the program files directory. You can write user-specific data from the application to LocalApplicationData, or for roaming users, to ApplicationData. Data that should be shared among different users can be written to CommonApplicationData.

## NEW CONTROLS AND DIALOGS

Windows Vista and Windows 7 deliver several new controls. The command link control is an extension to the Button control and is used in combination with several other controls. The task dialog is a next-generation MessageBox, and for opening and saving files, new dialogs are available as well.

### Command Link

Command link controls are an extension of the Windows Button control. Command links contain an optional icon and note text. This control is often used in task dialogs and wizards and gives much more information than button controls with OK and Cancel context.

With .NET applications, you can create command link controls by using the Windows API Code Pack. If you add the project Microsoft.WindowsAPICodePack.Shell to your solution, you can add a Windows Forms CommandLink controls from the toolbox to your Windows Forms application. The class CommandLink derives from the System.Windows.Forms.Button class. A command link is an extension of the native Windows Button and defines additional Windows messages and a new style to configure the Button. The wrapper class CommandLink sends the Windows messages BCM_SETNOTE and BCM_SETSHIELD and sets the style BS_COMMANDLINK. The public methods and properties offered in addition to the members of the Button class are NoteText and ShieldIcon.

The following code segment creates a new command link control that sets the NoteText and ShieldIcon. Figure A-7 shows the configured command link during runtime.

![](img/70ec1e507fa16a933b9a183760a019c9_1469_0.png)

```
this.commandLink1 = new Microsoft.WindowsAPICodePack.Controls.
this.commandLink1.FlatStyle = System.Windows.Forms.FlatStyle.System;
this.commandLink1.Location = new System.Drawing.Point(44, 54);
this.commandLink1.Name = "commandLink1";
this.commandLink1.NoteText = "Clicking this command requires * + administrative rights";
this.commandLink1.ShieldIcon = true;
this.commandLink1.Size = new System.Drawing.Size(193, 121);
this.commandLink1.TabIndex = 0;
this.commandLink1.UseVisualStyleBackColor = true;
this.commandLink1.Click += new System.EventHandler(this.OnClickCommandLink);
```

code snippet WindowsFormsCommandLink/Form1.Designer.cs

For WPF, the command link is redefined as a WPF user control. This control is located in the namespace Microsoft.WindowsAPICodePack.Controls.WindowsPresentationFoundation with the name CommandLink. The Icon property allows you to specify an IconSource, the Link property, the value of the main text, and the Note property, the value of the additional text. Figure A-8 shows the result of this command link.

![](img/70ec1e507fa16a933b9a183760a019c9_1469_1.png)

```
<shell:CommandLink Icon="Images/Globe.ico" x:Name="commandLink1"
Text="Browse the Web"
Note="Find out more on the World Wide Web."
Click="OnBrowse" Margin="5" Height="57"
VerticalAlignment="Top"
HorizontalAlignment="Center" />
```

code snippet WPFCommandLink/MainWindow.xaml

### Task Dialog

The task dialog is a next-generation dialog that replaces the old message box. The task dialog is part of the new common controls. The Windows API defines the functions TaskDialog and TaskDialogIndirect to create task dialogs. TaskDialog allows you to create simple dialogs; TaskDialogIndirect is used to create more complex dialogs that contain command links and expanded content.

With the Windows API Code Pack, the native API call to TaskDialogIndirect() is wrapped with P/Invoke:

```
[DllImport(Comdlg32Names.Comdlg32, CharSet = CharSet.Auto,
SetLastError = true)]
internal static extern HRESULT TaskDialogIndirect(
[In] TASKDIALOGCONFIG pTaskConfig,
[Out] out int pnButton,
[Out] out int pnRadioButton,
[MarshalAs(UnmanagedType.Bool)] out bool pfVerificationFlagChecked);
```

The first parameter of TaskDialogIndirect() is defined as a TASKDIALOGCONFIG class that maps to the same structure of the native API call:

```
[StructLayout(LayoutKind.Sequential, CharSet = CharSet.Auto, Pack = 4)]
internal class TASKDIALOGCONFIG
{
    internal uint cbSize;
    internal IntPtr hwndParent;
    internal IntPtr hInstance;
    internal TASKDIALOG_FLAGS dwFlags;
    internal TASKDIALOG_COMMON_BUTTON_FLAGS dwCommonButtons;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszWindowTitle;
    internal TASKDIALOGCONFIG_ICON_UNION MainIcon;
    // NOTE: 32-bit union field, holds pszMainIcon as well
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszMainInstruction;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszContent;
    internal UINT cButtons;
    internal IntPtr pButtons; // Ptr to TASKDIALOG_BUTTON structs
    internal int nDefaultButton;
    internal UINT cRadioButtons;
    internal IntPtr pRadioButtons; // Ptr to TASKDIALOG_BUTTON structs
    internal int nDefaultRadioButton;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszVerificationText;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszExpandedInformation;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszExpandedControlText;
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszCollapsedControlText;
    internal TASKDIALOG_COMMON_BUTTON_FLAGS dwCommonButtons;
    // NOTE: 32-bit union field, holds pszFooterIcon as well
    [MarshalAs(UnmanagedType.LPWStr)]
    internal string pszFooter;
    internal PFTASKDIALOGCALLBACK pCallback;
    internal UINT_PTR lpCallbackData;
    internal UINT cxWidth;
}
```

To use the new version of the common controls with a WPF application, an application manifest with the reference to version 6.0 of the common controls library must be added:

```
<?xml version="1.0" encoding="utf-8"?>
<asmv1:assembly manifestVersion="1.0" xmlns="urn:schemas-microsoft-com:asm.v1"
    xmlns:asmv1="urn:schemas-microsoft-com:asm.v1"
    xmlns:asmv2="urn:schemas-microsoft-com:asm.v2"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<assemblyIdentity version="1.0.0.0" name="MyApplication.app"/>
<dependency>
<dependentAssembly>
<assemblyIdentity type="win32"
    name="Microsoft.Windows.Common-Controls"
    version="6.0.0.0"
    processorArchitecture="*"
    publicKeyToken="6595b64144ccf1df"
    language="*" />
</dependentAssembly>
</dependency>
</asmv1:assembly>
