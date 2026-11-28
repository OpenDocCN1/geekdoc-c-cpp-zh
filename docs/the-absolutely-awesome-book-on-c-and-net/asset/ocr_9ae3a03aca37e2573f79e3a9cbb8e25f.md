By default, event handlers will be invoked on a thread pool thread, therefore the code must be thread-safe just like in the case of the System.Threading.Timer class. However, by setting the SynchronizingObject property to an instance of a class implementing the ISynchronizeInvoke interface (e.g. a Windows Forms form), the event handler calls can be invoked on a specific thread. Although this feature allows the System.Timers.Timer event handlers to safely interact with UI components, there are classes better suited to do that in the .NET framework.

The Timer class in the System.Windows.Forms namespace is specifically designed for use in Windows Forms applications. The event handlers for its Tick event will always be invoked on the UI thread.

When following the Windows Forms coding practices, the Timer component should be added to a host form using the designer. Its properties will also be set there. The graphical user interface of the designer hides the code generated to match the configured settings. If you're curious, you can find this code in the file named <FormName>.Designer.cs. It will be similar to the following:

```
this.timer = new System.Windows.Forms.Timer(this.components);
this.timer.Enabled = true;
this.timer.Interval = 50;
this.timer.Tick += new System.EventHandler(this.timer_Tick);
```

The event handler code will still need to be written manually in the <FormName>.cs file. A double-click on the component in the designer will add an empty event handler to it, similar to the following:

```
private void timer_Tick(object sender, EventArgs e)
{
    // code to execute
}
```

The public interface of this Timer class is very similar to the one in the System.Timers namespace. However, its event has a different name and signature, and there is no AutoStart property. This makes it impossible to configure this timer to be invoked only once. To achieve that, the Stop method must be called in the event handler.

The WPF (Windows Presentation Foundation) equivalent of this Windows Forms timer is the DispatcherTimer class in the Windows.System.Threading namespace. The initialization code will be very similar, but it will need to be hand-written in full