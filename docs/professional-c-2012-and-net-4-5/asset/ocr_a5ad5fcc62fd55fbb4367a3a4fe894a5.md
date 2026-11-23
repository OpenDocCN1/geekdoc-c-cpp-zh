```
get
{
    return controller.Status == ServiceControllerStatus.Running;
}
```

```
public bool EnablePause
{
    get
    {
        return controller.Status == ServiceControllerStatus.Running &&
            controller.CanPauseAndContinue;
    }
}
```

```
public bool EnableContinue
{
    get
    {
        return controller.Status == ServiceControllerStatus.Paused;
    }
}
```

In the ServiceControlWindow class, the method RefreshServiceList gets all the services using
ServiceController.GetServices for display in the list box. The GetServices method returns an array
of ServiceController instances representing all Windows Services installed on the operating system.
The ServiceController class also has the static method GetDevices that returns a ServiceController
array representing all device drivers. The returned array is sorted with the help of the extension
method OrderBy. The sort is done by the DisplayName as defined with the Lambda expression that
is passed to the OrderBy method. Using Select, the ServiceController instances are converted to
the type ServiceControllerInfo. In the following, a Lambda expression is passed to Select that invokes
the ServiceControllerInfo constructor for every ServiceController object. Last, the result that
is assigned to the DataContext property of the window for data binding (code file ServiceControl/
ServiceControl/ServiceControlWindow.xaml.cs):

```
protected void RefreshServiceList()
{
    this.DataContext = ServiceController.GetServices().
        OrderBy(sc => sc.DisplayName).
        Select(sc => new ServiceControllerInfo(sc));
}
```

The method RefreshServiceList, to get all the services in the list box, is called within the constructor of
the class ServiceControlWindow. The constructor also defines the event handler for the Click event of the
buttons:

```
public ServiceControlWindow()
{
    InitializeComponent();
    RefreshServiceList();
}
```

Now, you can define the XAML code to bind the information to the controls. First, a DataTemplate
is defined for the information that is shown inside the ListBox. The ListBox will contain a Label in
which the Content is bound to the DisplayName property of the data source. As you bind an array of