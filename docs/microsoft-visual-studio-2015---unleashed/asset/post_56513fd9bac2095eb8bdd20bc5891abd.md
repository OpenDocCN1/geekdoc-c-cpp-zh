
```csharp
/// <summary>
/// A page that displays details for a single item
/// within a group while
/// allowing gestures to flip through other items
/// belonging to the
/// same group.
/// </summary>
public sealed partial class ImagePage :
    XamlImageViewer.Common.LayoutAwarePage
{
    private ImageFile _imageFile;

    public ImageFile ImageFileInstance
    {
        get { return _imageFile; }
        set { _imageFile = value; }
    }

    public ImagePage()
    {
        this.DataContext = ImageFileInstance;
        this.InitializeComponent();
    }
```

```csharp
/// <summary>
/// Populates the page with content passed
/// during navigation.
/// Any saved state is also provided when re-
/// creating a
/// page from a prior session.
/// </summary>
/// <param name="navigationParameter">The
/// parameter
/// <see cref="Frame.Navigate(Type, Object)" />
/// when this page was
/// initially requested.
/// </param>
/// <param name="pageState">A dictionary of
/// state preserved
/// by this page during an earlier
/// session. This will be null
/// the first time a page is visited.</param>
protected override void LoadState(Object
    navigationParameter,
    Dictionary<String, Object> pageState)
{
    ImageFileInstance = navigationParameter as
    ImageFile;
    this.DataContext = ImageFileInstance;
}
```

```csharp
/// <summary>
/// Preserves state associated with this page
/// in case the
/// application is suspended or the page is
/// discarded
/// from the navigation cache. Values must
/// conform to
/// the serialization
/// requirements of <see
/// cref="SuspensionManager.SessionState"/>.
/// </summary>
/// <param name="pageState">An empty
/// dictionary to be
/// populated with serializable state.</param>
protected override void
    SaveState(Dictionary<String, Object> pageState)
{
    //TODO: Derive a serializable navigation
    // parameter
    // and assign it to
    pageState["SelectedItem"]
}

private void SaveButton_Click(object sender,
    RoutedEventArgs e)
{
    SaveRating();
}

private async void SaveRating()
{
    var file = await KnownFolders.PicturesLibrary.GetFileAsync();
    var fileProperties = await file.Properties.GetImagePropertiesAsync();
    fileProperties.Rating = (uint)this.RatingSlider.Value;

    await fileProperties.SavePropertiesAsync();
}
}
```

## Summary

This chapter introduced you to the new Windows Runtime library (WinRT) and the new Visual Studio project and item templates for creating Windows Store applications for Windows 8. We discussed the fundamentals of WinRT, including its goals, its high-level architecture, its programming model, and the Application Lifecycle Model for WinRT applications.

We visited the primary design principles that underlie Modern UI applications and discussed how those principles are enabling a new class of applications to run on the Windows 8 operating system.

The various language choices for doing WinRT development were explored, and the basics of control layout were bridged from the existing WPF world to the XAML/WinRT world.

Finally, we explored in depth the construction of a WinRT/Windows Store application from the ground up, expanding on XAML concepts first explored in Chapter 21.

Although WinRT will look familiar and be comfortable, for .NET developers at large, the devil is in the details. Before you embark on any serious WinRT development projects, we highly recommend that you start your journey with the Windows Dev Center website, located at dev.windows.com.

In the next chapter, as we discuss Windows Phone development, we will further explore Windows Store applications with the concept of a “universal app,” capable of running on multiple Windows devices.

## Chapter 24. Creating Windows Phone Applications

- In This Chapter
  - Windows Phone Fundamentals
  - Moving from Silverlight to WinRT
  - Building a Universal App

In November 2010, Microsoft introduced a new platform to compete in the fast-moving mobile device market: Windows Phone 7. This was an all-new hardware and software platform for Microsoft at the time; this new platform represented a whole new set of application development opportunities, and challenges, for developers. Today, the Microsoft mobile platform has matured with version 8.1 of its mobile operating system and application development framework. Over the years, the platform has grown in depth and breadth and shares many synergies today with the Windows Store app platform that we covered in the previous chapter.

In this chapter, we examine the fundamental concepts associated with Windows Phone applications and the Visual Studio project types, tools, and controls that you will use to design, construct, test, and deploy Windows Phone 8.1 applications. We will also introduce the concept of Universal apps: applications that can be written and structured in a way to enable them to run on many different device formats from tablets, to phones, to desktop computers.

### Windows Phone Fundamentals

Like other phone platforms, Windows Phone consists of an operating system and an application development framework. Both clearly reflect the constraints typically found with mobile devices: memory, storage, and battery life are all precious resources that need to be conserved and balanced, and screen size is a driving factor in terms of application design. It should come as no surprise, then, that the Windows Phone development model can be very different from the other development technologies that we have discussed in this book. But as we mentioned in the introduction to this chapter, it is also tightly related to Windows Store development. Consider the following shared characteristics of Windows Phone and Windows Store apps:

- Applications can be written using either XAML + C#/Visual Basic or by using Hypertext Markup Language (HTML) stack technologies
- Applications have an operating system (OS)-governed execution model and lifecycle
- Application development is fully supported through the use of specific project types and project items in Visual Studio
- Applications can be packaged and published into a store for download and install by end users

Let's first focus on some of the unique aspects of Windows Phone applications.

### The UI Basics

The Windows Phone user experience is centered on the concept of tiles. Tiles are chunks of UI real estate that can either be static representations of an app or dynamic tiles that show live, useful information related to an app. Figure 24.1 shows the Windows Phone start screen; here you see tiles pinned to the start screen. Some of them are functioning merely as icon-based app launchers. Others are displaying useful, contextual information (such as the calendar tile, which is showing live appointments for the day). You can clearly see that this tile-based UI joins the user experience between Windows 8 and Windows Phone 8. Refer back to Figure 23.1 in Chapter 23, “Developing Windows Store Applications,” for the Windows 8 comparative screen shot.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1153_0.png)

FIGURE 24.1 The Windows Phone start screen.

Applications themselves are composed of a few basic user interface elements. There is a system tray at the top of the device screen that displays global information about signal strength, wireless signal strength, remaining battery, and so on. Toward the bottom of the screen is an optional application bar; this is where some applications will host buttons and menu items for issuing commands to the application. And then, between the system tray and the application bar, there is the client/frame area that hosts an application's page-based UI (see Figure 24.2).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1154_0.png)

FIGURE 24.2 The UI structure of a Phone app.

### Device Orientation

The UI is capable of changing its layout based on the orientation of the device (landscape versus portrait). For those applications that expose an app bar, this will typically migrate to the right side of the screen, and the system tray will occupy the left strip of screen real estate. Applications can also react intelligently to orientation changes. For instance, in the case of the built-in calculator app, the app will switch to a scientific mode when used in the landscape orientation, offering more computation buttons using the available screen area (see Figure 24.3).
