# Windows Apps Hosting Xamarin

The generated App class looks very similar to the App class you used in Chapter 33 to create Windows apps. What's different is that Xamarin.Forms is now initialized in the overridden method OnLaunched (code file BooksAppX/BooksAppX/UWP/App.xaml.cs):

```
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
    Frame rootFrame = Window.Current.Content as Frame;
    if (rootFrame == null)
    {
        rootFrame = new Frame();
        rootFrame.NavigationFailed += OnNavigationFailed;
        Xamarin.Forms.Forms.Init(e);
        if (e.PreviousExecutionState == ApplicationExecutionState.Terminated)
        {
            //TODO: Load state from previously suspended application
        }
        Window.Current.Content = rootFrame;
    }
    if (rootFrame.Content == null)
    {
        rootFrame.Navigate(typeof(MainPage), e.Arguments);
        Window.Current.Activate();
    }
}
```

The MainPage created from the OnLaunched method now is a class that derives from Xamarin.Forms.Platform.UWP.WindowsPage. This class hosts the Xamarin.Forms pages. The common code is loaded in the constructor of the MainPage class. LoadApplication is the start for Xamarin.Forms; it creates a new App class from the shared project, and it passes the instance to the LoadApplication method (code file BooksAppX/BooksAppX/UWP/MainPage.xaml.cs):

```
public MainPage()
{
    this.InitializeComponent();
    LoadApplication(new BooksAppX.App());
}
```

> NOTE Don't be confused by two MainPage and two App classes in the UWP scenario. One App and MainPage class is in the UWP project. These classes are used only by the Windows app. The other App and MainPage classes are in the shared project. These classes are used by UWP, Android, and iOS apps. The namespace of these classes differs.

# Android Hosting Xamarin

With the Android project, you'll find the MainActivity. This activity now derives from the base class Xamarin.Forms.Platform.Android.FormsAppCompatActivity. The initialization of Xamarin.Forms and the instantiation of the common App class happens in the OnCreate method (code file BooksAppX/BooksAppX/Android/MainActivity.cs):

```
[Activity(Label = "BooksAppX", Icon = "drawable/icon",
    Theme = "@style/MainTheme", MainLauncher = true,
```