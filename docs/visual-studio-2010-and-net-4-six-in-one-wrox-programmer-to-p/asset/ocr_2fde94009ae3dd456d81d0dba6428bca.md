Notice that the “Output location” field contains a path within your user profile. The template itself is a ZIPped archive that is about to be exported into the Visual Studio 10\My Exported Template folder under your profile’s documents folder.

When you click Finish, the wizard collects all the files to include in the project template and puts them into a .zip archive. At the end of the process, the output folder is opened in a new Windows Explorer instance, and you can see the Basic Command Console.zip file there. Open this archive to have a look at its content. You will see a folder and four files, as illustrated in Figure 4-8.

| Name | Type |
| :--- | :--- |
| Properties | File Folder |
| _TemplateIcon.ico | Icon |
| Console1.csproj | Visual C# Project File |
| MyTemplate.vstemplate | Visual Studio Project/Item Template File |
| Program.cs | Visual C# Source File |

FIGURE 4-8: Project template content created

In addition to the original files of the project, you should note two new files created by the wizard — _TemplateIcon.ico and MyTemplate.vstemplate. Later in this chapter, you’ll learn what these files are and what their roles are in Visual Studio’s template infrastructure.

Close the Windows Explorer instance and go back to Visual Studio. The exported template is ready to be consumed. Create a new Visual Studio project with the File ➤ New ➤ Project command, and scroll down to the bottom of the template list within the Visual C# category. You should see the Basic Command Console template there, as shown in Figure 4-9.

![](bbox=[0.09, 0.51, 0.75, 0.85])

FIGURE 4-9: The template is ready to be consumed.