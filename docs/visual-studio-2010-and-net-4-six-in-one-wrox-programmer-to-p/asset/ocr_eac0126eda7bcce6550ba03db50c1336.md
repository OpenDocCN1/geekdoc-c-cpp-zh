All the items you see in the middle pane of the New Project dialog are templates that cover an entire project, including the project file (with the properties set up), all source files (including resources, content files, associated document files, and so on), and the references used by the project.

The project files templates also contain some other metadata that is used by the IDE to display information about the template. For example, a short description of the project is shown on the right pane of the dialog. Data also includes information to categorize templates on the UI. Templates also can influence the behavior of the New Project dialog — for example, they can disable the Browse button.

When you create a project instance from the selected project template, the template system copies all the files from the template to a specified location. Two important mechanisms are provided in addition to the copy operation:

+   - The template system can replace strings in the filenames and in the content of the files. For example, the project name can replace the project filename, and also the default namespace specifications in the source code files.
+   - A wizard can be started that collects some more information about the project and uses this information when generating project artifacts.

Let's say that you create a new WPF application with the name of MyWpfApp. Figure 4-3 shows the template system that enables you to start with the project.

The project template contains all the files shown in Figure 4-3. As you see, the project filename has been changed to MyWpfApp. If you open the App.xaml.cs file, you would see that the root namespace has also been renamed to MyWpfApp.

![](bbox=[0.66, 0.31, 0.93, 0.61])

FIGURE 4-3: The new project in Solution Explorer

# Item Templates

When you create your project based on a specific template, you often add new items to this project, and you would like to start with a well-defined item skeleton instead of an empty code file. This is where the item templates come into the picture.

During your everyday activities, you generally work with a few stereotypes of project items such as forms, entity classes, service and controller types, database scripts, and so on. Visual Studio provides a great number of item templates you can add to your project with the Add New Item dialog. Figure 4-4 shows the items you can choose when working with a WPF application.