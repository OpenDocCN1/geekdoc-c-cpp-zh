```
accText.Text = text;
}

void OnAccelerometerReadingChanged(object sender,
    AccelerometerReadingEventArgs e)
{
    string accelOutput = String.Format("X:{0} \\n Y:{1} \\n Z:{2}",
        e.X, args.Y, args.Z);
    if (accText.CheckAccess())
    {
        AccelerometerUITextUpdate (accText, accelOutput);
    }
    else
    {
        accText_Dispatcher.BeginInvoke(
            new AccelerometerUITextUpdateDelegate (AccelerometerUITextUpdate),
            accText, accelOutput);
    }
}

private void AccelerometerDataComplete() {
    acc.Stop();
}
```

![](bbox=[0.15, 0.5, 0.72, 0.9])

FIGURE 8-21: Accelerometer panes