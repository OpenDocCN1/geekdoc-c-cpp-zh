System.ServiceModel and a configuration file containing the binding information and the endpoint address to the service.

From the data contract the class RoomReservation is generated as a partial class. This class contains all [DataMember] elements of the contract. The class RoomServiceClient is the proxy for the client that contains methods that are defined by the operation contracts. Using this client, you can send a room reservation to the running service.

In the code file RoomReservation/RoomReservationClient/MainWindow.xaml.cs, the OnReserveRoom method is invoked with the Click event of the button. The ReserveRoomAsync is invoked with the service proxy. The reservation variable receives the data from the UI via data binding.

```
public partial class MainWindow : Window
{
    private RoomReservation reservation;
    public MainWindow()
    {
        InitializeComponent();
        reservation = new RoomReservation
        {
            StartTime = DateTime.Now, EndTime = DateTime.Now.AddHours(1);
            this.DataContext = reservation;
        }
    }
    private async void OnReserveRoom(object sender, RoutedEventArgs e)
    {
        var client = new RoomServiceClient();
        bool reserved = await client.ReserveRoomAsync(reservation);
        client.Close();
        if (reserved)
        {
            MessageBox.Show("reservation ok");
        }
    }
}
```

By running both the service and the client, the database is created, and you can add room reservations to the database. With the settings of the RoomReservation solution, you can configure multiple startup projects, which should be RoomReservationClient and RoomReservationHost in this case.

# Diagnostics

When running a client and service application, it can be helpful to know what's happening behind the scenes. For this, WCF makes use of a trace source that just needs to be configured. You can configure tracing using the Service Configuration Editor, selecting Diagnostics, and enabling Tracing and Message Logging. Setting the trace level of the trace sources to Verbose produces detailed information. This configuration change adds trace sources and listeners to the application configuration file as shown here:

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <connectionStrings>
        <add
            name="RoomReservation" providerName="System.Data.SqlClient"
            connectionString="Server=(localdb)\v11.0;Database=RoomReservation;
            Trusted_Connection=true;Integrated Security=True;
            MultipleActiveResultSets=True" />
    </connectionStrings>
    <system.diagnostics>
        <sources>
            <source name="System.ServiceModel.MessageLogging*"
                switchValue="Verbose,ActivityTracing">
                <listeners>

```