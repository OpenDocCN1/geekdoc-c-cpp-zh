# Suspended Versus Terminated

If an application is put into the Suspended state and then reactivated, all of the objects that were previously loaded in memory will be automatically restored for you. There is no need to explicitly save any of their state information. There will be exceptions, however, where you need to do some extra lifting here. For example, you may have had a network connection open to a resource somewhere, and that network connection may have timed out during the period in which the app was dormant. Your reactivation code (for example, code within `OnResuming`) should try to correct this scenario before making assumptions about that network connection.

If an application is terminated, it is officially unloaded from memory. If the application is reactivated, you need to explicitly repopulate your app's state (including navigation position). Clearly, this implies the need to "save state" at various points within an application's life time to be able to restore it.

# Application State and the Model-View-ViewModel Pattern

Windows Phone applications deal with both transient data (control state and "work in progress" un-saved data) and data that is meant to be persisted long term. Applications need to implement their own logic to save both types of data.

How and when to save transient data and persistent data is tightly reliant on the lifecycle events that we just discussed. Your app will need to be smart enough to store transient data along the way. If we have a list of string entries within our application, for example, we would want to save the state (contents) of that list when the app is suspended. In a similar fashion, when we move between pages, we want to save the transient data that might be represented within the page. For example, users will expect the contents of a text box that they just typed in to still be there if they navigate away from, and then back to, a page in your application. We also need to write persistent data so that the next time the app is launched, it will read in the prior saved data.

There is an architecture pattern that helps significantly with application data loading, saving, and binding: the Model-View-ViewModel (MVVM) pattern. MVVM is a terrific pattern for binding data within application pages and centralizing an application's state so that it can be easily persisted and loaded. MVVM, as its name implies, consists of three different (but related) constructs:

+   Model—This represents a data entity used within an application. For an expense report application, one of the models would likely be an expense report. There is generally no logic contained within a model, and it is sometimes best implemented as a simple class with some properties.

+   View—This is the user interface for the application; for Windows Phone applications, this is manifested as the page .xaml files that define the various UI control elements on each page.

+   ViewModel—This is the glue that holds everything together in the MVVM architecture. Code within the ViewModel is responsible for handling events, performing data binding, encapsulating any business logic in the app, and encapsulating our Models.