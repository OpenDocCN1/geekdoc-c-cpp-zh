```
{
    buttonCount.IsEnabled = true;
    Timer = new DispatcherTimer(TimeSpan.FromSeconds(1),
        DispatcherPriority.Background,
        delegate
        {
            this.performanceCounterButtonClicksPerSec.RawValue =
                this.clickCountPerSec;
            this.clickCountPerSec = 0;
            this.performanceCounterMouseMoveEventsPerSec.RawValue =
                this.mouseMoveCountPerSec;
            this.mouseMoveCountPerSec = 0;
        });
    Dispatcher.CurrentDispatcher;
    timer.Start();
}
```

# perfmon.exe

Now you can monitor the application. You can start the Performance Monitor from the Administrative Tools. Within the Performance Monitor, click the + button in the toolbar; there, you can add performance counters. Wrox Performance Counters shows up as a performance object. All the counters that have been configured appear in the counter list, as shown in Figure 19-8.

![](bbox=[0.09, 0.44, 0.68, 0.78])

# FIGURE 19-8

After you have added the counters to the performance monitor, you can see the actual values of the service over time (see Figure 19-9). Using this performance tool, you can also create log files to analyze the performance at a later time.