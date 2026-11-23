Publish fires the event. This aggregator is implemented as a singleton to make it easily accessible without needing to create an instance (code file Framework/EventAggregator.cs):

```
```csharp
public class EventAggregator<TEvent>
    where TEvent: EventArgs
{
    private static EventAggregator<TEvent> s_eventAggregator;

    public static EventAggregator<TEvent> Instance =>
        s_eventAggregator ?? (s_eventAggregator = new EventAggregator<TEvent>());

    private EventAggregator()
    {
    }

    public event Action<object, TEvent> Event;

    public void Publish(object source, TEvent ev) =>
        Event?.Invoke(source, ev);
}
```
```

NOTE With a generic Singleton class, there's not only one instance created; there's one instance for every generic parameter type used. That's fine for the EventAggregator, as different event types don't need to share some data, and it allows for better scalability.

For passing the information about the navigation from the main window to the view model, the NavigationInfoEvent is needed. This event information class uses a Boolean property to define whether navigation should be used (code file BooksLib/Events/NavigationInfoEvent.cs):

```
```csharp
public class NavigationInfoEvent : EventArgs
{
    public bool UseNavigation { get; set; }
}
```
```

The BooksViewModel can now subscribe to the event. With the constructor of the BooksViewModel, the static member Instance is accessed to get the singleton object of the NavigationInfoEvent type, and the UseNavigation property method is assigned to the event information e.UseNavigation (code file BooksLib/ViewModels/BooksViewModel.cs):

```
```csharp
public BooksViewModel(IItemsService<Book> booksService,
    INavigationService navigationService)
{
    _booksService = booksService ?
        throw new ArgumentNullException(nameof(booksService));
    _navigationService = navigationService ?
        throw new ArgumentNullException(nameof(navigationService));
}

EventAggregator<NavigationInfoEvent>.Instance.Event += (sender, e) =>
{
    UseNavigation = e.UseNavigation;
};//...
```
```