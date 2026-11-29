So, what is XAML code? If you are familiar with XML, you can immediately see that XAML is basically XML. As a first approach, you can think of XAML as a way of serializing CLR object trees to XML. XAML has some additional syntax that helps with data binding, and other UI-related tasks.

Just like in the case of HTML, in Silverlight applications, XAML is mostly used to describe the UI of an application. Let’s examine the contents of the MainPage.xaml file shown in Listing 8-1.

```
LISTING 8-1: MainPage.xaml

<UserControl x:Class="HelloWorld.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">

    <Grid x:Name="LayoutRoot" Background="White">

    </Grid>
</UserControl>
```

As with any XML file, you have one root element. In this case, this is a UserControl, with the type name and namespace HelloWorld.MainPage. There are a couple of XML namespaces also defined, including xmlns:d. This is a designer namespace, used by tools like Expression Blend and Visual Studio for specifying design-time properties such as the d:DesignHeight and d:DesignWidth properties of the UserControl. These properties do not play any role while running the application, but give a design-time width and height for the UserControl to use in the visual designer.

Within the UserControl, MainPage.xaml has a Grid. The Grid is a layout control. Its task is to arrange and display its children in rows and columns. The Grid has the name LayoutRoot, and has a white background color.

Change the XAML by inserting a TextBlock control in the Grid. The MainPage.XAML should now read as shown in Listing 8-2.

```
LISTING 8-2: MainPage.xaml, with a Hello World TextBlock

<UserControl x:Class="HelloWorld.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
```