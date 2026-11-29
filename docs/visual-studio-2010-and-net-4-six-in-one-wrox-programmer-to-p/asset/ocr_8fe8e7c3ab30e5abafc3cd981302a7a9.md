# # WINDOWS PRESENTATION FOUNDATION

While Silverlight is a trimmed down, smaller version of WPF and the .NET Framework, WPF aims to be complete. In Silverlight, there is usually only one way to do things; WPF offers several different approaches to the same problem.

The helloWorld application in WPF looks very similar to the Silverlight version at the beginning of this chapter. Listing 8-19 shows the XAML for the WPF version:

```
**LISTING 8-19: MainWindow.xaml**

```xml
<Window x:Class="WpfHelloWorld.MainWindow*"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
    <Grid>
        <TextBlock Text="Hello, World!" HorizontalAlignment="Center"
            VerticalAlignment="Center" />
    </Grid>
</Window>
```

Code file [MainWindow.xaml] available for download at Wrox.com
```

The grid control and its TextBlock content are exactly the same as in the Silverlight version. Even the XAML namespaces are the same. The only difference is with the root element; with WPF, it is Window.

The other key difference occurs when running the application. Instead of a browser and a plug-in, you get a full desktop application, as shown in Figure 8-37.

WPF applications can also run within the browser. This is called XBAP deployment. However, running a WPF application in the browser requires the entire .NET Framework to be installed on the user's computer, and, thus, only works in Windows (while Silverlight works on other platforms, and only needs the Silverlight plug-in).

To create an XBAP application, you must choose WPF Browser Application in the New Project dialog of Visual Studio 2010, as shown in Figure 8-38.

![](bbox=[0.54, 0.5, 0.93, 0.7])

FIGURE 8-37: The WPFHelloWorld application