You can get reports of users having issues with your apps—for example, you can find out about exceptions—and you can also find out the features users are using from your apps. For example, let's say you have added a new feature to your app. Are users finding the button to activate the feature?

When you use Application Insights, it's easy to identify issues that users are having with the app. There's a good reason Microsoft makes it easy to integrate Application Insights with all kinds of apps.

> NOTE Here are some examples of features that users had trouble finding from Microsoft's own products. The Xbox was the first device to offer a user interface with large tiles. The search feature was available directly below the tiles. Although this button was available directly in front of the user, users didn't see it. Microsoft moved the search functionality within a tile, and now users can find it.
> 
> Another example is the physical Search button on the Windows Phone. This button was meant to be used to search within apps. Users complained about not having an option to search within email because they didn't think to press this physical button to search for emails. Microsoft changed the functionality. Now the physical Search button is used only to search content from the web, and the mail app has its own Search button.
> 
> Windows 8 had a similar issue with search; users didn't use the search functionality from the Charms bar to search within apps. Windows 8.1 changed the guideline to use search from the Charms bar, and now the app contains its own Search box; in Windows 10 there's also an auto suggest box. Does it look like some commonalities?

To enable app analytics, you first need to register with the Visual Studio App Center. Don't be afraid of costs that are too high—crash reporting and analytics are available for free (at the time of this writing). Next, you need to create an app, and copy the App Secret from the web portal. Then you can create a new Backlog (Universal Windows) with Visual Studio. To enable analytics, add the NuGet package Microsoft.AppCenter.Analytics to the project.

With just a few API calls, you're can find out issues your users have. In the constructor of the App class, add AppCenter.Start, and add your previously copied App Secret. To enable Analytics, you need to pass the type of the Analytics object as the second argument to the Start method (code file WinAppAnalytics/App.xaml.cs):

```
public class App()
{
    this.InitializeComponent();
    this.Suspending += OnSuspending;
    AppCenter.Start("94d09c4-d5d0-4c6-a4f-44f-a552c34abb74", typeof(Analytics));
}
```

> NOTE Remember to add your App Secret from your app configuration in the Visual Studio App Center to the Application.Start method.

Running the application now, you'll see user information, when users start the application, and locations as well as devices from users.

To get some more information from users, you need to create calls to Analytics.TrackEvent. All the possible events from the app are defined within the class EventNames (code file WinAppAnalytics/EventNames.cs):

```
public class EventNames
{

```