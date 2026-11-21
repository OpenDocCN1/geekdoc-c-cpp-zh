+   11. Add the canExecuteChangedEventTimer_Tick method shown in bold in the following code to the end of the Command class:

```
public class Command : ICommand
{
    ...
    public event EventHandler CanExecuteChanged;

    void canExecuteChangedEventTimer_Tick(object sender, object e)
    {
        if (this.CanExecuteChanged is not null)
        {
            this.CanExecuteChanged(this, EventArgs.Empty);
        }
    }
}
```

This method simply raises the CanExecuteChanged event if at least one control is bound to the command. Strictly speaking, this method should also check whether the state of the object has changed before raising the event. However, you'll set the timer interval to a lengthy period (in processing terms) to minimize any inefficiencies in not checking for a change in state.

+   12. In the Command constructor, add the following statements shown in bold:

```
public class Command : ICommand
{
    ...
    public Command(Action methodToExecute, Func<bool> methodToDetectCanExecute)
    {
        this.methodToExecute = methodToExecute;
        this.methodToDetectCanExecute = methodToDetectCanExecute;

        this.canExecuteChangedEventTimer = new DispatcherTimer();
        this.canExecuteChangedEventTimer.Tick +=
            canExecuteChangedEventTimer_Tick;
        this.canExecuteChangedEventTimer.Interval = new TimeSpan(0, 0, 1);
        this.canExecuteChangedEventTimer.Start();
    }
    ...
}
```

This code initiates the DispatcherTimer object and sets the interval for timer events to one second before it starts the timer running.

+   13. On the Build menu, select Build Solution and ensure that your app builds without errors.

You can now use the Command class to add commands to the ViewModel class. In the next exercise, you'll define commands to enable a user to move between customers in the view.