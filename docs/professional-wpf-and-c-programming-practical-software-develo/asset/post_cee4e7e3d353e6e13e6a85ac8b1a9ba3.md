
UWP in its current form welcomes many app types, and while that's great news for now, it is a bit of a compromise when it comes to Microsoft's future ambitions for Windows platform.

![](img/f685298421d5753c51fd9d68f58028f7_23_0.png)

Actually, just like Win32 programs, developers are welcome to build native UWP apps in a number of ways, using languages such as C#, JavaScript, XAML, HTML, React Native, and more.

> Note: The links below are provided for further information of UWP XAML definition: https://docs.microsoft.com/en-us/windows/uwp/xaml-platform/xaml-overview

## Chapter 2: WPF Projects

WPF apps can be built as .NET Framework and .NET Cores executables (.exe), libraries (.dll), or a combination of both types of assemblies. Users interact with WPF standalone applications through windows.

### 1. Visual Studio IDE

Visual Studio is the most powerful Universal Windows Platform development environment. It brings unparalleled productivity improvements, a streamlined acquisition experience and enhanced debugging tools for Universal Windows Platform developers.

> > Note: the links below are provided for further information of Visual Studio:
> > https://visualstudio.microsoft.com/vs/

The first step is to create the application infrastructure, which includes an application definition, two pages, and a button.

Here is illustration shows how to create a new WPF app project in Visual C# named HelloWorld:

- Open Visual Studio IDE

![](img/f685298421d5753c51fd9d68f58028f7_24_0.png)

- Select File > New > Project

![](img/f685298421d5753c51fd9d68f58028f7_25_0.png)

- The New Project dialog opens, under the Installed category, expand either the Visual C# node, then select Windows Classic Desktop

![](img/f685298421d5753c51fd9d68f58028f7_25_1.png)

For Universal Windows Platform (UWP) on Windows 10. You can select the list of templates on the left, choose Installed > Visual C# > Windows Universal to see the list of UWP project templates.

![](img/f685298421d5753c51fd9d68f58028f7_26_0.png)

Next, the target version/minimum version dialog appears. The default settings are fine for this tutorial, so select OK to create the project.

![](img/f685298421d5753c51fd9d68f58028f7_26_1.png)

When your new project opens, its files are displayed in the Solution Explorer pane on the right. You may need to choose the Solution Explorer tab instead of the Properties tab to see your files

- Select the WPF App (.NET Framework) template, and enter the name HelloWorld

![](img/f685298421d5753c51fd9d68f58028f7_27_0.png)

- Select Browse button and select path to store project files then OK.

![](img/f685298421d5753c51fd9d68f58028f7_27_1.png)

Click on OK button, when your new project opens, its files are displayed in the Solution Explorer pane on the right. The first window appears as following picture.

![](img/f685298421d5753c51fd9d68f58028f7_28_0.png)

In case of select the UWP app, the new UWP project opens look like.

![](img/f685298421d5753c51fd9d68f58028f7_28_1.png)

Note: Although the Blank App (Universal Window) is a minimal template, it still contains a lot of files. These files are essential to all UWP apps using C#. Every project that you create in Visual Studio contains them.

- Drag the Label control from Toolbox and drop the center of MainWindow, then enter the content is Hello WPF World.

![](img/f685298421d5753c51fd9d68f58028f7_29_0.png)

In case of UWP app, select the TextBlock control from Toolbox and drag and drop the center of MainPage, then enter the content is Hello UWP World.

![](img/f685298421d5753c51fd9d68f58028f7_30_0.png)

## 2. Project Windows

### 2.1. Solution Explorer

After creating the project successfully, at least a default window appears as follows.

![](img/f685298421d5753c51fd9d68f58028f7_30_1.png)

The Solution explorer is a special window in available in the Visual Studio IDE that enables you to manage solutions, projects, and files. In case of many projects, to make default start up project, you can right click on Solution Explorer and select a Project name then select “Set as StartUp Project” as follows.

![](img/f685298421d5753c51fd9d68f58028f7_31_0.png)

It provides a complete view of the files in a project, and it enables you to add or remove files and to organize files into subfolders.

![](img/f685298421d5753c51fd9d68f58028f7_32_0.png)

![](img/f685298421d5753c51fd9d68f58028f7_32_1.png)

### 2.2. Toolbox window

The Toolbox window displays controls that you can add to Visual Studio projects. To open Toolbox, choose Toolbox on the View menu. ... Toolbox displays only those controls that can be used in the current designer. You can search within Toolbox to further filter the items that appear.

![](img/f685298421d5753c51fd9d68f58028f7_32_2.png)

![](img/f685298421d5753c51fd9d68f58028f7_32_3.png)

### 2.3. Properties Window

The Properties window is used to display properties for objects selected in the two main types of windows available in the Visual Studio IDE.

![](img/f685298421d5753c51fd9d68f58028f7_33_0.png)

## 3. WPF Project Components

Visual Studio IDE creates the project and opens the designer for the default WPF application window named MainWindow.xaml and App.xaml.

### 3.1. MainWindow.xaml

XAML should look like example below.

| MainWindow.xaml – XAML Code |
|-----------------------------|

```
<Window
x:Class="HelloWorld.MainWindow"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008" xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:local="clr-namespace:HelloWorld"
mc:Ignorable="d"
Title="MainWindow" Height="350" Width="525">
<Grid>
    <Label x:Name="label" Content="Hello WPF World"
           HorizontalAlignment="Left" Margin="190,169,0,0"
           VerticalAlignment="Top"/>
</Grid>
</Window>
```

Default code-behind MainWindow.xaml.cs file that contains code to handle the events declared in MainWindow.xaml. This file contains a partial class for the window defined in XAML.

### MainWindow.xaml.cs – C# Code

```
using System;
using System.Windows;
namespace HelloWorld
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }
    }
}
```

### 3.2. App.xaml

App.xaml file is the declarative starting point of your application, it works much like for a Window, where the two files are partial classes, working together to allow you to work in both XAML and Code-behind.

> Note: The declaration of StartupUri="MainWindow.xaml" in WPF App.xaml is similar the Main method in Windows Desktop App (Console and Windows Forms Apps)

App.xaml XAML should look like example below.

| App.xaml – XAML Code |
|----------------------|

```
<Application
    x:Class="HelloWorld.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:HelloWorld"
    StartupUri="MainWindow.xaml">
    <Application.Resources>
    </Application.Resources>
</Application>
```

App.xaml.cs extends the Application class, which is a central class in a WPF app as C# code below.

| App.xaml.cs – C# Code |
|-----------------------|

```
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Data;
using System.Linq;
using System.Threading.Tasks;
using System.Windows;
namespace HelloWorld
{
    /// <summary>
    /// Interaction logic for App.xaml
    /// </summary>
    public partial class App : Application
    {
    }
}
```

### 3.3. Resource, Content, and Data Files

WPF extends the core support in the Microsoft .NET Framework for embedded resources with support for three kinds of non-executable data files: resource, content, and data.

You can see non-executable data files in next projects such as Image and SQL Server Service-Based Database or SQL Server Expression LocalDB.

## 4. UWP Project Components

Visual Studio IDE creates the project and opens the designer for the default UWP application page named MainPage.xaml and App.xaml.

### 4.1. Project Components

Default UWP project components are different logic with WPF project, as shown here.
