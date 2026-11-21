
## How to deploy ASP.NET web applications

- How to work with Visual Studio's one-click publish feature............786
  - How to work with the Publish Web wizard............................786
  - How to work with publish profiles....................................788
  - How to set the file publish options ................................790
- How to use the File System method ....................................792
  - How to define the connection ........................................792
  - The published files....................................................792
- How to use the Web Deploy method .....................................794
  - How to define the connection ........................................794
  - How to set the database options .....................................796
  - How to preview the files to be published.............................798
  - The published files....................................................798
- Perspective ............................................................800

## How to work with Visual Studio's one-click publish feature

Deployment refers to the process of copying an ASP.NET web application from the development system to the production server where it can be accessed by users. An application can also be deployed to a test server so it can be tested in a different environment before it goes live. Visual Studio provides a *one-click publish* feature for deploying, or *publishing*, a web application. In the following topics, you’ll get started with the Publish Web wizard that provides for one-click publishing.

### How to work with the Publish Web wizard

The one-click publishing feature that’s available in Visual Studio allows you to publish to various targets, such as a hosting provider, Microsoft Azure, or the local file system. It provides four methods for publishing to these targets, as summarized in figure 22-1. In this chapter, you’ll learn how to use the File System and Web Deploy methods.

To use any of these methods, you start by displaying the Publish Web wizard as described in this figure. As you can see, this wizard includes four tabs named Profile, Connection, Settings, and Preview. You’ll learn how to use these tabs as you progress through this chapter.

For now, you should know that some of the tabs of the Publish Web wizard look different depending on which publish method you choose. In addition, you don’t need to use all of these tabs for every method. In the next two topics, then, you’ll learn how to use the Profile and Settings tabs with any method. Then, in the rest of this chapter, you’ll see how to work with the other tabs and other options on the Settings tab when you use the File System and Web Deploy methods.

Another important thing to know is that the information that’s presented here only covers basic deployment scenarios. You can actually make many more customizations when you use Visual Studio to deploy your web applications. For more information, you can start with the overview that’s presented at the URL in this figure.

### The Publish Web dialog box

![](img/5cb033197cf93d63092d2de16fc45438_808_0.png)

### The four methods for publishing to a selected target

| Method | Description |
|---|---|
| File System | Deploys files to a folder on the local file system so you can use your own FTP tool to copy them to a server. |
| FTP | Uses File Transfer Protocol (FTP) to deploy files to the target server over a network. |
| Web Deploy | Similar to FTP but has additional functionality like only copying files that have changed, deploying databases, and changing settings. |
| Web Deploy Package | Creates and deploys a .zip file that contains the files for the web application that can later be installed on the target server. |

### How to start the Publish Web wizard

- Select the project in the Solution Explorer and then choose the Build→Publish <project name> command. Or, right-click the project in the Solution Explorer and select Publish from the shortcut menu that’s displayed.

### Description

- When an application is complete, you’ll need to deploy it to the server where it will be accessed by users. To do that, you can use Visual Studio’s one-click publish feature.
- For an overview of web deployment with Visual Studio, you can go to this URL: https://msdn.microsoft.com/en-us/library/dd394698(v=vs.110).aspx

### How to work with publish profiles

To create a *publish profile*, you use the Profile tab as shown in figure 22-2. One way to create a profile is to click on the Custom option in the Select a Publish Target section of the tab. Then, the New Custom Profile dialog box is displayed. To create a profile, you simply enter a name and click the OK button.

If you've already created one or more profiles, a drop-down list and the Manage Profiles button become available. In this figure, the drop-down list shows that a profile named Ch10Cart_FileSystem has already been created. This list also contains a <New Custom Profile> option that you can use to display the New Custom Profile dialog box.

You can also create a profile by importing a .publishsettings file. You'll often use this technique when you use a hosting provider or Microsoft Azure, and it can simplify the process of creating a publish profile. To import a .publishsettings file, click on the Import option in the list of options. Then, use the Import Publish Setting dialog box that's displayed to navigate to and import the settings file.

To edit an existing profile, you select it from the drop-down list. Then, you can navigate to any tab to make the changes you need. You can also use the Manage Profiles button to manage the profiles you create. The dialog box that's displayed when you click this button lets you rename or remove profiles.

### The Profile tab of the Publish Web dialog box

![](img/5cb033197cf93d63092d2de16fc45438_810_0.png)

### Description

- To add a new custom profile, click on the Custom option in the middle of the Profile tab. Then, enter a name in the New Custom Profile dialog box that’s displayed.
- If you’ve already created one or more profiles, a drop-down list and the Manage Profiles button become available. Then, you can select <New Custom Profile> from the drop-down list to display the New Custom Profile dialog box.
- You can also create a profile by importing a .publishsettings file. To do that, click on the Import option in the middle of the Profile tab, and then use the Import Publish Settings dialog box that’s displayed to navigate to the .publishsettings file.
- To edit an existing profile, select it from the drop-down list to display its options in the Publish Web wizard.
- To manage the profiles for an application, click on the Manage Profiles button. Then, a dialog box is displayed that lets you rename and remove existing profiles.

### How to set the file publish options

The Settings tab of the Publish Web dialog box lets you set options related to the files that are published to the target server. In figure 22-3, you can see the options in the File Publish Options section of this tab. When you create a new profile, none of these options are selected by default.

The first file publish option, Delete All Existing Files Prior to Publish, lets you remove all the files for the application that were previously deployed to the server. That way, if some files were removed from the application, they will no longer be included on the server. You should be aware of two things related to this option. First, it isn’t available if you choose the Web Deploy Package publish method. Second, it can have unexpected results in some situations. If you select this option, then, you should be sure to preview your files before publishing, which you’ll learn to do later. Because the preview functionality isn’t available for every publish method, though, you should be cautious as you decide whether to select this option.

When you publish a web application, all of the C# code-behind files, designer files, and class files are compiled to a single assembly and the source files aren’t deployed. When you publish the Shopping Cart application that was presented in chapter 10, for example, the code-behind files and designer files for the pages as well as the C# class files in the Models folder are compiled. If you also want to include the C# code for any Global.asax files, the aspx files for any master pages, and the ascx files for any user controls in the assembly, you can select the Precompile During Publishing option.

The Configure link to the right of the Precompile During Publishing option also becomes available if you select this option. If you click this link, the Advanced Precompile Settings dialog box shown here is displayed. This dialog box lets you set additional options related to precompiled deployment. The option you’re most likely to use is Allow Precompiled Site to be Updatable, which is selected by default. If this option is selected, all of the aspx files will be deployed with their original code, and you’ll be able to make changes to that code even after the web application is deployed.

If you don’t want the aspx code to be modifiable after it’s deployed, you can remove the check mark from this option. Then, the aspx files will be compiled along with the other files. Although files with the same names as the aspx files will still be deployed, they will be used only as placeholders. In that case, instead of containing aspx code, each file will contain text that says that the file was generated by the precompile tool.

The last file publish option, Exclude Files From the App_Data Folder, determines whether the files in the App_Data folder are deployed. You might select this option if you include a database in the App_Data folder during development, but your deployed application uses a database on a database server.

In addition to the file publish options that are available from the Settings tab, this tab also includes database options. Since these options aren’t available for every publish method, they’re not shown here. But, you’ll see them later when you learn how to use the Web Deploy method.
