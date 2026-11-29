# Recipe 14-1 Monitoring Proximity and Battery

```
// View the current battery level and state
// (void)peekAtBatteryState
{
    NSArray *stateArray = @[@"Battery state is unknown",
                            @"Battery is not plugged into a charging source",
                            @"Battery is charging",
                            @"Battery state is full"];    
    
    NSString *status = [NSString stringWithFormat:
                        @"Battery state: %@, Battery level: %0.2f%%.",
                        stateArray[[UIDevice currentDevice].batteryState],
                        [UIDevice currentDevice].batteryLevel * 100];
    
    NSLog(@"%@*", status);
}
```

```
// Show whether proximity is being monitored
// (void)updateTitle
{
    self.title = [NSString stringWithFormat:@"Proximity %@",
                  [UIDevice currentDevice].proximityMonitoringEnabled ? @"On" : @"Off"];
}
```

```
// Toggle proximity monitoring off and on
// (void)toggle:(id)sender
{
    // Determine the current proximity monitoring and toggle it
    BOOL isEnabled = [UIDevice currentDevice].proximityMonitoringEnabled;
    [UIDevice currentDevice].proximityMonitoringEnabled = !isEnabled;
    [self updateTitle];
}
```

```
-(void)loadView
{
    self.view = [[UIView alloc] init];
    
    // Enable toggling and initialize title
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Toggle", selector(toggle:));
    [self updateTitle];
}
```

```
// Add proximity state checker
[NSNotificationCenter defaultCenter]
    addObserverForName:UIDeviceProximityStateDidChangeNotification
    object:nil queue:[NSOperationQueue mainQueue])
```