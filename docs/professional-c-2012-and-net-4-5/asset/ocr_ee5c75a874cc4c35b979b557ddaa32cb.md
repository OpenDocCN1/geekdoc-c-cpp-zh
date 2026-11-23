```
// use culture of thread
CultureInfo ci = Thread.CurrentThread.CurrentCulture;
Console.WriteLine("{0}: (1)', ci.ToString(), d.ToString("D");

ci = new CultureInfo("es-ES");
Thread.CurrentThread.CurrentCulture = ci;
Console.WriteLine("{0}: (1)', ci.ToString(), d.ToString("D");
```

The output of this example program shows ToLongDateString with the current culture of the thread, a French version where a CultureInfo instance is passed to the ToString method, and a Spanish version where the currentCulture property of the thread is changed to es-ES:

Tuesday, June 12, 2012
mardi 12 juin 2012
en-US: Tuesday, June 12, 2012
es-ES: martes, 12 de junio de 2012

# Cultures in Action

To see all cultures in action, you can use a sample Windows Presentation Foundation (WPF) application that lists all cultures and demonstrates different characteristics of culture properties. Figure 28-5 shows the user interface of the application in the Visual Studio 2012 WPF Designer.

![](bbox=[0.152, 0.439, 0.725, 0.731])

FIGURE 28-5

During initialization of the application, all available cultures are added to the TreeView control that is placed on the left side of the application. This initialization happens in the method SetupCultures, which is called in the constructor of the CultureDemoWindow class CultureDemoWindow (code file CultureDemo/MainWindow.xaml.cs):

```
public partial class CultureDemoWindow()
{
    InitializeComponent();
    SetupCultures();
}
```