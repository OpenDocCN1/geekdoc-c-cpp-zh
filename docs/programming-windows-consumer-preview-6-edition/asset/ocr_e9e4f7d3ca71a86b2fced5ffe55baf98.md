Look at that special URL for referencing the content bitmap file from code. In XAML, that special prefix is optional.

There are general rules to determine when to use XAML and when to use code? Not really. I tend to use XAML whenever possible except when the repetition becomes ridiculous. My normal rule for code is “three or more: use a for,” but I’ll often allow somewhat more repetition in XAML before moving it into code. A lot depends on how concise and elegant you’ve managed to make the XAML and how much effort it would be to change something.

# Not Even a Page

Insights into how a Windows Runtime program starts up can be obtained by examining the OnLaunched override in the standard App.xaml.cs file. You’ll discover that it creates a Frame object, uses this Frame object to navigate to an instance of BlankPage (which is how BlankPage gets instantiated), and then sets this Frame object to a precreated Window object accessible through the Window.Current static property:

```
var rootFrame = new Frame();
rootFrame.Navigate(typeof(BlankPage));
Window.Current.Content = rootFrame;
Window.Current.Activate();
```

A Metro style application doesn’t require a Page, a Frame, or even any XAML files at all. Let’s conclude this chapter by creating a new project named StrippedDownHello and begin by deleting the App.xaml, App.xaml.cs, BlankPage.xaml, and BlankPage.xaml.cs files, as well as the entire Common folder. Yes, delete them all! Now the project has no code files and no XAML files. It’s left with just an app manifest, assembly information, and some PNG files.

Right-click the project name and select Add and New Item. Select either a new class or code file and name it App.cs. Here’s what you’ll want it to look like:

```
Project StrippedDownHello File: App.cs
using Windows.ApplicationModel.Activation;
using Windows.UI;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Media.Imaging;

namespace TryStrippedDown
{
    public class App : Application
    {
        static void Main(string[] args)
        {
            Application.Start(p => new App());
        }
    }
}
```