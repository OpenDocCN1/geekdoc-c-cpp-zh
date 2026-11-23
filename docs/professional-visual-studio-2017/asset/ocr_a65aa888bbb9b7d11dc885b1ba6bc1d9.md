parallel to the Windows Forms equivalent. The exception is the WPF Browser Application, which generates an XBAP file that uses the browser as the container for your rich client application (in much the same way as Silverlight does, except an XBAP application targets the full .NET Framework, which must be installed on the client machine). For this example you create a project using the WPF Application template, but most of the features of Visual Studio 2017 discussed herein apply equally to the other project types. The project structure generated should look similar to Figure 14-2.

![](bbox=[0.112, 0.295, 0.885, 0.67])

# FIGURE 14-2

Here, you can see that the project structure consists of App.xaml and MainWindow.xaml, each with a corresponding code-behind file (.cs or .vb), which you can view if you expand out the relevant project items. At this stage the App.xaml contains an Application XAML element, which has a StartupUri attribute used to define which XAML file will be your initial XAML file to load (by default MainWindow.xaml). For those familiar with Windows Forms, this is the equivalent of the startup form. So if you were to change the name of MainWindow.xaml