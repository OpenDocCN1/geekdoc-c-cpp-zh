

![](img/855329d412afe94041d9d66af91073f1_299_0.png)

## FIGURE 5-1

For the purpose of this chapter you can create a .NET 4 application called ProVB_XAML. This application could also be created as a .NET 3.0 or .NET 3.5 application. However, changing the compatibility level also impacts the availability of other .NET libraries which the application can reference. For example you wouldn't be able to reference the Entity Framework or LINQ libraries if you were maintaining .NET 3.0 compatibility. Additionally, note that the list of available templates for WPF disappears if you choose to target a .NET 2.0 baseline.

Similar to other project templates, Visual Studio opens in the main window you've declared; but unlike Windows Forms, this isn't just a design surface. The first thing to notice is that there isn't a line of VB code in this project, just a few XAML snippets. As shown in Figure 5-2, the default application does not look entirely different from that of a Windows Form, except when it comes to the design surface. In Windows Forms, the design surface generates code that is placed in the *.designer.vb file. The generated file *.designer.vb is a partial class definition that Visual Studio uses to hold the definition of each control you place onto the form, as well as the form itself.

![](img/855329d412afe94041d9d66af91073f1_299_1.png)

## FIGURE 5-2

However, with WPF and XAML, that partial class definition is instead a collection of XML declarations that define your window and its behavior. More important, although parts may be generated, that XAML file isn't considered generated code; instead, it is an editable source file, defining your window and as such is displayed in parallel with the window it defines. You'll find that as you work with your design surface, Visual Studio 2010 automatically updates the XAML file; similarly, when you edit the XAML file, Visual Studio 2010 automatically updates the design surface.

The design shown in Figure 5-2 has several features specific to WPF. The first you'll find in the upper left-hand corner. That scrollbar enables you to zoom in on a specific portion of your interface. For example, you can choose to limit your view to just a portion of the overall window by zooming in for a closer look at how elements are aligned. Alternatively, you can zoom out to view the entire window, even when the window is larger than the design area available on your screen.

The second item to note about the display relates to the relationship between the currently top design surface in the display and the XAML tab located below. In between these two tabs, in the middle of the screen, is a pair of up and down arrows. These arrows aren't there to indicate that these two surfaces are related, but rather to swap the location of each of these two surfaces so that the code is on the top and the window is below it. Thus, if you are working with the XAML and directly making changes to it, you can shift that to the top of the display and reduce the graphical display.

However, having the code located above or below your design surface may not be your preferred display. That's where the three little icons located on the tab bar come in. The first two are a vertical line and a horizontal line, respectively. These buttons indicate that you can choose to place the XAML code and the design surface in a side-by-side display mode or in a top-bottom design mode, respectively. The third button, which shows double down arrows, enables you to collapse the combined display so that the tabs are along the bottom or the right side of the design display. Thus, if you prefer to maximize the available display surface, you can create a display similar to what you have when editing ASP.NET Web pages.

Of course, you are probably wondering about the XAML that is shown in Figure 5-2 and that defines your main window. This is one of two XAML files that are generated with your project. This XAML file has a top-level node named “Window” that tells the compiler that it defines a window. The top-level node ties this window to the class MainWindow, which matches the default filename, as shown in the following:

```
<Window x:Class="ProVB_WPF.MainWindow"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
Title="MainWindow" Height="350" Width="525">
<Grid>
</Grid>
</Window>
```

Code snippet from MainWindow

Because the XML namespace declarations are shared between this file and the second XAML file, let's jump to the remaining attributes of the window. By default, the window is given a title that matches the class name, as in Windows Forms, and the default size is a height of 350 and a width of 525. In addition to these attributes, the Window node that declares the actual main window contains a single control, a grid. The grid is the default control in the window because it provides developers with the most consistent design experience from Windows Forms.

Next, let's review the second XAML file, application.xaml. This file contains the application definition. Like your Visual Basic Windows Forms code, the Application object represents the application to the CLR. It is this object that represents the base reference for things such as garbage collection, and it is registered as the primary process. Because the Application object is implemented as an object in the System.Windows namespace, it supports properties, methods, and events just like any other class. The contents of Application.xaml are shown in the following example:

```
<Application x:Class="Application"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:r="clr-namespace:MainWindow.xaml">
    <Application.Resources>
    </Application.Resources>
</Application>
```

Code snippet from Application

This file is a good place to take a moment to discuss the basics of XAML. As you can see, this file starts with a reference to an x:Class declaration as an attribute of the Application node. The x: represents an alias similar to what you find in Visual Basic, where the x: indicates that Class is defined in the schema http://schemas.microsoft.com/winfx/2006/xaml. The XAML schema. You'll notice there is a second declaration for http://schemas.microsoft.com/winfx/2006/xaml/presentation. This second declaration is the one that references the actual WPF libraries. The last item in the attributes of the Application node is a StartupUri. This property tells the compiler that when this application is started, the first step is to open the file MainWindow.xaml in order to find the definition of the window to be displayed.

Similar to a traditional Windows Forms application, the application doesn't actually define a window; instead, it defines the application context, and then it calls another class to create the window. However, this file is a great place to add XAML resources that will apply across your application. The term Resources refers to low with XAML it is possible to declare the attributes of an object with XAML. For example the color, shape, and behavior (in terms of hover over, mouse down, etc.) of a control.

Placing these XAML declarations in the Application.Resources section of the application definition is a natural way to share them across all controls of that type in your application; but the details of shared resources are covered in Chapter 18.

## XAML SYNTAX

The ProVB_XAML example doesn't have much purpose yet, but it makes it easier to keep the discussion of XAML in context. The next step is to take a more detailed look at just what XAML is and how it relates to WPF. XAML is a markup-based protocol. Similar to SOAP and several other XML-based formats, the XAML specification describes a potentially open standard for describing user interface elements.

Regardless of whether XAML ever actually becomes an open standard, Microsoft has implemented WPF using a minimum of two XAML namespaces. As noted in regard to the Application.xaml file, one namespace is focused on the definition of XAML, and the second is focused on WPF's custom classes. Returning to the ProVB_XAML Application.xaml file, the following namespace declaration is included:

```
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
```

The preceding line is similar to an Imports statement for XML in that it indicates a set of nodes and keywords that will be used within the associated XAML file. In this case, the xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" namespace contains the definition of WPF—not the definition of XAML keywords, but rather the definition of WPF. The classes contained in the presentation namespace are the .NET implementation of WPF.

To start working with commands and controls that are part of the .NET implementation of WPF, a second namespace reference is used:

```
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
```

This second reference is used in all XAML files to declare the actual XAML language standard. By convention, it is aliased as x:. For those of you who may not have done much XML development, this

