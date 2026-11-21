
```csharp
namespace ReactiveImpl
{
    using System;

    public enum ControlEvent { Timeout, Message, Command, Exit }

    public enum WaitFor { Timeout, Message }

    public enum Sensor { OK, Error }

    public class Controller
    {
        public const int MessageTimeout = 3000; // msec, plenty of time
        public const int PollingInterval = 3000; // msec

        ControlEvent cevent;
        WaitFor waitFor = WaitFor.Timeout; // enable Reset
        Sensor sensor = Sensor.Error; // enable Reset
        string buffer;
        double previous = Double.MaxValue; // missing value flag

        public System.Windows.Forms.Timer timer =
            new System.Windows.Forms.Timer();

        public void ReceiveEvent(ControlEvent cevent, string buffer)
        {
            bool msgcev = (cevent == ControlEvent.Message);
            Console.WriteLine("?{0}[{1}, {2}, {3}]",
                cevent, msgcev ? " *"+buffer+"*" : "",
                waitFor, sensor == Sensor.OK ? " *"+buffer+"*" : "");
            this.cevent = cevent;
            if (msgcev) this.buffer = buffer; // else ignore buffer arg.
        }

        public void DispatchHandler()
        {
            if (ResetEnabled()) Reset();
            else if (PollEnabled()) Poll();
            else if (CheckMessageEnabled()) CheckMessage();
            else if (ReportLostMessageEnabled()) ReportLostMessage();
            else if (CalibrateEnabled()) Calibrate();
        }

        // to be continued ...
    }
}
```

Figure 3.2. Process controller class with dispatcher and handlers (1).

```cpp
// ... continued
bool ResetEnabled()
{
    return (cevent == ControlEvent.Timeout && waitFor == WaitFor.Timeout
            && sensor == Sensor.Error);
}

void Reset()
{
    Console.WriteLine(" Reset");
    ResetSensor();    // send reset command to sensor
    StartTimer(MessageTimeout); // wait for response from sensor
    waitFor = WaitFor.Message;
}

bool PollEnabled()
{
    return (cevent == ControlEvent.Timeout && waitFor == WaitFor.Timeout
            && sensor == Sensor.OK);
}

void Poll()
{
    Console.WriteLine(" Poll");
    PollSensor();    // send poll command to sensor
    StartTimer(MessageTimeout); // wait for response from sensor
    waitFor = WaitFor.Message;
}

bool CalibrateEnabled()
{
    return (cevent == ControlEvent.Command && waitFor == WaitFor.Timeout
            && sensor == Sensor.OK);
}

void Calibrate()
{
    Console.WriteLine(" Calibrate '{0}'", buffer);
    double data = Double.Parse(buffer);
    // compute with data (not shown)
}

// to be continued ...
```

```csharp
// ... continued

bool CheckMessageEnabled()
{
    return (cevent == ControlEvent.Message && waitFor == WaitFor.Message);
}

void CheckMessage()
{
    double tol = 5.0;
    Console.Write("CheckMessage '{0}'", buffer);
    try
    {
        double data = Double.Parse(buffer);
        if (previous == Double.MaxValue) previous = data; // initialize
        Console.Write("*, compare to '{0}', previous = ", previous);
        if (Math.Abs(data - previous) < tol) {
            previous = data;
            sensor = Sensor.OK;
        }
        else sensor = Sensor.Error; // retain old previous
        Console.WriteLine("*, {0}*", sensor);
    }
    catch {
        sensor = Sensor.Error;
        Console.WriteLine("*, Error*");
    }
    CancelTimer(); // cancel MessageTimeout
    StartTimer(PollingInterval); // wait for next time to poll
    waitFor = WaitFor.Timeout;
}

bool ReportLostMessageEnabled()
{
    return (cevent == ControlEvent.Timeout && waitFor == WaitFor.Message
        && sensor == Sensor.OK);
}

void ReportLostMessage()
{
    Console.WriteLine("ReportLostMessage*");
    // sensor = Sensor.Error; NOT! Doesn't change sensor
    StartTimer(PollingInterval); // wait for next time to poll
    waitFor = WaitFor.Timeout;
}

void PollSensor() { }
void ResetSensor() { }
void CancelTimer() { timer.Enabled = false; }
void StartTimer(int interval) { timer.Interval = interval; timer.Enabled = true; }

}
```

Figure 3.4. Process controller class with dispatcher and handlers (3).

```csharp
namespace ReactiveImpl
{
    using System;
    using System.Drawing;
    using System.Windows.Forms;

    public class Simulator : Form
    {
        Controller c;

        Button btnMessageOK, btnMessageBad, btnCommand, btnExit;

        public Simulator()
        {
            // Controller

            c = new Controller();
            c.timer.Interval = Controller.PollingInterval;
            c.timer.Enabled = true;
            c.timer.Tick += new EventHandler(timer_Tick);

            // Panel

            Text = "Process Controller"; // caption

            btnMessageOK = new Button();
            btnMessageOK.Location = new Point(10, 10);
            btnMessageOK.Size = new Size(200, 50);
            btnMessageOK.Text = "MessageOK";
            btnMessageOK.Click +=
                new EventHandler(btnMessageOK_Click);

            #region Other buttons (code not shown)

            AutoScaleBaseSize = new Size(5, 13);
            ClientSize = new Size(220, 250);

            Controls.Add(btnMessageOK);
            #region Add other buttons (code not shown)
        }

        // to be continued ...
    }
}
```

Figure 3.5. Process control simulator application with events (1).

```csharp
// ... continued

// Handlers

protected void timer_Tick(object sender, EventArgs e)
{
    c.timer.Enabled = false; // Controller must restart timer
    c.ReceiveEvent(ControlEvent.Timeout, null);
    c.DispatchHandler();
}

#region Handlers for other buttons (code not shown)

protected void btnExit_Click(object sender, EventArgs e)
{
    c.ReceiveEvent(ControlEvent.Exit, null);
    Application.Exit();
}

// Run the simulation
public static void Main()
{
    Application.Run(new Simulator());
}
}
}
```

Figure 3.6. Process control simulator application with events (2).

registers our method timer.Tick (Figure 3.6) as a handler for this event. When the timer times out, it raises its Tick event, which causes our handler method timer.Tick to execute. This machinery also ensures that events are delivered to our controller one at a time, so each event is handled before the next is delivered.

In the Controller class, the DispatchHandler method is the dispatcher that selects which handler to run after an event occurs. It contains the core logic of the controller:

```csharp
public void DispatchHandler()
{
    if (ResetEnabled()) Reset();
    else if (PollEnabled()) Poll();
    else if (CheckMessageEnabled()) CheckMessage();
    else if (ReportLostMessageEnabled()) ReportLostMessage();
    else if (CalibrateEnabled()) Calibrate();
}
```

The dispatcher is a collection of if statements. In the first if statement, Reset() is the call to the handler and ResetEnabled() is the guard, a Boolean expression that must be true when the handler is invoked. A handler whose guard is true is said to be enabled. The design logic of the controller described in Section 3.1 is achieved by coding the guards and the bodies of the handlers. For example, here is the guard for the Reset handler:

```csharp
bool ResetEnabled()
{
    return (cevent == ControlEvent.Timeout
        && waitFor == WaitFor.Timeout && sensor == Sensor.Error);
}
```

This guard causes the program to invoke the Reset handler when the time-out event occurs, provided that the control program is waiting for a time-out and the sensor is considered to be erroneous. In contrast, here is the guard for the Poll handler:

```csharp
bool PollEnabled()
{
    return (cevent == ControlEvent.Timeout
        && waitFor == WaitFor.Timeout && sensor == Sensor.OK);
}
```

This guard is similar to the previous guard, but it invokes Poll (instead of Reset) after the time-out event when the sensor is considered to be working correctly. Notice that different handlers might be invoked after the same event, depending on the values of other variables. That is why we must provide a dispatcher, instead of simply associating each handler with an event.

Each handler assigns some of the variables that are tested by the guards. Here Reset assigns waitFor to indicate that the program is now waiting for a message (instead of a time-out).

```csharp
void Reset()
{
    Console.WriteLine(" Reset");
    ResetSensor(); // send reset command to sensor
    StartTimer(MessageTimeout); // wait for response from sensor
    waitFor = WaitFor.Message;
}
```

Also, the call to ResetSensor commands the sensor to reset, which should cause another message event soon. But if no message arrives – if the sensor does not
