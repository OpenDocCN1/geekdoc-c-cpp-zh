
Packages to your projects has evolved into two separate workflows. The most conveniently accessible workflow involves using a graphical interface integrated into Visual Studio 2017. In the Solution Explorer, right-click on the project to which you are adding the package and select Manage NuGet Packages from the context menu. This displays the page shown in Figure 2-16.

![](img/4b094f2fedf2a850ca45ab75a3c83389_91_0.png)

### FIGURE 2-16

The purpose of the dialog is to allow you to search for the desired package. Across the top of the page are a number of controls that impact the details of the packages that are returned. The drop-down on the top right, labeled Package Source, is used to select the NuGet repository that will be searched. You can filter the packages based on whether you have already installed them previously, whether there is an updated one available, or whether you want to include any prerelease versions (for example, versions that are in beta) in the list. Finally, the text box at the top is used to specify the package that you are looking for. In Figure 2-16, all the packages that contain the word angular in the title or description are being shown.

Once you have identified the desired package, click on it in the left side of the page to display specific details on the right side. To install the package, click on the Install button. By default, this will install the most recent release. If the package you select has a number of different versions available, you can choose a specific version from the Version drop-down box.

When you click the Install button for a product, you will be shown a list of the files that will be added or updated to your project if you proceed. It appears in a dialog similar to the one found in Figure 2-17. Clicking OK will continue with the installation, whereas clicking Cancel will abort the installation.

![](img/4b094f2fedf2a850ca45ab75a3c83389_92_0.png)

### FIGURE 2-17

The Dependency Behavior drop-down in Figure 2-16 controls whether and which dependencies are loaded. In Figure 2-17, there are nine dependencies that need to be installed, as well as two updates. To understand the basics of dependency behavior, consider that one of the updates is jQuery 2.1.1. This is the minimum version of jQuery that the installed component requires. This installation will use this version because the Lowest dependency behavior was selected. Other options include Highest (which would take the highest major version), Highest Minor (which would take the highest major and minor version), and Highest Patch (which takes even the patches associated with the most recent version). You can also simply ignore the dependencies.

There is an option used to handle file conflicts. The choices are to prompt you when there are different versions of the same file being installed, to automatically overwrite the existing file with the new file, and to automatically ignore any files that already exist.

The second option you have to install NuGet packages involves going through a command window. To launch the window, which is shown in Figure 2-18, select the Tools . NuGet Package Manager . Package Manager Console menu option.

![](img/4b094f2fedf2a850ca45ab75a3c83389_93_0.png)

### FIGURE 2-18

As soon as the command window is ready, you can enter the specific NuGet commands that are required to install the desired package. In Figure 2-18, version 1.6.1 of the angularjs package is being installed. You can easily install, update, or uninstall any package that you desire through the command line, although the details of the various commands are beyond the scope of the book.

## THE TOOLBOX

One of the major advantages over many other IDEs that Microsoft has offered developers is true drag-and-drop placement of elements during the design of both web and rich client applications. These elements are available in the Toolbox (Ctrl+Alt+X), a tool window accessible via the View menu.

The Toolbox window contains all the available components for the currently active document being shown in the main workspace. These can be visual components, such as buttons and textboxes; invisible, service-oriented objects, such as timers and system event logs; or even designer elements, such as class and interface objects used in the Class Designer view.

> NOTE
> An interesting feature of the Toolbox is that you can copy snippets of code into the Toolbox by simply selecting a region and dragging it onto the Toolbox. You can rename and reorder your code snippets, making it useful for presentations or storing chunks of code you use frequently.

Visual Studio 2017 presents the available components in groups rather than as one big mess of controls. This default grouping enables you to more easily locate the controls you need — for example, data-related components are in their own Data group.

By default, groups are presented in List view (see the left side of Figure 2-19). Each component is represented by its own icon and the name of the component. If you prefer to guess what some of the more obscure components are, you can also display the components as a set of icons, as shown with the All WPF Controls group on the right side of Figure 2-19. You can change the view of each control group individually — right-click anywhere within the group area and toggle the List View option in the context menu.

![](img/4b094f2fedf2a850ca45ab75a3c83389_95_0.png)

### FIGURE 2-19

Regardless of how the components are presented, the way they are used in a program is usually the same: Click and drag the desired component onto the design surface of the active document, or double-click the component’s entry for Visual Studio to automatically add an instance. Visual components, such as buttons and textboxes, appear in the design area where they can be repositioned, resized, and otherwise adjusted via the property grid. Nonvisual components, such as the Timer control, appear as icons with associated labels in a nonvisual area below the design area, as shown in Figure 2-20.

![](img/4b094f2fedf2a850ca45ab75a3c83389_96_0.png)

### FIGURE 2-20

At the top-left side of Figure 2-19 is a group called Reference Library Controls with a single component, MyControl. Reference_Library is actually the name of a class library that is defined in the same solution, and it contains the MyControl control. When you start to build your own components or controls, instead of your having to manually create a new tab or go through the process of adding each item to the Toolbox, Visual Studio 2017 automatically interrogates all the projects in your solution. If any components or controls are identified (essentially any class that implements System.ComponentModel.IComponent or System.Windows.FrameworkElement for WPF and Silverlight), a new tab is created for that project and the appropriate items are added with a default icon and class name (in this case MyControl), as you can see on the left in Figure 2-19. For components, this is the same icon that appears in the nonvisual part of the design area when you use the component.

> NOTE
> Visual Studio 2017 interrogates all projects in your solution, both at startup and after build activities. This can take a significant amount of time if you have a large number of projects. If this is the case, you should consider disabling this feature by setting the AutoToolboxPopulate property to false under the Windows Forms Designer node of the Options dialog (Tools . Options).

To customize how your items appear in the Toolbox, you need to add a 16 × 16 pixel bitmap to the same project as your component or control. Then, select the newly added bitmap from within the Solution Explorer and navigate to the Properties window. Make sure the Build property on the bitmap is set to Embedded Resource. Finally, mark your control class with the ToolboxBitmap attribute:

```
<ToolboxBitmap(GetType(MyControl), "MyControlIcon.bmp")>
Public Class MyControl
```

### C#

```
[ToolboxBitmap(typeof(MyControl), "MyControlIcon.bmp")]
public class MyControl
```

This attribute uses the type reference for MyControl to locate the appropriate assembly from which to extract the MyControlIcon.bmp embedded resource. Other overloads of this attribute can use a file path as the only argument. In this case you don't even need to add the bitmap to your project. Unfortunately, you can't customize the way the automatically generated items appear in the Toolbox. However, if you manually add an item to the Toolbox and select your components (as opposed to allowing Visual Studio to auto-populate it), you'll see your custom icon. And your custom icon will appear in the nonvisual space on the designer, regardless of how it was added to the Toolbox.

## Arranging Components

Having Toolbox items in alphabetical order is a good default because it enables you to locate items that are unfamiliar. However, if you're using only a handful of components and are frustrated by having to continuously scroll up and down, you can create your own groups of controls and move existing object types around.
