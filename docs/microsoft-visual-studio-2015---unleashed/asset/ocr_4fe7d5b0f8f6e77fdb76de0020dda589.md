![](bbox=[0.123, 0.071, 0.876, 0.382])

FIGURE 4.14 Setting properties using the Project Designer.

In general, you use project properties to control the following:

+   - General project attributes such as the assembly name and project type
+   - The way the project is built/compiled
+   - Debugger configuration for the project
+   - Resources used by the project
+   - Signing and security settings

# Note

The Project Designer is easily accessed from the Solution Explorer pane. For C# projects, you can double-click the Properties item under the project. Visual Basic projects have a My Project item that does the same thing. And, of course, you can always right-click the project name and then select Properties from the pop-up menu.

Let's examine some of the more common project property pages and discuss briefly the options that can be set on each.

# Application

The Application property page allows you to set the assembly name, root/default namespace, application/output type, and startup object. For Windows Forms applications, authentication modes and visual styles are also controlled via this property page. Note that the options available in this dialog depend on the project type and the chosen language:

+   - Assembly Name—This is the filename of the assembly that the project is compiled into. Typically, it defaults to the project name. The extension used is determined by the output type of the project.