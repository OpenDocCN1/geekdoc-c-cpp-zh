The event is published when the size of the main page changes. With the `MainPage` class, the `OnSizeChanged` event handler is registered to the `SizeChanged` event of the page. In the event handler, the `EventAggregator` can be accessed similar to subscription using the static `Instance` property, by invoking the `Publish` method, which passes a `NavigationInfoEvent` object. The `NavigationInfoEvent` object is initialized depending on the size of the window (code file `ViewModels/BooksViewModel.cs`):

```
public sealed partial class MainPage : Page
{
    // ...
    private void OnSizeChanged(object sender, SizeChangedEventArgs e)
    {
        EventAggregator<NavigationInfoEvent>.Instance.Publish(this,
            new NavigationInfoEvent { UseNavigation = e.NewSize.Width < 1024 });
    }
}
```

# USING A FRAMEWORK

With the sample application, you've seen classes defined in a Framework project such as `BindableBase`, `DelegateCommand`, and `EventAggregator`. These classes are needed with all MVVM-based applications, and you don't need to implement them on your own. They are not a big deal to do, but you can instead use an existing MVVM framework.

MVVM Light (`http://mvvmLight.net`), from Laurent Bugnion, is a small framework that exactly fits the purpose of MVVM applications and is available for many different platforms.

Another framework that originally was created by the Microsoft Patterns and Practices team and has now moved to the community is Prism.Core (`https://github.com/PrismLibrary`). Although the Prism framework is a full-blown framework that supports add-ins and regions in which to position the controls, Prism.Core is very light and contains only a few types such as `BindableBase`, `DelegateCommand`, and `ErrorsContainer`.

# SUMMARY

This chapter gave you an architectural guideline for creating XAML-based applications around the MVVM pattern. You've seen a separation of concerns with the model, view, and view model. Besides that, you've seen implementing change notification with the interface `INotifyPropertyChanged`, the repository pattern to separate the data-access code, messaging between view models (that can also be used to communicate with views) by using events, and dependency injection with an IoC container.

The chapter also showed you a library of view models that can be used across applications. This allows for code sharing while still using features of specific platforms. You can use platform-specific features with repository and service implementations, and contracts are available with all platforms. Chapter 37 makes use of the same library to create an app with Xamarin.

The next chapter continues the discussion of XAML and is about styles and resources.