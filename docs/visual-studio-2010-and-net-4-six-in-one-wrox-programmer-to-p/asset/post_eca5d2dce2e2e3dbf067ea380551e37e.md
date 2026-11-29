
For the easiest interpretation, you can put an equals sign between "Visual Studio Settings" and "configuration values set in the Options dialog." However, the IDE allows persisting settings that you cannot find in the Options dialog, such as the Code Analysis settings. Extensions integrated with Visual Studio also can provide persisted settings that cannot be modified in the Options dialog.

## The Export and Import Settings Wizard

Visual Studio settings can be saved to files, and those files can be loaded into Visual Studio 2010 — even into an instance running on another machine, or into another user profile. This functionality allows you to manage settings, and use them for a number of purposes:

- You can back up the settings you currently use. Later, after changing the settings intentionally or accidentally, you can import the saved settings and restore the former state.
- You can save and load a part of the current settings. For example, if you want to store (and later restore) only the "Fonts and Colors" settings, you can do it.
- You can move settings from one computer to another. For example, you can manually synchronize the Visual Studio settings between your company notebook and home computer.
- Settings can be shared among a team of Visual Studio users — for example, among team members involved into the same software development project.

The key to settings management is the Import and Export Settings Wizard that you can access from the Tools menu. When the wizard starts, it offers you three options on its Welcome page, as shown in Figure 5-19.

![](img/82380937858cf194794c233587bd3c1e_192_0.png)

FIGURE 5-19: The Welcome page of the Export and Import Settings Wizard

You can use the following options:

- Export all environment settings or a selected subset of them into a `.vssettings` file.
- Import all settings from a saved `.vssettings` file, or a subset of settings saved into that file.
- Reset all settings by selecting one from the default collections of settings shipped with Visual Studio.

## Exporting Settings

To save the current settings, choose the "Export selected environment settings" option in the Welcome page and click Next. The wizard moves you to the "Choose Settings to Export" page, where you can define the subset of settings to export. By default, all settings except the "Import and Export Settings" are selected, but you can change this definition by checking and unchecking items in the tree view.

You can expand the nodes in the tree and select or unselect settings under any folder node. Figure 5-20 shows a configuration where only the "Fonts and Colors" settings are chosen to export.

![](img/82380937858cf194794c233587bd3c1e_193_0.png)

FIGURE 5-20: The "Choose Settings to Export" page

Once you have defined the settings to export, click Next to move to the "Name Your Settings file" page. Specify the name of your settings file and the folder where you want to save that file. Click Finish. The Wizard exports the file immediately. It creates a default filename for you that contains the date, but you can overwrite it. The default extension of the file is `.vssettings`. If you omit the extension, the Wizard appends it to the filename.

## Importing Settings

You can import the saved settings by choosing the "Import selected environment settings" option on the Welcome page. Click Next, and you get to the Save Current Settings page, where you can specify a folder and a file to save a backup of the current settings.

Although this page allows you to skip creating a backup file (as Figure 5-21 shows), it is always recommended to create a backup. Once you have imported a `.vssettings` file, the only real rollback option is to re-import the backup file. Otherwise, you must manually configure each setting that does not meet your expectations — and this reconfiguration can be laborious and painful.

![](img/82380937858cf194794c233587bd3c1e_193_1.png)

FIGURE 5-21: The Save Current Settings page

Click Next to move to the "Choose a Collection of Settings to Import" page shown in Figure 5-22. The tree view on this page displays the collection of default settings files shipped with Visual Studio. Under the My Settings folder node, you see your recently used .vssettings files. By clicking the Browse button, you can select any other files to import. You can select any files with a valid settings file schema, even if those do not have the .vssettings extensions in their names. When you have selected the settings file, click Next to move to the "Choose Settings to Import" page. This page follows the same logic as the "Choose Settings to Export" page (Figure 5-20), but here you can select a subset of the settings persisted in the chosen file. Click Finish to create the optional backup file and import the selected setting.

![](img/82380937858cf194794c233587bd3c1e_194_0.png)

FIGURE 5-22: The "Choose a Collection of Settings to Import" page

## Reset All Settings

The third option you can choose in the Export and Import Settings Wizard lets you reset all settings to one of the predefined profiles. The use of this option is very similar to the import option. In the first step ("Save Current Settings page"), you can specify an optional backup file. In the second step, you can choose a default collection of settings (profile). When you click Finish, the backup file is created (assuming you have specified one), and settings are reset to the selected profile.

## Export and Import Options

In the Options dialog box, you can specify a few options that influence how Visual Studio handles setting files:

- Automatically save my settings to this file — This textbox displays the location and name of the .vssettings file you are currently using. When you close the IDE, any changes you have made (such as environment options or debugger and text editor settings) are saved to the current file. The next time you start the IDE, your settings are loaded. Change this textbox if you want to save these settings to a different file or location.
- Use team settings file — When this checkbox is selected, you can share common settings (which are saved to a shared network location) among team members. You can navigate to this shared .vssettings file using the Browse button. This settings file is automatically re-applied each time Visual Studio detects whether a newer version of the file is available.

## Looking into the .vssettings Files

By now, you can imagine what kinds of settings are stored in a .vssettings file. This file has an XML format (unfortunately its schema is not published), and looking into it gives you hints about how Visual Studio stores the settings you've saved. The following code snippet shows an extract from a .vssettings file:

```xml
<UserSettings>
    <ApplicationIdentity version="10.0"/>
    <ToolsOptions>
        <ToolsOptionsCategory name="Environment" RegisteredName="Environment">
            <ToolsOptionsSubCategory name="Documents" RegisteredName="Documents"
                PackageName="Visual Studio Environment Package">
                <PropertyValue name="ShowMiscFilesProject" >true</PropertyValue>
                <PropertyValue name="AutoLoadExternalChanges" >false</PropertyValue>
                <PropertyValue name="CheckForConsistentLineEndings" >true</PropertyValue>
                <PropertyValue name="SaveDocsAsUnicodeWhenDataLoss" >false</PropertyValue>
                <PropertyValue name="InitializeOpenFileFromCurrentDocument" >true
                </PropertyValue>
            </ToolsOptionsSubCategory>
            <ToolsOptionsSubCategory>
                <PropertyValue name="ReuseSavedActiveDocWindow" >false</PropertyValue>
                <PropertyValue name="DetectFileChangesOutsideIDE" >true</PropertyValue>
                <PropertyValue name="DontShowGlobalUndoChangeLossDialog" >true
                </PropertyValue>
            </ToolsOptionsSubCategory>
            <ToolsOptionsSubCategory name="AllowEditingReadOnlyFiles" >true</PropertyValue>
            <PropertyValue name="DocumentDockPreference" >0</PropertyValue>
            <PropertyValue name="MiscFilesProjectSavesLastNItems" >0</PropertyValue>
        </ToolsOptionsSubCategory>
        <ToolsOptionsSubCategory name="FindAndReplace" RegisteredName=
            "FindAndReplace" PackageName="Visual Studio Environment
            Package">
            <PropertyValue name="ShowWarningMessages" >true</PropertyValue>
            <PropertyValue name="InitializeFromEditor" >true</PropertyValue>
            <PropertyValue name="ShowMessageBoxes" >true</PropertyValue>
            <PropertyValue name="HideWindowAfterMatchFromQuickFindReplace" >
                False</PropertyValue>
        </ToolsOptionsSubCategory>
        <!- ... ->
    </ToolsOptions>
    <ToolsOptionsCategory>
        <!- ... ->
    </ToolsOptions>
    <!- ... ->
</UserSettings>
```

If you look closely, you can recognize several categories, pages, and settings in the Options dialog. The <ToolsOptions>, <ToolsOptionsCategory>, and <ToolsOptionsSubCategory> elements form the page hierarchy within the Options dialog. <PropertyValue> elements define settings you can manage in a page.

You can find the .vssettings files for predefined profiles under the Visual Studio 2010 installation directory in the Common7\IDE\Profiles folder. You should take the time to examine these files to get more information about settings.
