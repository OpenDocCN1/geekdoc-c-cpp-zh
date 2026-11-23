
```csharp
serviceTypeName += "Win32 Shared Process";
            break;
        default:
            serviceTypeName += "unknown type " + type.ToString();
            break;
        }
        return serviceTypeName;
    }
}
```

```csharp
public string ServiceStatusName
    {
        get
        {
            switch (controller.Status)
            {
                case ServiceControllerStatus.ContinuePending:
                    return "Continue Pending";
                case ServiceControllerStatus.Paused:
                    return "Paused";
                case ServiceControllerStatus.PausePending:
                    return "Pause Pending";
                case ServiceControllerStatus.StartPending:
                    return "Start Pending";
                case ServiceControllerStatus.Running:
                    return "Running";
                case ServiceControllerStatus.Stopped:
                    return "Stopped";
                case ServiceControllerStatus.StopPending:
                    return "Stop Pending";
                default:
                    return "Unknown status";
            }
        }
    }
```

```csharp
public string DisplayName
    {
        get { return controller.DisplayName; }
    }
```

```csharp
public string ServiceName
    {
        get { return controller.ServiceName; }
    }
```

The ServiceControllerInfo class has some more properties to enable the Start, Stop, Pause, and Continue buttons: EnableStart, EnableStop, EnablePause, and EnableContinue. These properties return a Boolean value according to the current status of the service:

```csharp
public bool EnableStart
    {
        get
        {
            return controller.Status == ServiceControllerStatus.Stopped;
        }
    }
    public bool EnableStop
    {
        get
        {
            return controller.Status == ServiceControllerStatus.Running;
        }
    }

public bool EnablePause
{
    get
    {
        return controller.Status == ServiceControllerStatus.Running &&
               controller.CanPauseAndContinue;
    }
}

public bool EnableContinue
{
    get
    {
        return controller.Status == ServiceControllerStatus.Paused;
    }
}
```

In the ServiceControlWindow class, the method RefreshServiceList() gets all the services using ServiceController.GetServices() for display in the list box. The GetServices() method returns an array of ServiceController instances representing all Windows Services installed on the operating system. The ServiceController class also has the static method GetDevices() that returns ServiceController array representing all device drivers. The returned array is sorted with the help of the generic Array.Sort() method. The sort is done by the DisplayName as defined with the Lambda expression that is passed to the Array.Sort<T>() method. All the ServiceController instances are converted to the type ServiceControllerInfo. Here, a Lambda expression is passed that invokes the ServiceControllerInfo constructor for every ServiceController object. Last, the ServiceControllerInfo array is assigned to the DataContext property of the window for data binding:

```csharp
protected void RefreshServiceList()
{
    ServiceController[] services = ServiceController.GetServices();
    Array.Sort(services, (a1, a2) =>
        a1.DisplayName.CompareTo(a2.DisplayName));

    this.DataContext =
        Array.ConvertAll(services, controller =>
            new ServiceControllerInfo(controller));
}
```

code snippet ServiceControl/ServiceControlWindow.xaml.cs

The method RefreshServiceList() to get all the services in the list box is called within the constructor of the class ServiceControlWindow. The constructor also defines the event handler for the Click event of the buttons:

```csharp
public ServiceControlWindow()
{
    InitializeComponent();
    RefreshServiceList();
}
```

Now, you can define the XAML code to bind the information to the controls.

First, a DataTemplate is defined for the information that is shown inside the ListBox. The ListBox will contain a Label where the Content is bound to the DisplayName property of the data source. As you bind an array of ServiceControllerInfo objects, the property DisplayName is defined with the ServiceControllerInfo class:

```xml
<Window.Resources>
    <DataTemplate x:Key="listTemplate">
        <Label Content="{Binding Path=DisplayName}"/>
    </DataTemplate>
</Window.Resources>
```

code snippet ServiceControl/ServiceControl/Window.xaml

The ListBox that is placed in the left side of the Window sets the ItemsSource property to {Binding}. This way, the data that is shown in the list is received from the DataContext property that was set in the RefreshServiceList() method. The ItemTemplate property references the resource ListTemplate that is defined with the dataTemplate shown earlier. The property IsSynchronizedWithCurrentItem is set to True so that the TextBox and button controls that are inside the same Window are bound to the current item that is selected with the ListBox:

```xml
<ListBox Grid.Row="0" Grid.Column="0" HorizontalAlignment="Left"
    Name="listBoxServices" VerticalAlignment="Top"
    ItemsSource="{Binding}"
    ItemTemplate="{StaticResource listTemplate}"
    IsSynchronizedWithCurrentItem="True" />
```

With the ListBox controls, the text property is bound to the corresponding property of the ServiceControllerInfo instance. Whether the Button controls are enabled or disabled is also defined from the data binding by binding the IsEnabled property to the corresponding properties of the ServiceControllerInfo instance that return a Boolean value:

```xml
<TextBlock Grid.Row="0" Grid.ColumnSpan="2" Name="textDisplayName"
    Text="{Binding Path=DisplayName, Mode=OneTime}" />
<TextBlock Grid.Row="1" Grid.ColumnSpan="2" Name="textStatus"
    Text="{Binding Path=Status, Mode=OneTime}" />
<TextBlock Grid.Row="2" Grid.ColumnSpan="2" Name="textType"
    Text="{Binding Path=ServiceStatusName, Mode=OneTime}" />
<TextBlock Grid.Row="3" Grid.ColumnSpan="2" Name="textDisplayName"
    Text="{Binding Path=ServiceTypeName, Mode=OneTime}" />
<TextBlock Grid.Row="4" Grid.ColumnSpan="2" Name="textMachineName"
    Text="{Binding Path=MachineName, Mode=OneTime}" />
<Button Grid.Row="4" Grid.Column="0" Name="buttonStart" Content="Start"
    IsEnabled="{Binding Path=CanStart, Mode=OneTime}"
    Click="OnServiceCommand" />
<Button Grid.Row="4" Grid.Column="1" Name="buttonStop" Content="Stop"
    IsEnabled="{Binding Path=CanStop, Mode=OneTime}"
    Click="OnServiceCommand" />
<Button Grid.Row="4" Grid.Column="2" Name="buttonPause" Content="Pause"
    IsEnabled="{Binding Path=CanPauseAndContinue, Mode=OneTime}"
    Click="OnServiceCommand" />
<Button Grid.Row="5" Grid.Column="1" Name="buttonContinue"
    Content="Continue" IsEnabled="{Binding Path=CanPauseAndContinue, Mode=OneTime}"
    Click="OnServiceCommand" />
<Button Grid.Row="6" Grid.Column="0" Name="buttonRefresh"
    Content="Refresh" Click="OnRefresh" />
<Button Grid.Row="6" Grid.Column="1" Name="buttonExit"
    Content="Exit" Click="OnExit" />
```

## Controlling the Service

With the ServiceController class, you can also send control requests to the service. The following table explains the methods that can be applied.

| METHOD | DESCRIPTION |
|---|---|
| Start() | Start() tells the SCM that the service should be started. In the example service program, OnStart() is called. |
| Stop() | Stop() calls OnStop() in the example service program with the help of the SCM if the property CanStop is true in the service class. |
| Pause() | Pause() calls OnPause() if the property CanPauseAndContinue is true. |
| Continue() | Continue() calls OnContinue() if the property CanPauseAndContinue is true. |
| ExecuteCommand() | With ExecuteCommand(), it is possible to send a custom command to the service. |

The following code controls the services. Because the code for starting, stopping, suspending, and pausing is similar, only one handler is used for the four buttons:

```csharp
protected void OnServiceCommand(object sender, RoutedEventArgs e)
{
    Cursor oldCursor = this.Cursor;
    try
    {
        this.Cursor = Cursors.Wait;
        ServiceControllerInfo si =
            (ServiceControllerInfo)listBoxServices.SelectedItem;
        if (sender == this.buttonStart)
        {
            si.Controller.Start();
            si.Controller.WaitForStatus(ServiceControllerStatus.Running,
                TimeSpan.FromSeconds(10));
        }
        else if (sender == this.buttonStop)
        {
            si.Controller.Stop();
            si.Controller.WaitForStatus(ServiceControllerStatus.Stopped,
                TimeSpan.FromSeconds(10));
        }
        else if (sender == this.buttonPause)
        {
            si.Controller.Pause();
            si.Controller.WaitForStatus(ServiceControllerStatus.Paused,
                TimeSpan.FromSeconds(10));
        }
        else if (sender == this.buttonContinue)
        {
            si.Controller.Continue();
            si.Controller.WaitForStatus(ServiceControllerStatus.Running,
                TimeSpan.FromSeconds(10));
        }
        int index = listBoxServices.SelectedIndex;
        RefreshServiceList();
        listBoxServices.SelectedIndex = index;
    }
    catch (System.ServiceProcess.TimeoutException ex)
```
